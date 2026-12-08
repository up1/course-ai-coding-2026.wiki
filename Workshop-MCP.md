# MCP (Model Context Protocol)

## MCP Workshop
* [NodeJS](https://github.com/up1/demo-mcp-server-nodejs)
  * FastMCP

## Configurations in AI Agent

Tool | Config File Location | Root Key / Format | CLI Setup Command
-- | -- | -- | --
Antigravity (agy) | ~/.gemini/config/mcp_config.json (or .agents/mcp_config.json) | "mcpServers" (JSON) | agy mcp add <name> ...
Codex | ~/.codex/config.toml | [mcp_servers.<name>] (TOML) | codex mcp add <name> ...
Cursor | ~/.cursor/mcp.json (or .cursor/mcp.json) | "mcpServers" (JSON) | UI Settings / One-click
Copilot Chat | .vscode/mcp.json (or VS Code settings.json) | "servers" (JSON) | VS Code Command Palette
Claude Code | ~/.claude.json (or .mcp.json) | "mcpServers" (JSON) | claude mcp add <name> ...



## List of MCP servers
* Draw.io mcp
* Microsoft Playwright
* Figma MCP
* Sequential thinking


## Config in VS Code

File `.vscode/mcp.json`
```
{
  "servers": {
    "sequential-thinking": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sequential-thinking"
      ]
    },
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    },
    "com.figma.mcp/mcp": {
	"type": "http",
	"url": "https://mcp.figma.com/mcp"
    },
    "sqlite": {
            "command": "uvx",
            "args": [
                "mcp-sqlite",
                "/Users/somkiatpuisungnoen/data/slide/AI/demo-ai-project/my-quotation/quotations.db"
            ]
        }
  }
}
```

## Working with Figma MCP
* [Official Figma-MCP-server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
  * [Connect Figma to top MCP clients](https://www.figma.com/mcp-catalog/)
  * [Permission and limit](https://developers.figma.com/docs/figma-mcp-server/plans-access-and-permissions/)
* [Framelink MCP for Figma](https://github.com/GLips/Figma-Context-MCP)

```
{
	"servers": {
		
		"Framelink MCP for Figma": {
			"command": "npx",
			"args": [
				"-y",
				"figma-developer-mcp",
				"--figma-api-key=YOUR-KEY",
				"--stdio"
			]
		}
	},
	"inputs": []
}
```

### Reference websites
* https://dev.to/atforeveryoung/figma-context-mcp-in-practice-a-new-ai-powered-experience-from-design-to-code-5hj7
* https://uxplanet.org/figma-mcp-complete-guide-c45af0975ab8