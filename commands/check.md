---
description: Check this project before a deployment and list what would go wrong on Weond
argument-hint: "[folder]"
---

Check the project in this folder, or in the folder named here, for problems that show up on Weond only. Change nothing. Folder: $ARGUMENTS

Look at the code, then report. Check what applies:

- **Build:** a lockfile is committed, the build command exists, the output folder is right, imports match the letter case of the files.
- **Git:** work that is not committed or not pushed will not be deployed.
- **Server:** it listens on `0.0.0.0` and on `PORT`, it has a light health path, and it stops cleanly on `SIGTERM`.
- **Data:** nothing is kept on the local disk or in memory between requests. Timers in a web server stop when it sleeps.
- **Variables:** every name that the code reads is in `wec env list`, and no secret has a public prefix such as `NEXT_PUBLIC_` or `VITE_`. Look at names only.
- **Browser features:** camera, microphone, location or payments need a header in `weond.json`, see `weond-browser-permissions`.
- **Mail:** SMTP is closed, so mail has to go through an HTTP API.

Give a short list: first what would break the site, then what would be good to change, each with file and line. If nothing is wrong, say so and offer `/weond:deploy`.
