---
name: weond-crons
description: Run work on a schedule or later on Weond. Use it for cron jobs, reminders and delayed calls that an app plans itself, retries, time zones, checking that a call really comes from Weond, and finding out why a job failed.
---

# Scheduled work on Weond

Choose by the kind of work:

| Work | Use |
| --- | --- |
| Runs at fixed times and then ends | A cron job |
| Has to happen once, later, because of something in the app | A planned call |
| Runs all the time, such as a queue or a bot | A background worker, see `weond-containers` |

A timer inside a web backend is no choice: the backend stops after 5 minutes without requests, and the timer with it.

## Cron jobs

A job sends an HTTP request to a path of the project and wakes a sleeping backend.

```bash
wec crons add nightly-sync "0 0 * * *" /api/cron/sync -p my-app --method POST --retries 3 --time-zone Europe/Berlin
wec crons list -p my-app
wec crons run <cron-id>
wec crons runs <cron-id>
wec crons toggle <cron-id> --disable
```

- Five fields: minute, hour, day of month, month, day of week. Times are in UTC without `--time-zone`.
- The smallest interval is 15 minutes on Free and Vibe, or 1 minute with credit. Pro and Custom allow 1 minute.
- The path is public. With `--generate-secret` Weond signs each request, and the handler checks the signature. The secret is printed once, so the person runs that command in their own terminal and saves it as a variable.
- Make the handler safe to run twice, because a retry can repeat work that was half done.
- Jobs wait during maintenance mode.

## A job failed

`wec crons runs <cron-id>` shows status code, duration and error of the last 50 runs. Then read the runtime log around that time with `wec logs my-app --runtime --since <time>`. 404 means a wrong path, 401 or 403 means the handler or a login page refused the call, 5xx is an error in the code.

To hear about it next time:

```bash
wec alerts create --name "Failed cron jobs" --metric cron_failed --channel email --target ops@example.com
```

## Calls that the app plans

The app can ask Weond to call one of its own paths later, up to a year ahead, for example for a reminder in two hours. The call can carry a body of up to 64 KB and an own id, so that planning it twice does not create a second call.

`wec crons calls -p my-app` lists what is waiting and `wec crons cancel-call <call-id> -p my-app` cancels one. The person makes the key for this under Cron Jobs in the dashboard.
