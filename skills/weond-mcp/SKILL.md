---
name: weond-mcp
description: Connect Cursor, Claude Code, Antigravity, Windsurf, VS Code, Codex, and Gemini CLI to the official 32-tool @weond/mcp-server without pasting static API keys.
---

# Weond MCP Server Setup

Use this skill when configuring an AI coding editor or agent to manage Weond workspaces, deployments, logs, environment variables, custom domains, cron jobs, plugins, and Weond Gate tunnels directly.

## Setup Without Static API Tokens

1. Sign in once with the CLI so the local session is stored safely:
   ```bash
   curl -fsSL https://weond.com/cli | sh
   weonc connect
   ```
2. Add `@weond/mcp-server` to your MCP client configuration (`.cursor/mcp.json`, Claude Desktop/Code config, Windsurf, Antigravity, or VS Code):
   ```json
   {
     "mcpServers": {
       "weond": {
         "command": "npx",
         "args": ["-y", "@weond/mcp-server@latest"]
       }
     }
   }
   ```
3. Verify authentication from the agent by calling `weond_whoami`, then `weond_list_workspaces` and `weond_list_projects`.

## Core Tool Groups (32 Tools)

- **Workspace & projects:** `weond_whoami`, `weond_list_workspaces`, `weond_list_projects`, `weond_create_project`, `weond_delete_project`, `weond_update_project_settings`, `weond_list_templates`.
- **Deployments & logs:** `weond_queue_deployment`, `weond_cancel_deployment`, `weond_redeploy`, `weond_rollback_deployment`, `weond_get_deployment_logs`, `weond_get_runtime_logs`.
- **Usage & analytics:** `weond_get_usage`, `weond_get_project_analytics`.
- **Secrets & shared env groups:** `weond_set_env_var`, `weond_delete_env_var`, `weond_list_env_groups`, `weond_create_env_group`, `weond_set_env_group_var`, `weond_delete_env_group_var`, `weond_link_env_group`.
- **Domains & crons:** `weond_manage_domains`, `weond_manage_crons`.
- **Plugins:** `weond_list_plugins`, `weond_list_plugin_resources`, `weond_bind_plugin`, `weond_unbind_plugin`, `weond_sync_plugin`.
- **Local previews (Weond Gate):** `weond_list_gates`, `weond_get_gate_usage`, `weond_close_gate`.

Never commit plaintext secrets or `WEOND_API_TOKEN` values into repository files.
