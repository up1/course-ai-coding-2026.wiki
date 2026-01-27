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
$claude-flow init
$claude-flow start
$claude-flow status
```

Create Agent
```
$claude-flow agent spawn --name "Senior Researcher" --type "researcher"
$claude-flow agent spawn --name "Analyzer" --type "analyst"
$claude-flow agent spawn --name "Coder" --type "coder"
```