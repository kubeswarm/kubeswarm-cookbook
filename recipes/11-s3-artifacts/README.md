# Recipe 11: S3 Artifact Storage

Save pipeline output to S3/MinIO.

## What this demonstrates

- Automatic output persistence with `saveOutput: true`
- S3-compatible artifact storage (works with MinIO)
- Declaring expected output artifacts per step
- Configuring bucket, prefix, and credentials

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`
- MinIO or S3 bucket with credentials:

```bash
kubectl create secret generic s3-creds -n default \
  --from-literal=AWS_ACCESS_KEY_ID=your-key \
  --from-literal=AWS_SECRET_ACCESS_KEY=your-secret
```

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

The SwarmTeam `report-pipeline` has a writer role with `artifacts.saveOutput: true`, which automatically persists the task output as a markdown file. The `artifactStore` section configures an S3-compatible backend with bucket, region, endpoint, prefix, and credentials secret. When the writer step completes, the operator uploads the output to `s3://my-artifacts/reports/` and records the artifact metadata in the SwarmRun status.

## Verify

```bash
# Watch the run progress
kubectl get swrun artifact-demo -w

# Check artifact metadata
kubectl get swrun artifact-demo -o jsonpath='{.status.steps[0].artifacts}'

# List the uploaded file (requires aws CLI or mc)
aws s3 ls s3://my-artifacts/reports/ --endpoint-url http://localhost:9000
```
