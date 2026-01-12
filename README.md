# Docker MCP Gateway - Deploy

Runs MCP Gateway in **Dynamic Mode** with Docker secrets.

## Quick Start

```bash
docker compose up -d
```

## Connect Claude Code

```bash
claude mcp add --transport http docker-gateway http://<HOST_IP>:8811/mcp
```

## How It Works

Gateway starts with dynamic tools enabled:

| Tool | Purpose |
|------|---------|
| `mcp-find` | Search 270+ servers by keyword |
| `mcp-add` | Add server instantly (no restart) |
| `mcp-remove` | Remove server |
| `mcp-config-set` | Set API keys/config |

Example agent workflow:
1. Agent needs search → calls `mcp-find("search")`
2. Finds duckduckgo → calls `mcp-add("duckduckgo")`
3. Now can use `duckduckgo/search` tool

## Secrets Configuration

Edit `secrets.env` with your API keys:

```env
CONTEXT7_API_KEY=your_key
GITHUB_TOKEN=ghp_xxxxx
BRAVE_API_KEY=BSAxxxxx
```

Secrets are mounted via Docker secrets (more secure than env vars).

After editing, restart:
```bash
docker compose restart
```

## Files

```
deploy/
├── docker-compose.yml  # Gateway config (uses Docker secrets)
├── secrets.env         # Your API keys (gitignore this!)
└── README.md           # This file
```

## Resources

- [MCP Catalog](https://hub.docker.com/u/mcp) - Browse 270+ servers
- [Dynamic MCPs](https://www.docker.com/blog/dynamic-mcps-stop-hardcoding-your-agents-world/)
- [MCP Gateway Docs](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)
