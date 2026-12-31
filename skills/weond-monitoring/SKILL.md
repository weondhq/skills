---
name: weond-monitoring
description: Watch a Weond project and hear about problems. Use it to read traffic, errors, latency and uptime, to search runtime logs, and to set up alerts by email for failed deployments, server errors, slow answers or failed cron jobs.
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

An alert by email goes to the address that the person names. Chat channels are set up in the dashboard. Always send a test.

A good start for a live project: `deploy_failed`, `5xx_rate` and `cron_failed`.

## What to do when an alert arrives

1. `wec deployments list -p my-app`: did something go live shortly before?
2. `wec logs my-app --runtime --since <time>`: the first error is usually the cause, the rest follows from it.
3. If a release caused it, a rollback is faster than a fix. Ask the person first, see `weond-releases`.
