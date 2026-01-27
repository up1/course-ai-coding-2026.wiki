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

## 2. Initialize
* Run `claude-flow daemon start` to start background workers
* Run `claude-flow memory init` to initialize memory database
* Run `claude-flow swarm init` to initialize a swarm
* Or use `claude-flow init --start-all` to do all of the above
* Review `.claude/settings.json` for hook configurations