---
description: Review the firewall, headers and access of a Weond project
argument-hint: "[project]"
---

Review the security of a Weond project. Change nothing. Project: $ARGUMENTS

1. Use the project from the arguments or the linked folder. Run `wec projects get -p <project> --json` and `wec analytics security -p <project> --range 7d`.
2. In this repository, look for secrets in variables with a public prefix, secrets in committed files, and server routes without a check of who is calling.
3. Check who can open previews, whether login pages are protected against guessing, and whether `weond.json` opens more browser features or frames than the site needs.
4. Report what matters first. For each point: what it is, what could happen, and the smallest fix as a command or a code change. Say which fixes need Pro or Custom.

Never print a secret that you find. Name the file and line.
