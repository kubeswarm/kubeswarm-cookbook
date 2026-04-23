# Recipe 15: Support Triage Pipeline

Two-agent pipeline that classifies support tickets and drafts customer replies, with namespace-level budget and model policies.

## What this demonstrates

- A two-step pipeline: classifier agent feeds into responder agent
- Token and timeout guardrails per agent
- SwarmPolicy enforcing model allowlists, tool deny-all, and daily token ceilings
- Running on a local model (Ollama) for zero API cost
- Reading pipeline step outputs from SwarmRun status

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- [Ollama](https://ollama.com/) running locally with qwen2.5:7b pulled:

```bash
ollama pull qwen2.5:7b
```

- LLM credentials stored in a Secret (or use the provided `ollama-secret.yaml`):

```bash
kubectl apply -f namespace.yaml
kubectl apply -f ollama-secret.yaml
```

## Usage

```bash
# Deploy the agents
kubectl apply -f classifier-agent.yaml
kubectl apply -f responder-agent.yaml

# Wait for agents to be ready
kubectl wait --for=condition=Ready swarmagent/ticket-classifier \
  -n support-triage --timeout=60s
kubectl wait --for=condition=Ready swarmagent/ticket-responder \
  -n support-triage --timeout=60s

# Deploy the team pipeline
kubectl apply -f support-team.yaml

# Apply the budget policy
kubectl apply -f budget-policy.yaml

# Trigger a run with a sample ticket
kubectl apply -f sample-run.yaml
```

## How it works

The **classifier** agent receives raw ticket text and returns a structured JSON with category, priority, and summary. The **responder** agent receives both the original ticket and the classification, then drafts an empathetic customer reply.

The SwarmTeam wires them into a DAG: the responder declares `dependsOn: [classifier]`, so it waits for classification before drafting. Data flows via `{{ .steps.classifier.output }}` templates.

A SwarmPolicy enforces namespace-level guardrails:
- `maxDailyTokens: 500000` - hard ceiling on daily spend
- `maxTokensPerCall: 2000` - per-call token limit
- `tools.deny: ["*"]` - no tools (text-in, text-out only)
- `models.allowed: ["qwen*", "gpt-oss-*"]` - only approved models

## Verify

```bash
# Watch the run progress
kubectl get swarmrun ticket-001 -n support-triage -w

# Classification result
kubectl get swarmrun ticket-001 -n support-triage \
  -o jsonpath='{.status.steps[0].output}' | jq .

# Response draft
kubectl get swarmrun ticket-001 -n support-triage \
  -o jsonpath='{.status.steps[1].output}'

# Token usage
kubectl get swarmrun ticket-001 -n support-triage \
  -o jsonpath='{.status.totalTokenUsage}'
```

## Test the policy

Try deploying an agent with a denied model:

```bash
kubectl apply -f - <<EOF
apiVersion: kubeswarm.io/v1alpha1
kind: SwarmAgent
metadata:
  name: rogue-agent
  namespace: support-triage
spec:
  model: gpt-4o
  prompt:
    inline: "You are a rogue agent"
EOF
```

Expected: rejected by SwarmPolicy because `gpt-4o` is not in the allowed models list.

## Cleanup

```bash
kubectl delete namespace support-triage
```

## Related

- [Blog post: Run AI agents on Kubernetes](https://kubeswarm.io/blog/support-triage)
- [Recipe 02: Pipeline Team](../02-pipeline-team/) - simpler pipeline example
- [Recipe 08: Budget and Policy](../08-budget-and-policy/) - policy-focused example
