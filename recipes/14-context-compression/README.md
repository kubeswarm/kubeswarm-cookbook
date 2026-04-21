# Recipe 14: Context Compression

Compress output between pipeline steps.

## What this demonstrates

- Context policy with `strategy: compress` on pipeline steps
- Reducing token usage for downstream steps
- Configuring the compression model separately from the task model
- Transparent compression - downstream steps receive compressed output

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

The SwarmTeam `compress-pipeline` has a researcher role that produces verbose output and a summarizer that consumes it. The researcher step has a `contextPolicy` with `strategy: compress`, which runs the output through a separate LLM call to produce a condensed version before passing it downstream. The summarizer receives the compressed text via the standard template expression. This is useful when upstream steps produce long output that would waste tokens if passed in full.

## Verify

```bash
# Watch the run progress
kubectl get swrun compress-demo -w

# Check compression metrics
kubectl get swrun compress-demo -o yaml | grep compressionTokens

# Read the final output
kubectl get swrun compress-demo -o jsonpath='{.status.output}'
```
