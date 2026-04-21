# Recipe 10: Settings Composition

Shared prompt fragments across agents.

## What this demonstrates

- SwarmSettings with named prompt fragments
- Prepend and append fragment positioning
- Referencing shared settings from a SwarmAgent
- Composing safety rules and output formats consistently

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f settings.yaml -f agent.yaml
```

## How it works

The SwarmSettings `safety-defaults` defines two fragments: a safety preamble (prepended before the agent prompt) and an output format (appended after). Any SwarmAgent that references this settings object via the `settings` field gets both fragments composed around its own inline prompt. This ensures consistent safety rules and formatting across all agents without duplicating prompt text. The demo run tries to extract the system prompt, which the safety preamble blocks.

## Verify

```bash
# Watch the run progress
kubectl get swrun settings-demo -w

# Check the composed prompt
kubectl get configmap safe-agent-prompt -o yaml | grep -A 20 "data:"

# Read the final output
kubectl get swrun settings-demo -o jsonpath='{.status.output}'
```
