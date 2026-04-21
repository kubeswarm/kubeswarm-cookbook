# Recipe 08: Budget and Policy

Cost limits, model restrictions, compliance.

## What this demonstrates

- SwarmBudget with daily spending limits and hard stops
- SwarmPolicy with model allow/deny lists
- Tool restrictions at the namespace level
- Compliance requirements (budgetRef, audit logging)

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f governance.yaml
```

## How it works

The SwarmBudget `team-budget` sets a $100/day limit with an 80% warning threshold and a hard stop that blocks new runs when exceeded. The SwarmPolicy `ns-policy` enforces model restrictions (only `claude-*` and `gpt-*` allowed), denies shell and exec tools, and requires every agent to reference a budget and enable audit logging. The compliant agent demonstrates all required fields. Agents that violate the policy are rejected by the validating webhook at admission time.

## Verify

```bash
# Check policy status
kubectl get swarmpolicy ns-policy -o yaml | grep -A 5 "agentCount"

# Check budget status
kubectl get swarmbudgets team-budget -o yaml | grep -A 5 "status:"

# Try creating a non-compliant agent (should be rejected)
# kubectl apply -f - <<< '{"apiVersion":"kubeswarm.io/v1alpha1","kind":"SwarmAgent","metadata":{"name":"bad"},"spec":{"model":"llama:free","prompt":{"inline":"test"}}}'
```
