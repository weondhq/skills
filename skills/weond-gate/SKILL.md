---
name: weond-gate
description: Share a local development server over a temporary authenticated HTTPS URL using Weond Gate (weonc gate).
---

# Weond Gate Local Previews

Use this skill when you want to preview a local dev server on a phone, test webhooks from Stripe/Polar/GitHub, or share work in progress with a teammate before pushing to GitHub.

## Usage

1. Start your local app (for example on port `3000` or `5173`).
2. Open an authenticated HTTPS Gate tunnel:
   ```bash
   weonc gate 3000
   ```
3. Manage active Gates via CLI or MCP (`weond_list_gates`, `weond_get_gate_usage`, `weond_close_gate`).

## Built-In Guardrails

- Up to 3 hours maximum lifetime per Gate tunnel.
- Up to 20 Gates per month included per workspace.
- Built-in rate limiting (600 req/min per client IP, 2,400 req/min per Gate).
- Press `Ctrl+C` or call `weond_close_gate` to immediately tear down the public edge route.
