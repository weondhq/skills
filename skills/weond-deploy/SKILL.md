---
name: weond-deploy
description: Deploy GitHub repositories, inspect live build and runtime logs, manage encrypted environment variables, and roll back releases on Weond using the weonc CLI or @weond/mcp-server.
---

# Weond Deploy

Use this skill when deploying a frontend or full-stack app to Weond, debugging a failed build, setting environment variables, or rolling back a broken release.

## Prerequisites

1. Install the native Rust CLI if `weonc` is missing:
   - macOS / Linux: `curl -fsSL https://weond.com/cli | sh`
   - Windows PowerShell: `irm https://weond.com/cli.ps1 | iex`
2. Authenticate once in the terminal:
   ```bash
   weonc connect
   weonc whoami
   ```

## Standard Deployment Workflow

1. Confirm the repository is pushed to GitHub (`git status`, `git push`). Production builds on Weond build directly from GitHub repositories.
2. Create and link a project from the local clone:
   ```bash
   weonc create --repo owner/my-app --name my-app --branch main --link
   ```
   Or run `weonc create` interactively to pick a GitHub repository with automatic framework detection.
3. Trigger a fresh deployment for an existing linked project:
   ```bash
   weonc deploy
   ```
   Or specify a project slug and branch:
   ```bash
   weonc deploy my-app --branch staging
   ```
4. Inspect environment variables before deploying:
   ```bash
   weonc env list -p my-app -e production
   weonc env set API_URL https://api.example.com -p my-app -e production
   weonc env pull .env.local -p my-app -e development -y
   ```
5. Debug failed builds or live runtime issues via MCP tools (`weond_get_deployment_logs`, `weond_get_runtime_logs`) or CLI (`weonc logs -p my-app`).
6. Roll back immediately if a release introduces a regression:
   ```bash
   weonc rollback -p my-app
   ```
   Or via MCP: `weond_rollback_deployment`.

## Plan Quotas to Respect

- **Free ($0/mo):** Static sites only (5 projects, 10 custom domains, 100 GB bandwidth, 1M requests, 300 build minutes).
- **Vibe ($5/mo):** 10 projects, 12 custom domains, 350 GB bandwidth, 4M requests, 750 build minutes, and 1 isolated backend container (256 MiB RAM, 0.25 vCPU) with 15-minute idle sleep and automatic instant wake on traffic.
- **Pro ($15/mo):** 20 projects, 15 custom domains, 1 TB bandwidth, 10M requests, 1,500 build minutes, and 2 isolated containers (512 MiB RAM, 0.5 vCPU each).
