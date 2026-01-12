# MCP Gateway Concepts & Configuration

## Transports Supported

| Transport | Protocol | Use Case |
|-----------|----------|----------|
| `stdio` | stdin/stdout | Local clients (Claude Desktop) |
| `sse` | HTTP + Server-Sent Events | One-way streaming |
| `streaming` | HTTP bidirectional | **Best for containers** |

Chose `streaming` because:
- Container runs as a service
- Any MCP-compatible client can connect via HTTP
- Standard endpoint: `http://localhost:8811/mcp`

## Server Selection

Two approaches:
```bash
--servers=x,y,z       # Explicit list (lean, fast)
--enable-all-servers  # Everything (~200 servers, heavy)
```

Many servers need API keys to function. Zero-config servers:
- duckduckgo, fetch, memory, time, filesystem, git, etc.

## Secrets Configuration

### Option 1: .env file
```bash
-v ~/mcp-secrets.env:/.env:ro
```

### Option 2: Config directory
```bash
-v ~/.docker/mcp:/root/.docker/mcp:ro
```

Config file: `~/.docker/mcp/config.yaml`

## Key Insight: MCP is Stateful

MCP protocol requires persistent connections. HTTP testing with curl is tricky.
Clients (Claude Code, VS Code, etc.) handle the stateful session automatically.

## Dynamic Updates

- Catalog fetched fresh on gateway start
- Server images pulled with latest digests
- Change servers by restarting with different `--servers` flag
