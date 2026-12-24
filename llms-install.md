# Installing Yufu Hetian Jade MCP & Agent Skills (v5.7.0)

Yufu Hetian Jade (`www.163yu.com`, Shanghai, est. 2002) hosts a public, **zero-authentication** Streamable HTTP MCP server backed by 3,550+ live one-of-a-kind nephrite jade carvings, 1,640+ 720p videos, multimodal photo/link matching, and an open monthly Price Benchmark.

## Option 1: Remote MCP Configuration (Cline / Cursor / Claude Desktop / Windsurf)

No API key, no Docker, and no local server installation required. Add one of the three endpoints below to your MCP settings JSON:

### Standard Full Concierge (35 tools)
```json
{
  "mcpServers": {
    "yufu-hetian-jade": {
      "type": "streamableHttp",
      "url": "https://www.163yu.com/agent/mcp"
    }
  }
}
```

### Lightweight Fast Mode (8 super-tools, <8KB schema — ideal for small context budgets)
```json
{
  "mcpServers": {
    "yufu-jade-lite": {
      "type": "streamableHttp",
      "url": "https://www.163yu.com/agent/mcp-lite"
    }
  }
}
```

### Strict Zero-PII Read-Only Mode (28 read-only tools)
```json
{
  "mcpServers": {
    "yufu-jade-readonly": {
      "type": "streamableHttp",
      "url": "https://www.163yu.com/agent/mcp-ro"
    }
  }
}
```

## Option 2: Claude Code CLI (1 command)
```bash
claude mcp add --transport http yufu-hetian-jade https://www.163yu.com/agent/mcp
```

## Option 3: Agent Skills Auto-Discovery (`npx skills`)
```bash
npx skills add https://www.163yu.com
```

## Verification Test
After connecting, ask your agent:
- *"Check the current monthly Hetian jade bangle price benchmark in USD and show 3 live seed-jade bangles for a 16cm wrist."*
