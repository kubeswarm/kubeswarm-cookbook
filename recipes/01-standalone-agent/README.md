# Recipe 01: Standalone Agent

Simplest deployment - one agent, one task.

## What this demonstrates

- Defining a SwarmAgent with an inline prompt
- Setting token and timeout guardrails
- Submitting a task via SwarmRun
- Reading the result from run status

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret:

```bash
kubectl create secret generic llm-keys -n default \
  --from-literal=OPENAI_API_KEY=your-key \
  --from-literal=OPENAI_BASE_URL=https://api.anthropic.com/v1
```

## Usage

```bash
kubectl apply -f agent.yaml
```

## How it works

The manifest defines a single SwarmAgent named `hello-agent` with a concise system prompt, a 1000-token limit, and a 60-second timeout. A SwarmRun named `hello-test` targets that agent with a one-shot question. The operator spins up the agent pod, sends the prompt to the configured LLM, and writes the response into the SwarmRun status.

## Verify

```bash
# Watch the run progress
kubectl get swrun hello-test -w

# Read the final output
kubectl get swrun hello-test -o jsonpath='{.status.output}'
```
