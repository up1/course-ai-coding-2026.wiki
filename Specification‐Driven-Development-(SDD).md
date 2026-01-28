# Specification-Driven Development (SDD)
* [GitHub Spec-Kit](https://github.com/github/spec-kit/blob/main/spec-driven.md)
* [OpenSpec](https://github.com/Fission-AI/OpenSpec)
* [Kiro](https://kiro.dev/)
* [ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)
* [Tessl](https://docs.tessl.io/introduction-to-tessl/concepts)


## 1. Working with OpenSpec
* [Getting start](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)
* [Intent-Driven with OpenSpec](https://intent-driven.dev/knowledge/openspec/)
* [Workflow](https://github.com/Fission-AI/OpenSpec/discussions/294)


```
proposal ──► specs ──► design ──► tasks ──► implement
   ▲           ▲          ▲                    │
   └───────────┴──────────┴────────────────────┘
            update as you learn
```

### 1.1 Install
```
$npm install -g @fission-ai/openspec@latest
$openspec update
```

### 1.2 Initial project
* Working with GitHub Copilot
```
$openspec init
```

Outputs
* Prompts and Skills in `.github/`
* Folder `openspec`

Getting started:
* `/opsx:new`       Start a new change
* `/opsx:continue`  Create the next artifact
* `/opsx:apply`     Implement tasks

### 1.3 Create a first proposal with requirement
```
$/opsx:explore

$/opsx:new

$/opsx:continue
```

Outputs
* `proposal.md`
* `design.md`
* `spec.md` by feature
* `task.md`

### 1.4 Start implementation
```
$/opsx:apply
```

### 1.5 Done and next
```
$/opsx:archive
```




## 2. Working with GitHub Spec-Kit
* Required [Python](https://www.python.org/)

### Steps
1. Constitution
2. Specify
3. Plan
4. Tasks
5. Implementation



## Reference websites
* [Spec Driven Development: When Architecture Becomes Executable](https://www.infoq.com/articles/spec-driven-development/)
* [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
* [Spec-driven development with AI: Get started with a new open source toolkit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)