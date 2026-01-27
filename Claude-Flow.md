# [Claude Flow](https://github.com/ruvnet/claude-flow)
* Multi-agent AI orchestration for Claude Code


## 1. Install
```
$curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/claude-flow@main/scripts/install.sh | bash

# Run system diagnostics
$npx claude-flow@alpha doctor

# Initialize project
$npx claude-flow@alpha init --wizard
```

or 
```
# Install Claude Flow (using the official package)
npm install -g claude-flow@alpha

# Verify installation
claude-flow --version
```

## 2. Initialize
* Run `claude-flow daemon start` to start background workers
* Run `claude-flow memory init` to initialize memory database
* Run `claude-flow swarm init` to initialize a swarm
* Or use `claude-flow init --start-all` to do all of the above
* Review `.claude/settings.json` for hook configurations



```
$bunx claude-flow@alpha init

$bunx claude-flow@alpha start

Starting Claude Flow V3

Swarm initialized (hierarchical-mesh)
Health checks passed              

[OK] Claude Flow V3 is running!

+-------- System Status ---------+
| Swarm ID:  swarm-1769523243991 |
| Topology:  hierarchical-mesh   |
| Max Agents: 15                 |
| MCP Server: disabled           |
| Mode:      Foreground          |
| Health:    healthy             |
+--------------------------------+

Quick Commands:
  - claude-flow status - View system status
  - claude-flow agent spawn -t coder - Spawn an agent
  - claude-flow swarm status - View swarm details
  - claude-flow stop - Stop the system
```