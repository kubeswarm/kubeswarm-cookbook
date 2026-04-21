# Recipe 05: Advisor Pattern

Agents consult each other with context propagation.

## What this demonstrates

- Wiring advisor agents into an executor via the `agents` field
- Context propagation with `recentMessages` control
- Custom tool names for advisor consultations
- Trust levels and per-advisor call limits

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f agents.yaml
```

## How it works

The executor agent has two advisors wired in: an architecture advisor and a security advisor. When the executor encounters a design or security question, it calls the auto-injected `consult_architect` or `review_security` tools. Each call sends recent conversation messages as context to the advisor, who returns guidance. Context propagation is configurable per advisor - the security advisor receives only 5 recent messages and does not see the executor's system prompt via `excludeSystemPrompt: true`.

## Verify

```bash
# Watch the run progress
kubectl get swrun advisor-demo -w

# Check advisor consultation logs
kubectl logs -l kubeswarm.io/agent=executor | grep consult

# Read the final output
kubectl get swrun advisor-demo -o jsonpath='{.status.output}'
```
