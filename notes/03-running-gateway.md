# Running the MCP Gateway

## Command Used

```bash
docker run -d --name mcp-gateway \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -p 8811:8811 \
  docker/mcp-gateway \
  --servers=duckduckgo,fetch,memory,time \
  --port=8811 \
  --transport=streaming
```

## What Each Flag Does

| Flag | Purpose |
|------|---------|
| `-d` | Run detached (background) |
| `--name mcp-gateway` | Container name for easy reference |
| `-v /var/run/docker.sock:...` | Let gateway spawn MCP server containers |
| `-p 8811:8811` | Expose gateway port |
| `--servers=...` | Which MCP servers to enable |
| `--port=8811` | Gateway listens on this port |
| `--transport=streaming` | HTTP bidirectional protocol |

## Result

Gateway URL: `http://localhost:8811/mcp`

### Tools Available (14 total)

| Server | Tools | Description |
|--------|-------|-------------|
| duckduckgo | 2 | Web search |
| fetch | 1 | Fetch web content |
| memory | 9 | Persistent knowledge graph |
| time | 2 | Time/timezone utilities |

## Container Resource Limits (per MCP server)

- CPU: 1 core
- Memory: 2GB
- Network: bridge mode
- Security: no-new-privileges

## Useful Commands

```bash
# Check status
docker ps --filter name=mcp-gateway

# View logs
docker logs mcp-gateway

# Stop
docker stop mcp-gateway

# Restart with different servers
docker rm mcp-gateway
docker run -d --name mcp-gateway ... --servers=NEW,LIST
```
