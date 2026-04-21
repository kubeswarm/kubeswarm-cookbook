# Recipe 06: Validation Gates

Regex + semantic + reject pattern validation on step output.

## What this demonstrates

- Regex-based output validation with `contains`
- Prompt injection defense via `rejectPatterns`
- LLM-powered semantic validation
- Automatic retry on validation failure

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f team.yaml
```

## How it works

The pipeline has two steps: a generator produces claims and a checker verifies them. The checker step has a `validate` block with three layers of defense. First, a regex ensures the output contains the word "verified". Second, reject patterns block common prompt injection phrases. Third, a semantic check uses a separate LLM call to verify the output contains a clear verdict for each claim. If any validation fails, the step retries up to 2 times before marking the run as failed.

## Verify

```bash
# Watch the run progress
kubectl get swrun validation-demo -w

# Check validation events
kubectl get events --field-selector reason=StepValidationPassed

# Read the final output
kubectl get swrun validation-demo -o jsonpath='{.status.output}'
```
