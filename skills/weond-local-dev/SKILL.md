---
name: weond-local-dev
description: Run a Weond project on this computer with wec dev. Use it to link a folder, start the app with its development variables, test weond.json redirects and headers before a deployment, and find differences between local and live.
---

# Local development with Weond

```bash
wec link my-app
wec dev --command "<start command>"
```

`wec dev` pulls the development variables of the project, starts the command and serves the app at `http://127.0.0.1:3000` with the same rules from `weond.json` as the live site. It keeps running, so start it in the background when you have more to do.

```bash
wec dev --upstream 127.0.0.1:5173 --environment preview
wec dev --no-pull --command "<start command>"
```

- `--upstream` uses a server that runs already.
- `--no-pull` uses only the variables of your local file.
- With `devCommand` in `weond.json`, `wec dev` alone is enough.
- Secret production values cannot be downloaded. Save a value of its own for development.

## It works here but not on Weond

| Sign on the live site | Cause |
| --- | --- |
| File or module not found | Letter case in an import, or Git ignores the file |
| A variable is empty | It is missing in production, or the project was not deployed after the change |
| 502 or a failed health check | The server listens on `127.0.0.1` or a fixed port in place of `0.0.0.0` and `PORT` |
| Uploaded files disappear | The disk is cleared. Use an object store |
| Camera, location or payment is refused | The browser permission is off, see `weond-browser-permissions` |
| Emails do not go out | SMTP ports are closed. Use the HTTP API of the mail service |
| Database does not answer | Its port is closed for outgoing connections, see `weond-services` |

