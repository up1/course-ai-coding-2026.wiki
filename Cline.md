# Working with Cline
* [Demo project](https://github.com/up1/demo-ai-coding-cline)
* [VS Code extension](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)
* [Cline CLI](https://docs.cline.bot/cline-cli/overview)

## 1. Install Cline CLI
* Support subagent
* Required NodeJS 20+
```
$npm install -g cline
$cline --version
```

Config Model provider
```
$cline auth
```
## 2. Configuration Cline in VS Code
* Model provider
* Auto-approve
* Execute safe command
* Read-write files
* Use MCPs
* Checkpoint management

## 3. Manage Rules, Workflow, Commands and Hooks
* [Rules](https://docs.cline.bot/features/cline-rules)
* [Workflows](https://docs.cline.bot/features/slash-commands/workflows/index)
* [Commands](https://docs.cline.bot/features/slash-commands)
* [Hooks](https://docs.cline.bot/features/hooks/index)

## Create rules for project
* Project structure, Technology, Best practices
* create `*.md` files in folder `.clinerules/`

Plan mode
```
/newrule Developer REST API with .NET 8 and C# and use postgresql database
```

Act mode
```
Create rest api rules file to use in workspace with cline
```

## 4. Create workflow for project
* Create folder `.clinerules/workflows`


**Create file `init-dotnet-api-project.md`**

Use workflow command in Act mode
```
/init-dotnet-api-project.md create Demo project
```

**Create file `git-add-commit.md`**

Use workflow command in Act mode
```
/git-add-commit
```

## 5. Design spec of REST API
* API specification
* Validation rules
* Business flow/logics
  * Sequence diagram
* Database structure
  * ER diagram

Act mode
```
@/features/create-order.md Generate rest api of create a new order
```

## 6. Use [memory bank](https://docs.cline.bot/prompting/cline-memory-bank)
* Local file system
* Create rules file `.clinerules/memory-bank.md`
* Create folder `memory-bank`

Act mode
```
initialize memory bank
```

Act mode
```
update memory bank
```

## 7. Working with MCP (Model Context Protocol)
* [Awesome MCP Servers](https://mcp.so/)
* [Glama MCP](https://glama.ai/mcp/servers)
* [Context7](https://context7.com/)
* [MCP Toolbox for Databases](https://github.com/googleapis/genai-toolbox)
* [Graphiti MCP Server](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md)
* [Knowledge Graph Memory Server](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md)
* [Sequential Thinking MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)

Config MCP in project
* Create file `cline_mcp_settings.json`

```
{
    "mcpServers": {
        "memory": {
            "command": "npx",
            "args": [
                "-y",
                "@modelcontextprotocol/server-memory"
            ],
            "description": "Persistent memory across sessions"
        }
    }
}
```

## 8. [Hooks](https://docs.cline.bot/features/hooks)
* create hooks in `.clinerules/hooks`



## Reference websites
* https://github.com/cline/prompts
* [Memory Bank: How to Make Cline an AI Agent That Never Forgets](https://cline.bot/blog/memory-bank-how-to-make-cline-an-ai-agent-that-never-forgets)