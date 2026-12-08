# Claude Code, Cursor and VS Code

> ⚠️ TODO before publishing: test each client end to end (OAuth sign-in works) and remove any that fail.

All use the same server: `https://mcp.cvset.io/mcp`. Your browser opens to sign in the first time.

## Claude Code
```bash
claude mcp add --transport http cvset https://mcp.cvset.io/mcp
```
Then run `/mcp` in Claude Code and sign in.

## Cursor
Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):
```json
{
  "mcpServers": {
    "cvset": { "url": "https://mcp.cvset.io/mcp" }
  }
}
```

## VS Code (GitHub Copilot agent mode)
Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "cvset": { "type": "http", "url": "https://mcp.cvset.io/mcp" }
  }
}
```
