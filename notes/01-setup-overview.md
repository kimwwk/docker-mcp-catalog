# Docker MCP Gateway Setup Notes

## Date: 2026-01-11

## Environment
- OS: Debian 13 (trixie) on WSL2
- Docker: Engine 29.1.3 (NOT Docker Desktop)
- Architecture: x86_64 (amd64)

## Key Discovery: Docker Desktop NOT Required

Docker MCP Toolkit consists of two parts:
1. **MCP Toolkit** - GUI in Docker Desktop (requires Desktop)
2. **MCP Gateway** - The engine underneath (open source, standalone)

We can use MCP Gateway without Docker Desktop via:
- Pre-built binary from GitHub releases
- Build from source
- **Docker container** (chosen approach)

## Architecture

```
Docker MCP Catalog (cloud)     ← Docker maintains, 200+ servers
        │
        ▼ fetched at runtime
MCP Gateway Container          ← We control --servers list
        │
        ▼ pulls on-demand
MCP Server Images (mcp/*)      ← Docker signs & updates
```

## Installation Method Chosen: Container

Why container approach:
- No CLI plugin installation needed
- Just `docker run` with the image
- Self-contained, easy to update
- Works with Docker Engine only
