---
description: Deploy this project to Weond and wait for the result
argument-hint: "[project] [branch]"
---

Deploy to Weond with the `weond-deploy` skill. Arguments, if any: $ARGUMENTS

1. Run `wec whoami`. If `wec` is missing or nobody is signed in, tell the person what to do and stop.
2. Find the project: the first argument, or the project this folder is linked to. If there is neither, run `wec projects list` and ask which one it is, or offer to create a new one.
3. Weond builds what is in the Git repository. If there are changes that are not committed or not pushed, say so and ask before you commit or push them.
4. Run `wec deploy <project> --wait`, with `--branch <branch>` when a branch was named. Without a branch it is a production release, so say that first.
5. If the build fails, read the log, name the cause and suggest a fix. Do not deploy again until the person agrees.
6. End with the address of the site and the state of the deployment.
