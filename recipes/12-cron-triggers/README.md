# Recipe 12: Cron Triggers

Scheduled agent execution via SwarmEvent.

## What this demonstrates

- SwarmEvent with cron-based scheduling
- Template expressions in triggered prompts
- Concurrency policy to prevent overlapping runs
- Suspending and resuming triggers without deletion

## Prerequisites

- A running Kubernetes cluster with the kubeswarm operator installed
- LLM API credentials stored in a Secret named `llm-keys`

## Usage

```bash
kubectl apply -f trigger.yaml
```

## How it works

The manifest defines a reporter agent and a SwarmEvent that fires on a cron schedule (weekdays at 9am). Each trigger creates a new SwarmRun targeting the reporter agent, injecting the fire timestamp via `{{ .trigger.firedAt }}` into the prompt. The `concurrencyPolicy: Forbid` setting skips a trigger if the previous run is still active. Setting `suspended: true` pauses the schedule without deleting the resource.

## Verify

```bash
# Watch for new runs as they trigger
kubectl get swrun -w

# Check trigger status and next fire time
kubectl get swarmevent daily-report -o yaml | grep -A 5 "status:"

# Suspend the trigger
kubectl patch swarmevent daily-report --type merge -p '{"spec":{"suspended":true}}'
```
