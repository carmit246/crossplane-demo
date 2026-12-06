# Crossplane + Argo CD Demo

This demo shows three things on a local kind cluster:

1. **Crossplane** creates AWS resources (S3, IAM) from Kubernetes YAML.
2. **Argo CD** creates a preview environment, with its own AWS resources, for every pull request labeled `preview-env`.
3. **A Crossplane Composition** turns five AWS resources into one simple API that a developer can request.

The AWS resources are real and are created in your AWS account.

```mermaid
flowchart LR
    pr[Labeled PR] --> appset[Argo CD ApplicationSet]
    appset --> env[Preview namespace:<br/>app + AWS resources]
    xr[DemoEnvironment] --> comp[Composition]
    comp --> res[AWS resources]
    env --> aws[(AWS)]
    res --> aws
```

## Repository layout

| Path | Contents |
|---|---|
| [`providers/`](providers/) | AWS providers, provider config, credentials template |
| [`platform/`](platform/) | An S3 bucket, an IAM user, and a policy attachment |
| [`charts/demo-app/`](charts/demo-app/) | Helm chart for one environment: the app and its AWS resources |
| [`argocd/`](argocd/) | ApplicationSet that creates a preview environment per PR |
| [`composition/`](composition/) | The `DemoEnvironment` API: XRD, Composition, functions, example |
| [`app/`](app/) | The demo web app |

## Prerequisites

- **Docker:** with at least 8 GiB of memory.
- **Tools:** `kind`, `kubectl`, and `helm`. The `crossplane` and `gh` CLIs are optional.
- **AWS credentials:** they need permission to create S3 buckets, IAM users, and IAM policies.

## Setup

**1. Create a cluster**

```bash
kind create cluster --name demo
kubectl config use-context kind-demo
```

**2. Install Argo CD**

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
```

To open the UI, run the commands below, then go to <https://localhost:8080> and log in as `admin` with the password from the first command:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

**3. Install Crossplane**

```bash
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update
helm install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system --create-namespace --wait
```

**4. Install the AWS providers**

```bash
kubectl apply -f providers/aws-provider.yaml
kubectl wait provider.pkg.crossplane.io --all --for=condition=Healthy --timeout=10m
```

**5. Add AWS credentials**

Copy the secret template **outside the repo**, put your real keys in the copy, and apply it:

```bash
cp providers/aws-secret.txt ~/aws-secret.yaml
# edit ~/aws-secret.yaml and set your keys
kubectl apply -f ~/aws-secret.yaml
```

The file is a Secret manifest, so use `kubectl apply -f`, not `kubectl create secret --from-file`.

**6. Create the provider config**

```bash
kubectl apply -f providers/aws-providerconfig.yaml
```

## Demo

### 1. Managed resources

Each file in [`platform/`](platform/) is one AWS resource: an S3 bucket, an IAM user, and a policy attachment for that user.

```bash
kubectl apply -f platform/
kubectl -n crossplane-system get managed
```

All three should show `SYNCED=True` and `READY=True`. S3 bucket names are global, so if the bucket name is taken, change it in `platform/s3-bucket.yaml`.

### 2. Preview environments

The [ApplicationSet](argocd/argocd-applicationset-pr.yaml) checks GitHub every 3 minutes for PRs labeled `preview-env`. Each one gets a namespace `demo-app-pr-<branch>` containing:

- **The app:** built from the PR's latest commit.
- **An S3 bucket:** with public access blocked.
- **An IAM user:** with a policy that allows access to that bucket only.

Argo CD **sync waves** control the order. The bucket, user, and policy are created first. The public access block and the policy attachment wait until those are ready.

```bash
kubectl apply -f argocd/argocd-applicationset-pr.yaml
gh pr edit <PR_NUMBER> --add-label preview-env
kubectl -n argocd get applications -w
```

To open a preview environment:

```bash
kubectl -n demo-app-pr-<branch> port-forward svc/demo-app 8081:8080
curl http://localhost:8081
```

Argo CD uses the chart from the PR's branch, so the branch must contain the current chart.

**CI:** [GitHub Actions](.github/workflows/build-image.yml) builds the app image on every push and PR and tags it with the commit SHA, which is the tag the preview deploys.

### 3. Compositions

A developer requests a whole environment with just this ([`composition/demoEnv.yaml`](composition/demoEnv.yaml)):

```yaml
apiVersion: demo.carmit.org/v1alpha1
kind: DemoEnvironment
metadata:
  name: demo-env-carmit-123
  namespace: default
spec:
  region: us-east-2
```

Crossplane creates five AWS resources from it: a bucket, a public access block, an IAM user, a policy, and the policy attachment.

The [Composition](composition/composition.yaml) runs a pipeline of three functions:

1. **`function-patch-and-transform`** builds the five resources and fills in their names and region.
2. **`function-auto-ready`** marks the `DemoEnvironment` ready once all five resources are ready.
3. **`function-sequencer`** controls the order: the public access block waits for the bucket, and the attachment waits for the user and the policy.

```bash
kubectl apply -f composition/function.yaml
kubectl wait function.pkg.crossplane.io --all --for=condition=Healthy --timeout=5m
kubectl apply -f composition/xrd.yaml
kubectl wait xrd demoenvironments.demo.carmit.org --for=condition=Established
kubectl apply -f composition/composition.yaml -f composition/demoEnv.yaml
kubectl -n default get managed -w
```

To see everything the request created:

```bash
crossplane resource trace demoenvironment demo-env-carmit-123 -n default
```

## Cleanup

These commands delete real AWS resources. A bucket can be deleted only if it's empty.

```bash
kubectl delete -f composition/demoEnv.yaml
kubectl delete -f platform/
gh pr edit <PR_NUMBER> --remove-label preview-env
```

Removing the label deletes the preview's Argo CD application, its app, and its AWS resources. The empty namespace stays; delete it with `kubectl delete namespace demo-app-pr-<branch>`.

Wait until the AWS resources are gone, then delete the cluster:

```bash
kind delete cluster --name demo
```
