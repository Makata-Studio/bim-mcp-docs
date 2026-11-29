# Bim MCP Server

Connect your AI agent to [Bim](https://usebim.app) — the web design-review tool. Read feedback threads, post comments, resolve issues, and check deployments directly from your agent.

## Connect

**Server URL**
```
https://mcp.usebim.app/mcp
```

**Claude Code**
```bash
claude mcp add --transport http --scope user bim https://mcp.usebim.app/mcp
```

**Claude Desktop, Cursor, Windsurf, and other MCP clients**

Search "Bim" in the Connectors directory, or add the server URL manually.

On first tool call the browser opens → sign in with Google → done. No token to copy.

## PAT fallback

For clients that don't support MCP OAuth, generate a Personal Access Token in Bim and pass it as the `Authorization: Bearer <token>` header.

## What you can do

- List workspaces, projects, and deployments
- Read feedback threads and replies
- Post comments and reactions
- Resolve threads

## Links

- [Bim](https://usebim.app)
- [Connect guide](https://usebim.app/connect/)
- [MCP Registry listing](https://registry.modelcontextprotocol.io)
