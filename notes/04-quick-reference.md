# Quick Reference

## Current Setup (Dynamic Mode - Recommended)

- **Gateway URL:** http://localhost:8811/mcp
- **Container:** mcp-gateway
- **Mode:** Dynamic (agent discovers & adds servers)
- **Transport:** streaming

## Claude Code Integration

```bash
claude mcp add --transport http docker-gateway http://localhost:8811/mcp
```

## Start Gateway (Dynamic Mode)

```bash
cd /path/to/deploy
docker compose up -d
```

Or standalone:
```bash
docker run -d --name mcp-gateway \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v ./secrets.env:/.env:ro \
  -p 8811:8811 \
  docker/mcp-gateway \
  --port=8811 \
  --transport=streaming
```

Note: NO `--servers` flag = dynamic tools enabled

## Dynamic Tools Available

| Tool | What It Does |
|------|--------------|
| mcp-find | Search 270+ servers by keyword |
| mcp-add | Add server (no restart needed) |
| mcp-remove | Remove server |
| mcp-config-set | Set API keys/config |

## Add API Keys

Edit `secrets.env`:
```
CONTEXT7_API_KEY=your_key
GITHUB_TOKEN=ghp_xxxxx
BRAVE_API_KEY=BSAxxxxx
```

Then restart: `docker compose restart`

## Sources

- Catalog: https://hub.docker.com/u/mcp
- Gateway Repo: https://github.com/docker/mcp-gateway
- Dynamic MCPs: https://www.docker.com/blog/dynamic-mcps-stop-hardcoding-your-agents-world/
