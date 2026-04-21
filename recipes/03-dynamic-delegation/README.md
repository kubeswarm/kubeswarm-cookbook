# Recipe 03: Dynamic Delegation

Coordinator delegates to specialists at runtime.

## What this demonstrates

- Using an `entry` role that receives incoming tasks
- Runtime delegation with `canDelegate` role lists
- Leaf roles that cannot delegate further
- LLM-driven routing without a fixed pipeline

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

The SwarmTeam `support-team` designates a coordinator as the entry role. When a SwarmRun arrives, the coordinator analyzes the request and delegates to either the billing or technical specialist using the `delegate()` tool. Unlike pipeline mode, the routing decision is made by the LLM at runtime based on the user's input. Leaf roles have an empty `canDelegate` list, so the delegation chain terminates after one hop.

## Verify

```bash
# Watch the run progress
kubectl get swrun support-demo -w

# Read the final output
kubectl get swrun support-demo -o jsonpath='{.status.output}'

# Check which specialist was chosen
kubectl get swrun support-demo -o yaml | grep delegatedTo
```
