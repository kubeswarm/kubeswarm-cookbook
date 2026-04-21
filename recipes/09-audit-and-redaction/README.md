# Recipe 09: Audit Trail with Redaction

Structured logs with PII/secret scrubbing.

## What this demonstrates

- Verbose audit logging with `auditLog.mode: verbose`
- Field-level redaction via glob patterns
- Automatic PII scrubbing (emails, IPs, phone numbers)
- Secret pattern detection (sk-*, key-*, token-*)

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f agent.yaml
```

## How it works

The SwarmAgent `audited-agent` has two layers of redaction configured. The `auditLog.redact` field uses glob patterns to scrub specific fields like apiKey, password, and token from structured audit entries. The `logging.redaction` section enables automatic pattern-based scrubbing for secrets (matching sk-*, key-*, token-*) and PII (emails, IPs, phone numbers). The demo SwarmRun intentionally includes an email and API key in the prompt to verify that both appear as [REDACTED] in the logs.

## Verify

```bash
# Watch the run progress
kubectl get swrun audit-demo -w

# Check logs for redacted output
kubectl logs -l kubeswarm.io/agent=audited-agent | grep llm.turn

# Confirm PII and secrets are scrubbed
kubectl logs -l kubeswarm.io/agent=audited-agent | grep REDACTED
```
