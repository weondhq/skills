<a href="https://weond.com"><img align="right" src="https://weond.com/brand/badge/runs-on-weond-dark.svg" alt="Runs on Weond"></a>

# Weond agent skills

Skills that teach AI agents to deploy and run projects on [Weond](https://weond.com). They cover the way from the first deployment to domains, releases, protection, monitoring and cost.

They work with Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Antigravity, GitHub Copilot, OpenCode and other agents that read `SKILL.md` files.

## Install

### In Claude Code, as a plugin

The plugin holds all skills, twelve commands and three agents.

```bash
claude plugin marketplace add weondhq/skills
claude plugin install weond@weond
```

| Command | What it does |
| --- | --- |
| `/weond:create` | Puts a Git repository online as a new project |
| `/weond:check` | Looks for problems before a deployment |
| `/weond:deploy` | Deploys the project and waits for the result |
| `/weond:status` | Shows what is live, building or failed |
| `/weond:logs` | Reads build or runtime logs and explains the errors |
| `/weond:env` | Lists, sets and removes environment variables |
| `/weond:domain` | Connects a domain and helps with DNS |
| `/weond:release` | Puts a build live, schedules it or moves traffic in steps |
| `/weond:rollback` | Puts an earlier deployment back online |
| `/weond:gate` | Gives the app on your computer a temporary HTTPS address |
| `/weond:security` | Reviews the firewall, headers and access |
| `/weond:usage` | Shows what was used this month and what is left |

| Agent | What it finds out |
| --- | --- |
| `deployment-debugger` | Why a deployment fails or an app answers with errors |
| `migration-planner` | What has to change to move a project from another host |
| `performance-reviewer` | Why a site is slow and what helps most |

The agents read and report. They change nothing.

### In any other agent, as skills

All skills:

```bash
npx skills add weondhq/skills
```

One skill:

```bash
npx skills add weondhq/skills --skill weond-deploy
```

The skills use the `wec` command line. Install it as described at [docs.weond.com/cli](https://docs.weond.com/cli) and sign in once with `wec connect`.

## Skills

| Skill | Use it to |
| --- | --- |
| `weond-deploy` | Create projects, deploy, read logs and roll back |
| `weond-frameworks` | Set build command, output folder and root directory, and fix failing builds |
| `weond-variables` | Manage environment variables and secrets |
| `weond-releases` | Stage, schedule and split releases, protect previews |
| `weond-containers` | Run backends, server rendered apps, Dockerfiles and background workers |
| `weond-crons` | Run work on a schedule or later |
| `weond-services` | Connect Supabase, Upstash, Resend, Sentry or any other database |
| `weond-domains` | Add custom domains, verify DNS and set redirects |
| `weond-routing` | Write `weond.json`: redirects, rewrites, headers, maintenance mode |
| `weond-browser-permissions` | Fix a camera, location or payment that works on localhost only, and empty iframes |
| `weond-caching` | Decide what stays in the cache and refresh pages |
| `weond-firewall` | Block, limit and check visitors, and react to attacks |
| `weond-live-config` | Change feature flags and small settings without a deployment |
| `weond-draft-mode` | Show unpublished content of a CMS |
| `weond-ogimage` | Draw social preview images |
| `weond-analytics` | Measure visits, events and Core Web Vitals |
| `weond-monitoring` | Read traffic and errors, set up alerts and webhooks |
| `weond-costs` | Understand usage, credit and spending limits |
| `weond-teams` | Invite people, choose roles and move projects |
| `weond-migrate` | Move a project from Vercel, Netlify or another host |
| `weond-local-dev` | Run a project on your computer with `wec dev` |
| `weond-gate` | Give a local server a temporary HTTPS address |
| `weond-mcp` | Connect an editor or agent to `@weond/mcp-server` |

## Examples

Ask in your own words. The agent picks the skill.

- "Put this repository online on Weond and tell me the address." It checks the build settings, says what it will create and waits for your yes.
- "The last deployment of my-app failed. Find out why." It reads the build log, compares it with the code and names the cause and the smallest fix.
- "The camera works on localhost but not on our Weond site." It recognizes the browser permission and shows the lines for `weond.json`.
- "We want to move our Next.js shop from Vercel to Weond. What do we have to change?" It reads the repository and writes a plan in order. Nothing is changed.
- "Connect shop.example.com to my-app without breaking our email." It shows the DNS records that you have to add and checks them afterwards.

## If something does not work

| Sign | What to do |
| --- | --- |
| `wec: command not found` | Install it as described at [docs.weond.com/cli](https://docs.weond.com/cli) and open a new terminal |
| "Sign in needed", exit code 3 | Run `wec connect` and approve it in the browser |
| The agent answers without using Weond | Name Weond in your question, or start with a command such as `/weond:check` |
| A command or option is unknown | Run `wec update` |
| The agent sees another workspace | Run `wec workspaces list`, then `wec workspaces use <name>` |

Questions go to support@weond.com, security problems to security@weond.com.

## What it runs and what it sends

The plugin contains only text for the agent. It has no hooks, no background process and no program of its own. The agent runs the `wec` command line that you installed, in your session, and `wec` talks to `api.weond.com`. Commands that delete, replace or publish something ask you first. Environment variables are listed by name, and their values are not printed.

What Weond does with your data stands in the [privacy policy](https://weond.com/privacy).

## Coming from weonc

Since version 2.0 the command is called `wec`. Run `weonc update` once more: it installs `wec` and keeps you signed in. Then run `npx skills add weondhq/skills` again to replace the old skills.

## Links

- [Documentation](https://docs.weond.com) and [Weond for AI agents](https://docs.weond.com/ai-agents)
- [Command reference](https://docs.weond.com/cli-reference)
- [License](LICENSE): MIT
- [CLI source](https://github.com/weondhq/cli) and [MCP server source](https://github.com/weondhq/mcp)
