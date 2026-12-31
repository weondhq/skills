---
description: Put a finished build live, schedule it or move traffic to it in steps
argument-hint: "[now|at <time>|canary] [project]"
---

Release a build with the `weond-releases` skill. Arguments: $ARGUMENTS

1. Use the project from the arguments or the linked folder, and run `wec deployments list -p <project> --json`.
2. Show what is live and which finished builds wait, with commit and time. If none waits, say so and offer `/weond:deploy`.
3. `now` promotes the build, `at <time>` schedules it, `canary` starts with 10 percent of the traffic. Convert a local time to UTC and show both.
4. Repeat which build goes to which project and when. Wait for a clear yes, because visitors see it.
5. Run the command, then check with `wec deployments list` or `wec releases list` that it worked.
