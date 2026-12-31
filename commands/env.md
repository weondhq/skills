---
description: List, set or pull environment variables of a Weond project
argument-hint: "[action] [KEY]"
---

Manage the environment variables of a Weond project. Arguments: $ARGUMENTS

- `list`, or no argument: `wec env list -p <project> -e production`. It shows names, not values.
- `set KEY`: ask for the environment. A value that is not secret, such as a public address, goes with `wec env set KEY <value> -p <project> -e <environment>`. Never ask for a secret in the chat: give the person `wec env set KEY --value-stdin -p <project> -e <environment>` to run in their own terminal, where they paste the value.
- Removing a variable: say which project and environment it is. The person removes it under Variables in the dashboard.
- `pull`: `wec env pull -p <project> -e development` writes the development values to a local file. Check first that Git ignores this file.

Use the project this folder is linked to, or ask. Never print the value of a variable. After a change, say that it counts from the next deployment and offer `/weond:deploy`.
