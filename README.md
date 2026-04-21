<p align="center">
  <img src="https://assets.kubeswarm.io/logo.svg" width="200" alt="kubeswarm">
</p>

<h3 align="center">kubeswarm - cookbook</h3>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License"></a>
</p>

Production-ready recipes for [kubeswarm](https://github.com/kubeswarm/kubeswarm) - AI agent orchestration on Kubernetes.

Each recipe is self-contained with a README and YAML files you can apply directly. Every recipe has been validated against the v0.2.0 CRD schema.

Full documentation at **[docs.kubeswarm.io](https://docs.kubeswarm.io)**.

## Recipes

### Getting Started

| # | Recipe | What you learn |
|---|--------|---------------|
| 01 | [Standalone Agent](recipes/01-standalone-agent/) | Deploy a single agent, trigger a task, read the result |
| 02 | [Pipeline Team](recipes/02-pipeline-team/) | Multi-step DAG with data flow between agents |
| 03 | [Dynamic Delegation](recipes/03-dynamic-delegation/) | Coordinator routes tasks to specialists at runtime |
| 04 | [Routed Dispatch](recipes/04-routed-dispatch/) | LLM-driven capability-based agent selection via registry |
| 05 | [Advisor Pattern](recipes/05-advisor-pattern/) | Agents consult each other with context propagation |

### Features

| # | Recipe | What you learn |
|---|--------|---------------|
| 06 | [Validation Gates](recipes/06-validation-gates/) | Regex, semantic (LLM-judged), and reject pattern validation |
| 07 | [Conditional and Loops](recipes/07-conditional-and-loops/) | Skip steps with `if`, repeat steps with `loop` |
| 08 | [Budget and Policy](recipes/08-budget-and-policy/) | Cost limits, model restrictions, compliance enforcement |
| 09 | [Audit and Redaction](recipes/09-audit-and-redaction/) | Structured audit trail with PII and secret scrubbing |
| 10 | [Settings Composition](recipes/10-settings-composition/) | Shared prompt fragments and security defaults |

### Operations

| # | Recipe | What you learn |
|---|--------|---------------|
| 11 | [S3 Artifacts](recipes/11-s3-artifacts/) | Save pipeline output to S3/MinIO |
| 12 | [Cron Triggers](recipes/12-cron-triggers/) | Scheduled agent execution with SwarmEvent |
| 13 | [Notifications](recipes/13-notifications/) | Discord/Slack/webhook alerts on run completion |
| 14 | [Context Compression](recipes/14-context-compression/) | Compress verbose output before passing to downstream steps |

## Prerequisites

- Kubernetes cluster (Kind, k3s, EKS, GKE, etc.)
- kubeswarm operator installed:

```bash
helm repo add kubeswarm https://kubeswarm.github.io/helm-charts/
helm repo update
helm install kubeswarm kubeswarm/kubeswarm \
  --namespace kubeswarm-system \
  --create-namespace
```

- An LLM API key. Recipes use `claude-sonnet-4-20250514` by default. Any OpenAI-compatible provider works - just change the model name and secret.

```bash
kubectl create secret generic llm-keys -n default \
  --from-literal=OPENAI_API_KEY=your-key \
  --from-literal=OPENAI_BASE_URL=https://api.openai.com/v1
```

## Quick start

```bash
# Apply recipe 01
kubectl apply -f recipes/01-standalone-agent/agent.yaml

# Watch the run
kubectl get swrun -w

# Check the result
kubectl get swrun hello-test -o jsonpath='{.status.output}'
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to add a recipe.

## License

Apache 2.0 - see [LICENSE](LICENSE).
