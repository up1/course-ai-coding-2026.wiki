# VS Code with GitHub Copilot Chat

## Demo projects
* [Frontend with React](https://github.com/up1/demo-ai-coding-frontend)
* [Frontend with Web + NodeJS + Express](https://github.com/up1/demo-ai-invoice-web-20260219/)
  * PDF invoice
* [Backend with .NET C#](https://github.com/up1/demo-ai-coding-backend)
* [Reporting](https://github.com/up1/demo-report-fullstack-202603)
* [Full stack](https://github.com/up1/workshop-fullstack-react-nestjs-postgresql)

## Custom Agents
* [Custom agents in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
* https://github.com/github/awesome-copilot/tree/main/agents
* Create file in `.github/agents`
  * File `my-agent.agent.md`
```
---
name: cleanup-specialist
description: Improves maintainability and removes code duplication.
tools: ['read', 'search', 'edit']
---
You are a maintainability expert. Always prioritize DRY principles and
```

## Instruction files
* `.github/copilot-instructions.md`
  * Automatically applies to all chat requests in the workspace
  * Stored within the workspace
* [Custom instruction](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions)
* [Awesome GitHub Copilot Customizations](https://github.com/github/awesome-copilot/blob/main/README.md)


## Prompts 
* https://github.com/github/awesome-copilot/tree/main/prompts

### Generate commit message -> add files -> commit
* [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
* File `.github/prompts/git-add-commit.prompt.md`
```
---
agent: agent
description: This prompt is used to add changes and create git commit messages with conventional commits.
---

Steps to implement Git Flow:
1. Generate a concise and descriptive commit message following the Conventional Commits specification.
2. Stage all changes using `git add .`.
3. Create a commit with the generated message using `git commit -m "<commit-message>".
4. Ensure the commit message adheres to the Conventional Commits format, such as:
   - feat: for new features
   - fix: for bug fixes
   - docs: for documentation changes
   - style: for code style changes (formatting, missing semicolons, etc.)
   - refactor: for code refactoring without changing functionality
   - test: for adding or updating tests
   - chore: for maintenance tasks and other changes that don't modify src or test files

```

Run in agent mode
```
#file:git-add-commit.prompt.md
```

## Agent Skills
* https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
* Enable Skills in VS Code 
  * Chat: Use Agent Skills
* Demo skill with nodejs
  * https://github.com/up1/demo-agent-skill-nodejs-20260127


## Use MCP servers in VS Code
* https://code.visualstudio.com/docs/copilot/customization/mcp-servers


## Reference websites
* [Use custom instructions in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
* [Instructions of Copilot Chat](https://github.com/github/awesome-copilot/tree/main/instructions)
* [Different customization methods work best for different scenarios](https://code.visualstudio.com/docs/copilot/customization/overview#_usage-scenarios)