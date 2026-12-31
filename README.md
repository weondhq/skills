<a href="https://weond.com"><img align="right" src="https://weond.com/brand/badge/runs-on-weond-dark.svg" alt="Runs on Weond"></a>

# Weond agent skills

Skills that teach AI agents to deploy and run projects on [Weond](https://weond.com). They cover deployments, backends, custom domains, local previews, analytics and the MCP server.

They work with Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Antigravity, GitHub Copilot, OpenCode and other agents that read `SKILL.md` files.

## Install

### In Claude Code, as a plugin

The plugin holds all skills, five commands and an agent that looks for the cause of failed deployments.

```bash
claude plugin marketplace add weondhq/skills
claude plugin install weond@weond
```

| Command | What it does |
| --- | --- |
| `/weond:deploy` | Deploys the project and waits for the result |
| `/weond:status` | Shows what is live, building or failed |
| `/weond:logs` | Reads build or runtime logs and explains the errors |
| `/weond:env` | Lists, sets and removes environment variables |
| `/weond:rollback` | Puts an earlier deployment back online |

### In any other agent, as skills

All skills:

```bash
npx skills add weondhq/skills
```

One skill:

```bash
npx skills add weondhq/skills --skill weond-deploy
```

The skills use the `wec` command line. A person installs it and signs in once:

```bash
curl -fsSL https://weond.com/cli | sh
export PATH="$HOME/.wec/bin:$PATH"
wec connect
```

## Skills

| Skill | Use it to |
| --- | --- |
| `weond-deploy` | Create projects, deploy, read logs, set variables, change Live Config, release in steps and roll back |
| `weond-mcp` | Connect an editor or agent to `@weond/mcp-server` |
| `weond-containers` | Run backends, server rendered apps, Dockerfiles and background workers |
| `weond-domains` | Add custom domains, verify DNS and set redirects |
| `weond-gate` | Give a local server a temporary HTTPS address |
| `weond-analytics` | Measure visits, events and Core Web Vitals |

## What it runs and what it sends

The plugin contains only text for the agent. It has no hooks, no background process and no program of its own. The agent runs the `wec` command line that you installed, in your session, and `wec` talks to `api.weond.com`. Commands that delete, replace or publish something ask you first. Environment variables are listed by name, and their values are not printed.

What Weond does with your data stands in the [privacy policy](https://weond.com/privacy). Write to support@weond.com if something does not work.

## Coming from weonc

Since version 2.0 the command is called `wec`. Run `weonc update` once more: it installs `wec` and keeps you signed in. Then run `npx skills add weondhq/skills` again to replace the old skills.

## Links

- [Documentation](https://docs.weond.com) and [Weond for AI agents](https://docs.weond.com/ai-agents)
- [Command reference](https://docs.weond.com/cli-reference)
- [License](LICENSE): MIT
- [CLI source](https://github.com/weondhq/cli) and [MCP server source](https://github.com/weondhq/mcp)
