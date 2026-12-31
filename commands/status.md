---
description: Show the latest deployments of a Weond project and whether it is live
argument-hint: "[project]"
---

Show the state of a Weond project. Change nothing. Project: $ARGUMENTS

1. Without a project in the arguments, use the one this folder is linked to. If there is none, run `wec projects list` and ask.
2. Run `wec projects get -p <project> --json` and `wec deployments list -p <project> --json`.
3. Answer in a few lines: what is live, since when and from which commit, what is building, and the last failure if it is newer than the live release.
4. If the latest deployment failed, offer `/weond:logs`.
