# Starbelo MCP Server & Agent Skill

Search real, sourced AI money cases, tools, guides, and prompts from [Starbelo](https://starbelo.com/). Free, read-only, no account or API key required.

## Remote MCP Server

- **Endpoint:** `https://mcp.starbelo.com/mcp` (Streamable HTTP, 60 req/min)
- **Docs:** https://starbelo.com/mcp/
- **Tools:** `search_cases`, `get_case`, `list_guides`, `get_tool`, `search_prompts`

### Claude Code
```sh
claude mcp add --transport http starbelo https://mcp.starbelo.com/mcp
```

### Cursor / MCP JSON
```json
{
  "mcpServers": {
    "starbelo": {
      "url": "https://mcp.starbelo.com/mcp"
    }
  }
}
```

## Agent Skill (`starbelo-discovery`)

Install the skill for AI assistants:

```sh
npx skills add StarbeloAI/starbelo-mcp --skill starbelo-discovery
```

Or directly from Starbelo:

```sh
npx skills add https://starbelo.com --skill starbelo-discovery
```
