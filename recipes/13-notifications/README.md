# Recipe 13: Notifications

Webhook/Discord/Slack alerts on run events.

## What this demonstrates

- SwarmNotify with webhook channel configuration
- Event filtering (TeamSucceeded, TeamFailed, BudgetWarning, BudgetExceeded)
- Template-based message formatting
- Rate limiting to prevent notification floods

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`
- A Discord or Slack incoming webhook URL

## Usage

Replace `YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN` in `notify.yaml` with your actual webhook URL, then:

```bash
kubectl apply -f notify.yaml
```

## How it works

The SwarmNotify `team-alerts` defines which events trigger notifications and where to send them. The webhook channel posts a JSON payload to Discord (or any HTTP endpoint) using a template that includes the event type, run name, team, phase, and token count. The `rateLimitSeconds: 60` setting prevents flooding by enforcing a minimum interval between notifications. The SwarmTeam references the notification policy via `notifyRef`.

## Verify

```bash
# Watch the run progress
kubectl get swrun notify-demo -w

# Check your Discord/Slack channel for the notification

# Read the final output
kubectl get swrun notify-demo -o jsonpath='{.status.output}'
```
