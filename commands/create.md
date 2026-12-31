---
description: Put a Git repository online as a new Weond project
argument-hint: "[owner/repo] [name]"
---

Create a new project on Weond. Arguments, if any: $ARGUMENTS

1. Run `wec whoami`. If nobody is signed in, say what to do and stop.
2. Find the repository: the first argument, or the Git remote of this folder. It has to be on GitHub, GitLab or Bitbucket, and the latest work has to be pushed.
3. Run `wec repos inspect <owner/repo>` and compare the answer with the project. Use the `weond-frameworks` skill when the framework or the folder is wrong.
4. Say what you will create: name, branch, static site or backend, and what it needs. A backend needs Pro or prepaid credit. Wait for a yes.
5. Run `wec create --repo <owner/repo> --name <name> --branch <branch> --link`.
6. If the code reads variables that are missing, list their names. The person saves secrets in their own terminal, see `weond-variables`.
7. End with the address of the site.
