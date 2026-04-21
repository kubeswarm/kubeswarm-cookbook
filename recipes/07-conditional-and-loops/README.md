# Recipe 07: Conditional Execution and Loops

Skip steps with `if`, repeat with `loop`.

## What this demonstrates

- Conditional step execution using `if` with Go template expressions
- Mutually exclusive branches in a pipeline
- Loop steps that iterate until a condition is met
- JSON output schema validation on loop steps

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

A classifier step categorizes the input as "technical" or "non-technical". Two downstream steps use `if` conditions so only one executes based on the classification. After the branch, an improver step runs in a loop - it outputs JSON with a `needsRevision` flag, and the loop continues while that flag is true, up to 3 iterations. The `outputSchema` ensures the improver returns valid JSON matching the expected structure.

## Verify

```bash
# Watch the run progress
kubectl get swrun conditional-demo -w

# Check which steps ran and their phases
kubectl get swrun conditional-demo -o yaml | grep "phase:"

# Read the final output
kubectl get swrun conditional-demo -o jsonpath='{.status.output}'
```
