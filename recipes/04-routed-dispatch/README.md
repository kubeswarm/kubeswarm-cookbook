# Recipe 04: Routed Dispatch

LLM picks agent by capability via registry.

## What this demonstrates

- Advertising agent capabilities via SwarmAgent `capabilities` field
- Creating a SwarmRegistry to index agents by namespace
- LLM-based routing that matches tasks to the best agent
- Fallback agent when no capability matches

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f agents.yaml -f registry.yaml
```

## How it works

Two SwarmAgents (math-solver and translator) each declare capabilities with names, descriptions, and tags, and opt into the `default` SwarmRegistry. The SwarmTeam `routed-team` uses a routing section that references the registry and a lightweight model to select the best agent for each incoming task. If no capability matches, the fallback agent handles the request. The registry is namespace-scoped with a max delegation depth of 3.

## Verify

```bash
# Watch the run progress
kubectl get swrun route-demo -w

# Check which agent was selected
kubectl get swrun route-demo -o jsonpath='{.status.steps[0].resolvedAgent}'

# Read the final output
kubectl get swrun route-demo -o jsonpath='{.status.output}'
```
