# Weond Agent Skills

Official Agent Skills for deploying static sites, full-stack containers, custom domains, localhost Gate previews, and browser analytics on [Weond](https://weond.com/vibecoding).

## Install All Skills

```bash
npx skills add weondhq/skills
```

## Install a Single Skill

```bash
npx skills add weondhq/skills --skill weond-deploy
npx skills add weondhq/skills --skill weond-mcp
npx skills add weondhq/skills --skill weond-containers
npx skills add weondhq/skills --skill weond-domains
npx skills add weondhq/skills --skill weond-gate
npx skills add weondhq/skills --skill weond-analytics
```

Works with Claude Code, Cursor, Antigravity, Windsurf, Codex, Gemini CLI, GitHub Copilot, and OpenCode.

## Included Skills

| Skill | Purpose |
| --- | --- |
| `weond-deploy` | Import GitHub repositories, deploy builds, read logs, and roll back releases with `weonc` and MCP. |
| `weond-mcp` | Configure `@weond/mcp-server` (32 tools) using your active `weonc connect` session without static tokens. |
| `weond-containers` | Deploy full-stack apps, APIs, Dockerfiles, and background workers on gVisor-isolated Weond Engines. |
| `weond-domains` | Attach custom domains with `ns1.weond.app` and `ns2.weond.app` nameservers, automatic TLS 1.3, and 307/308 redirects. |
| `weond-gate` | Expose a local dev server over a temporary authenticated HTTPS preview URL with `weonc gate`. |
| `weond-analytics` | Add `@weond/analytics` and `@weond/speed-insights` to Next.js, React, and vanilla web apps. |

## Links

- Vibe Coding on Weond: https://weond.com/vibecoding
- Documentation: https://docs.weond.com
- CLI: https://github.com/weondhq/cli
- MCP Server: https://github.com/weondhq/mcp
