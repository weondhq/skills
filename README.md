<a href="https://weond.com"><img align="right" src="https://weond.com/brand/badge/runs-on-weond-dark.svg" alt="Runs on Weond"></a>

# Weond agent skills

Skills that teach AI agents to deploy and run projects on [Weond](https://weond.com). They cover deployments, backends, custom domains, local previews, analytics and the MCP server.

They work with Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Antigravity, GitHub Copilot, OpenCode and other agents that read `SKILL.md` files.

## Install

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

## Coming from weonc

Since version 2.0 the command is called `wec`. Run `weonc update` once more: it installs `wec` and keeps you signed in. Then run `npx skills add weondhq/skills` again to replace the old skills.

## Links

- [Documentation](https://developers.weond.com) and [Weond for AI agents](https://developers.weond.com/ai-agents)
- [Command reference](https://developers.weond.com/cli-reference)
- [CLI source](https://github.com/weondhq/cli) and [MCP server source](https://github.com/weondhq/mcp)
