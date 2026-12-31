---
name: weond-monitoring
description: Watch a Weond project and hear about problems. Use it to read traffic, errors, latency and uptime, set up alerts by email, Slack, Discord, Telegram or webhook, send webhooks on deployments, and forward logs to another service.
---

# Monitoring on Weond

## Look at the project

```bash
wec analytics my-app --window 24h
wec projects uptime -p my-app --days 30
wec logs my-app --runtime --follow
wec logs my-app --runtime --since 2026-12-24T00:00:00Z -n 200
wec workspaces logs --level error --search "timeout" --limit 50
```

Runtime logs are kept 24 hours on Free, 3 days on Vibe, 14 days on Pro and 30 days on Custom. Build logs are kept for 7 days.

## Alerts

```bash
wec alerts create --name "Failed deployments" --metric deploy_failed --channel email --target ops@example.com
wec alerts create --name "Many errors" --metric 5xx_rate --threshold 5 --window-minutes 10 --channel email --target ops@example.com --project my-app
wec alerts test <rule-id>
```

| Metric | Fires when |
| --- | --- |
| `deploy_failed`, `deploy_finished` | A deployment fails, or any one is done |
| `auto_rollback` | Weond went back to the previous release |
| `cron_failed` | A cron job failed after its last retry |
| `5xx_rate`, `5xx_count` | Too many server errors |
| `p95_latency_ms` | Answers get slow |
| `healthcheck_failures`, `runtime_error_logs` | A backend is not well |

Channels are `email`, `slack`, `discord`, `telegram` and `webhook`. The address of a Slack, Discord or Telegram channel is a secret: the person runs that command in their own terminal. Always send a test.

A good start for a live project: `deploy_failed`, `5xx_rate` and `cron_failed`.

## Webhooks for your own server

```bash
wec webhooks events
wec webhooks create https://example.com/weond --events deployment.failed,domain.verified
wec webhooks deliveries
wec webhooks retry <delivery-id>
```

The signing secret is shown once. Answer with a 2xx status within 10 seconds and skip an `id` that was handled before, because a delivery is repeated up to five times. How to check the signature: https://docs.weond.com/webhooks.md

## Forward logs (Custom)

`wec drains create --name logs --url https://logs.example.com/weond --format ndjson --sources runtime,edge`, then `wec drains test <drain-id>`.

Details: https://docs.weond.com/logs-drains.md
