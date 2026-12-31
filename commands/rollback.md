---
description: Put an earlier deployment of a Weond project back online
argument-hint: "[project]"
---

Roll back a Weond project. Project: $ARGUMENTS

1. Without a project in the arguments, use the one this folder is linked to. If there is none, run `wec projects list` and ask.
2. Run `wec deployments list -p <project> --json` and show the live release and the ones it can go back to, with commit and time. Free and Vibe can go back to one of the last two production releases, Pro and Custom to any deployment that is kept.
3. Ask which one to use. Visitors see it at once, so wait for a clear yes.
4. Run `wec rollback <deployment-id> -p <project>`, then check with `wec deployments list` that it is live.
5. Say that a rollback does not change the Git repository: the next deployment of the branch brings the newer code back.
