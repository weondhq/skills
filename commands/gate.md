---
description: Give the app on this computer a temporary HTTPS address
argument-hint: "[port] [minutes]"
---

Open a Weond Gate with the `weond-gate` skill. Arguments: $ARGUMENTS

1. Find the port: the first argument, or the dev server that runs now. If none runs, offer to start it.
2. Say that anybody with the address can open the app, and how long it will be open. Wait for a yes.
3. Run `wec gate <port> --ttl <seconds>` in the background. The longest time is 3 hours.
4. Give the address. When the work is done, close it with `wec gate close <gate-id>`.
