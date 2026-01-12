# Dynamic Mode - The Optimal Approach

## Discovery Date: 2026-01-11

## Key Insight

Two modes exist:

| Mode | Config | Dynamic Tools | Use Case |
|------|--------|---------------|----------|
| Static | `--servers=x,y,z` | Disabled | Fixed list, lean |
| **Dynamic** | No --servers flag | **Enabled** | Agent-driven discovery |

## Dynamic Mode Tools

| Tool | Purpose |
|------|---------|
| `mcp-find` | Search 270+ catalog servers by keyword |
| `mcp-add` | Add server to session (no restart) |
| `mcp-remove` | Remove server from session |
| `mcp-config-set` | Set API keys/config values |
| `code-mode` | Compose multi-tool JavaScript workflows |
| `mcp-exec` | Execute tools in current session |
| `mcp-discover` | Prompt for learning dynamic management |

## Agent Workflow Example

```
User: "Search the web for Docker MCP"

Agent thinking:
1. I need search capability
2. Call mcp-find("search")
3. Found: duckduckgo, brave, exa, tavily...
4. Call mcp-add("duckduckgo") - no API key needed
5. Now call duckduckgo/search("Docker MCP")
6. Return results to user
```

## docker-compose.yml (Dynamic Mode)

```yaml
services:
  mcp-gateway:
    image: docker/mcp-gateway:latest
    container_name: mcp-gateway
    restart: unless-stopped
    ports:
      - "8811:8811"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./secrets.env:/.env:ro
    command:
      - "--port=8811"
      - "--transport=streaming"
    environment:
      - TZ=UTC
```

Note: NO `--servers` flag = dynamic tools enabled

## Secrets Still Work

The `secrets.env` file is still mounted. When agent adds a server
that needs API key (e.g., context7), it reads from the env file.

## Sources

- [Dynamic MCPs Blog](https://www.docker.com/blog/dynamic-mcps-stop-hardcoding-your-agents-world/)
- [MCP Gateway Docs](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)
