# Recipe 02: Pipeline Team

Three agents work in sequence with data flow.

## What this demonstrates

- Defining a SwarmTeam with multiple roles
- Chaining pipeline steps via `dependsOn`
- Passing data between steps using Go template expressions
- Capturing the final pipeline output

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

The SwarmTeam `research-pipeline` defines three roles: researcher, fact-checker, and writer. The pipeline section wires them in sequence - each step declares `dependsOn` to wait for its predecessor, and reads the previous output via `{{ .steps.<role>.output }}`. The SwarmRun injects an input topic, and the pipeline output expression extracts the writer's final result. The entire pipeline has a 600-second timeout.

## Verify

```bash
# Watch the run progress
kubectl get swrun pipeline-demo -w

# Inspect individual step outputs
kubectl get swrun pipeline-demo -o yaml | grep -A 5 "steps:"

# Read the final output
kubectl get swrun pipeline-demo -o jsonpath='{.status.output}'
```
