---
name: weond-gate
description: Give a server on this computer a temporary HTTPS address with Weond Gate (wec gate). Use it to test on a phone, receive webhooks locally, or show work in progress to someone before it is deployed.
---

# Share a local server with Weond Gate

## Open a gate

Start the app, then give its address or port:

```bash
wec gate localhost:5173
wec gate 3000 --ttl 3600
```

The command prints an HTTPS address on `weond.app` and keeps running. Run it in the background if you have other work to do. Ctrl+C closes the gate.

```bash
wec gate list
wec gate usage
wec gate close <gate-id>
```

Over MCP, `weond_list_gates`, `weond_get_gate_usage` and `weond_close_gate` do the same. Opening a gate needs the command line, because the server runs on this computer.

## Limits

| Limit | Value |
| --- | --- |
| Lifetime | Up to 3 hours, set with `--ttl` in seconds |
| Gates a month | 20 |
| Open at once | 1 on Free and Vibe, 3 on Pro and Custom |
| One request or response | 16 MiB |
| Transfer per gate | 500 MiB |
| Requests a minute | 600 per visitor, 2,400 per gate |

## Safety

- Anyone with the address can reach the local server. Ask the person before you open a gate, and close it when the work is done.
- Browser visitors see a warning page first. Webhooks and API calls pass straight through.
- The account needs a verified email address.

Details: https://developers.weond.com/gate.md
