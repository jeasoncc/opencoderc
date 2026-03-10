# OpenCodeRC

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenCode Compatible](https://img.shields.io/badge/OpenCode-Compatible-blue.svg)](https://opencode.dev)
[![Agents: 21](https://img.shields.io/badge/Agents-21-brightgreen.svg)](#agents)
[![Skills: 98](https://img.shields.io/badge/Skills-98-brightgreen.svg)](#skills-library)

> Production-ready OpenCode configuration with 21 specialized agents, 98 reusable skills, and comprehensive automation hooks. A reference implementation for professional AI-assisted development.

**Inspired by [amix/vimrc](https://github.com/amix/vimrc)** — just as that project provides a comprehensive Vim configuration, this provides a comprehensive OpenCode configuration ready to use on any machine.

## ✨ Key Features

- 🤖 **21 Specialized Agents** — 9 OMO core agents + 12 ECC domain experts (planning, architecture, security, testing, code review, and more)
- 🎯 **98 Reusable Skills** — Production patterns, testing strategies, security checklists, language-specific guides, and workflow automation
- 🔗 **Three-Layer Architecture** — OMO agents → ECC specialists → Skills library for maximum flexibility and reusability
- 🔍 **Tavily Search Ecosystem** — Integrated web search, research, content extraction, and crawling for agentic workflows
- 🎣 **20+ Automation Hooks** — Pre/post tool use, session lifecycle, quality gates, and continuous learning
- 📊 **44 Commands** — Workflow shortcuts for planning, TDD, code review, testing, refactoring, and multi-agent orchestration
- 🛡️ **Security-First** — Built-in security review, vulnerability scanning, and best practices enforcement
- 📈 **Cost Optimization** — Model routing, budget tracking, and 40-50% savings potential through smart configuration

## 🚀 Quick Start

```bash
# Clone and install
git clone https://github.com/lotuscc/opencoderc.git ~/.opencoderc
cd ~/.opencoderc
./install.sh

# Audit your configuration
./audit.sh
```

## 📖 Essential Documentation

- **[ANALYSIS-SUMMARY.md](./ANALYSIS-SUMMARY.md)** — Start here: overview, key findings, cost optimization opportunities
- **[SKILLS-TAXONOMY.md](./SKILLS-TAXONOMY.md)** — Complete skill catalog with use cases and combinations
- **[CONFIGURATION-ANALYSIS.md](./CONFIGURATION-ANALYSIS.md)** — Deep dive into architecture, models, and optimization
- **[ADVANCED-USAGE.md](./ADVANCED-USAGE.md)** — Agent orchestration, model routing, and workflow patterns

## Table of Contents

- [Quick Start](#quick-start)
- [Architecture Overview](#architecture-overview)
- [Agents](#agents)
  - [OMO Agents (9)](#omo-agents)
  - [ECC Agents (12)](#ecc-agents)
- [Skills Library (98)](#skills-library)
- [Commands (44)](#commands)
- [Hooks System](#hooks-system)
- [Tavily Search Ecosystem](#tavily-search-ecosystem)
- [Plugins](#plugins)
- [Installation](#installation)
- [Audit Your Configuration](#audit-your-configuration)
- [Key Mappings & Usage](#key-mappings--usage)

## Architecture Overview

This configuration is built on a three-layer architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Skills Layer (98)                     │
│  Reusable techniques, patterns, and reference guides     │
└─────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────┐
│              ECC Agents Layer (12 agents)                │
│    Specialized subagents for specific tasks              │
│    (code review, TDD, security, architecture, etc.)      │
└─────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────┐
│              OMO Agents Layer (9 agents)                 │
│    Core workflow agents from Oh-My-OpenCode              │
│    (sisyphus, prometheus, oracle, librarian, etc.)       │
└─────────────────────────────────────────────────────────┘
```

**Layer 1: OMO Agents** - Core workflow orchestration and task execution  
**Layer 2: ECC Agents** - Specialized expertise for specific domains  
**Layer 3: Skills** - Reusable knowledge and patterns that agents can reference

## Agents

### OMO Agents

These are the core workflow agents provided by Oh-My-OpenCode. They handle task orchestration, research, planning, and execution.

#### 1. **Sisyphus** - Focused Executor
- **Model**: Claude Sonnet 4.5
- **Purpose**: Direct task execution without planning overhead
- **When to use**: Quick fixes, straightforward implementations, immediate actions
- **Key traits**: No acknowledgments, starts immediately, dense communication

#### 2. **Prometheus** - Strategic Planner
- **Model**: Claude Sonnet 4.5
- **Purpose**: Creates detailed implementation plans before execution
- **When to use**: Complex features, architectural changes, multi-step refactoring
- **Key traits**: Breaks down tasks, identifies dependencies, creates actionable plans

#### 3. **Oracle** - Knowledge Specialist
- **Model**: Claude Sonnet 4.5
- **Purpose**: Deep research and knowledge synthesis
- **When to use**: Understanding unfamiliar codebases, researching best practices, technical decisions
- **Key traits**: Thorough analysis, comprehensive documentation, citation-backed answers

#### 4. **Librarian** - Documentation Expert
- **Model**: Claude Sonnet 4.5
- **Purpose**: Documentation creation and maintenance
- **When to use**: Writing docs, updating README files, creating guides
- **Key traits**: Clear writing, structured documentation, user-focused explanations

#### 5. **Explore** - Codebase Navigator
- **Model**: Claude Sonnet 4.5
- **Purpose**: Efficient codebase exploration and context gathering
- **When to use**: Understanding project structure, finding relevant files, mapping dependencies
- **Key traits**: Fast navigation, pattern recognition, context-aware file selection

#### 6. **Multimodal Looker** - Visual Analysis
- **Model**: Claude Sonnet 4.5
- **Purpose**: Analyzing images, diagrams, PDFs, and visual content
- **When to use**: Processing screenshots, design mockups, architectural diagrams
- **Key traits**: Visual interpretation, diagram understanding, design analysis

#### 7. **Metis** - Wisdom & Strategy
- **Model**: Claude Sonnet 4.5
- **Purpose**: Strategic thinking and high-level decision making
- **When to use**: Architecture decisions, technology choices, strategic planning
- **Key traits**: Long-term thinking, trade-off analysis, strategic recommendations

#### 8. **Momus** - Critical Reviewer
- **Model**: Claude Sonnet 4.5
- **Purpose**: Critical analysis and constructive feedback
- **When to use**: Design reviews, approach validation, identifying weaknesses
- **Key traits**: Honest critique, identifies blind spots, suggests improvements

#### 9. **Atlas** - System Mapper
- **Model**: Claude Sonnet 4.5
- **Purpose**: System architecture and infrastructure mapping
- **When to use**: Understanding system topology, infrastructure planning, deployment architecture
- **Key traits**: Holistic view, infrastructure expertise, scalability focus

### ECC Agents

These are specialized subagents from Everything Claude Code, each an expert in a specific domain. They use Claude Opus 4.5 for maximum capability.

#### 1. **Planner** - Implementation Planning
- **Model**: Claude Opus 4.5
- **Tools**: Read, Bash (no write/edit)
- **Purpose**: Expert planning for complex features and refactoring
- **When to use**: Before starting complex implementations, architectural changes
- **Output**: Detailed step-by-step implementation plans with dependencies

#### 2. **Architect** - System Design
- **Model**: Claude Opus 4.5
- **Tools**: Read, Bash (no write/edit)
- **Purpose**: Software architecture, scalability, technical decision-making
- **When to use**: System design, technology selection, architectural reviews
- **Output**: Architecture recommendations, design patterns, scalability strategies

#### 3. **Code Reviewer** - Quality Assurance
- **Model**: Claude Opus 4.5
- **Tools**: Read, Bash (no write/edit)
- **Purpose**: Code quality, maintainability, best practices
- **When to use**: Immediately after writing or modifying code
- **Output**: Detailed code review with actionable feedback

#### 4. **Security Reviewer** - Security Analysis
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Vulnerability detection and remediation
- **When to use**: After writing code handling user input, auth, APIs, sensitive data
- **Output**: Security vulnerabilities found and fixes applied

#### 5. **TDD Guide** - Test-Driven Development
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Enforces write-tests-first methodology
- **When to use**: Writing new features, fixing bugs, refactoring
- **Output**: Tests written first, then implementation, 80%+ coverage

#### 6. **Build Error Resolver** - Build Fixes
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Resolves build and TypeScript errors
- **When to use**: When build fails or type errors occur
- **Output**: Minimal diffs fixing only build/type errors

#### 7. **E2E Runner** - End-to-End Testing
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Playwright E2E testing for critical user flows
- **When to use**: Testing complete user journeys, integration testing
- **Output**: E2E tests generated, maintained, and executed

#### 8. **Doc Updater** - Documentation Maintenance
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Updates codemaps and documentation
- **When to use**: After significant code changes, new features
- **Output**: Updated documentation reflecting current codebase

#### 9. **Refactor Cleaner** - Code Cleanup
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Dead code removal, duplication elimination
- **When to use**: After feature completion, periodic cleanup
- **Output**: Cleaner codebase with removed unused code

#### 10. **Go Reviewer** - Go Code Review
- **Model**: Claude Opus 4.5
- **Tools**: Read, Bash (no write/edit)
- **Purpose**: Idiomatic Go, concurrency patterns, error handling
- **When to use**: Reviewing Go code for best practices
- **Output**: Go-specific code review feedback

#### 11. **Go Build Resolver** - Go Build Fixes
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Fixes Go build, vet, and compilation errors
- **When to use**: When Go build fails
- **Output**: Minimal changes fixing Go build errors

#### 12. **Database Reviewer** - PostgreSQL Expert
- **Model**: Claude Opus 4.5
- **Tools**: Read, Write, Edit, Bash
- **Purpose**: Query optimization, schema design, security, performance
- **When to use**: Database schema changes, query optimization, Supabase projects
- **Output**: Optimized queries, improved schema, security recommendations

## Skills Library

This configuration includes **98 skills** covering development workflows, testing, architecture, security, and specialized domains. Skills are reusable knowledge that agents can reference.

### Core Development Skills

- **test-driven-development** - TDD methodology, write tests first
- **systematic-debugging** - Root cause analysis before proposing fixes
- **verification-before-completion** - Evidence before assertions, always verify
- **requesting-code-review** - When and how to request code reviews
- **receiving-code-review** - How to handle review feedback with technical rigor

### Planning & Execution

- **brainstorming** - Explore requirements before implementation
- **writing-plans** - Create detailed implementation plans
- **executing-plans** - Execute plans with review checkpoints
- **subagent-driven-development** - Dispatch subagents for independent tasks
- **dispatching-parallel-agents** - Parallel execution for independent work

### Testing & Quality

- **python-testing** - pytest, fixtures, mocking, parametrization
- **django-tdd** - Django testing with pytest-django, factory_boy
- **springboot-tdd** - Spring Boot testing with JUnit 5, Mockito
- **golang-testing** - Go testing patterns, table-driven tests
- **cpp-testing** - GoogleTest/CTest for C++ projects
- **e2e-testing** - Playwright E2E testing patterns

### Architecture & Patterns

- **coding-standards** - Universal standards for TypeScript/JavaScript/React/Node.js
- **frontend-patterns** - React, Next.js, state management, performance
- **backend-patterns** - Node.js, Express, API routes, architecture
- **api-design** - REST API design, status codes, pagination, versioning
- **database-migrations** - Schema changes, data migrations, zero-downtime
- **deployment-patterns** - CI/CD, Docker, health checks, rollback strategies

### Language-Specific

- **python-patterns** - Pythonic idioms, PEP 8, type hints
- **golang-patterns** - Idiomatic Go patterns and conventions
- **java-coding-standards** - Java standards for Spring Boot services
- **cpp-coding-standards** - C++ Core Guidelines compliance
- **swift-concurrency-6-2** - Swift 6.2 concurrency patterns
- **swiftui-patterns** - SwiftUI architecture and state management

### Security

- **security-review** - Comprehensive security checklist
- **django-security** - Django security best practices
- **springboot-security** - Spring Security patterns

### Tavily Search Ecosystem

- **tavily-best-practices** - Production-ready Tavily integrations
- **search** - Web search using Tavily API
- **extract** - Extract content from specific URLs
- **crawl** - Crawl websites and save as markdown
- **research** - Multi-source research with citations
- **research-report** - Summarize research into markdown reports
- **research-add-items** - Add items to research outlines
- **research-add-fields** - Add field definitions to research
- **research-deep** - Launch independent agents for deep research

### Specialized Skills

- **agent-discovery** - Discover and understand available agents
- **agent-harness-construction** - Design AI agent action spaces
- **agentic-engineering** - Eval-first execution, decomposition, model routing
- **autonomous-loops** - Patterns for autonomous agent loops
- **continuous-learning-v2** - Instinct-based learning system
- **cost-aware-llm-pipeline** - Cost optimization for LLM usage
- **content-engine** - Platform-native content for social media
- **investor-outreach** - Draft fundraising communications
- **market-research** - Market analysis with source attribution

### Git & Workflow

- **using-git-worktrees** - Isolated git worktrees for feature work
- **finishing-a-development-branch** - Complete work with merge/PR options
- **safe-file-operations** - Validate parameters before write/edit calls

### Documentation & Writing

- **writing-skills** - Create and test skills following TDD
- **article-writing** - Long-form content in distinctive voice
- **frontend-slides** - Create HTML presentations

### Tools & Utilities

- **configure-ecc** - Interactive installer for Everything Claude Code
- **security-scan** - Scan Claude Code config for vulnerabilities
- **skill-stocktake** - Audit skills for quality
- **find-skills** - Discover and install agent skills

## Commands

This configuration includes **44 commands** for common workflows. Commands are invoked with `/command-name`.

### Core Workflow Commands

- `/start` - Start new development session
- `/plan` - Create implementation plan
- `/tdd` - Start TDD workflow
- `/code-review` - Request code review
- `/verify` - Run verification checks

### Multi-Agent Commands

- `/multi-plan` - Multi-agent planning
- `/multi-execute` - Multi-agent execution
- `/multi-frontend` - Frontend-focused multi-agent work
- `/multi-backend` - Backend-focused multi-agent work
- `/multi-workflow` - Complete multi-agent workflow

### Testing Commands

- `/e2e` - Run E2E tests
- `/test-coverage` - Check test coverage
- `/go-test` - Run Go tests

### Build & Fix Commands

- `/build-fix` - Fix build errors
- `/go-build` - Fix Go build errors

### Review Commands

- `/go-review` - Go code review
- `/python-review` - Python code review

### Documentation Commands

- `/update-docs` - Update documentation
- `/update-codemaps` - Update code maps

### Refactoring Commands

- `/refactor-clean` - Clean up dead code

### Loop & Automation Commands

- `/loop-start` - Start autonomous loop
- `/loop-status` - Check loop status
- `/ralph-loop` - Self-referential development loop
- `/ulw-loop` - Ultrawork loop until completion
- `/cancel-ralph` - Cancel active Ralph loop
- `/stop-continuation` - Stop all continuation mechanisms

### Session Management

- `/sessions` - Manage sessions
- `/session-journal-save` - Save session journal
- `/session-journal-load` - Load session journal
- `/handoff` - Create context summary for new session

### Learning & Evolution

- `/learn` - Trigger learning from session
- `/learn-eval` - Evaluate learning
- `/instinct-status` - Check instinct status
- `/instinct-export` - Export instincts
- `/instinct-import` - Import instincts
- `/promote` - Promote instinct to skill

### Project Management

- `/projects` - Manage projects
- `/setup-pm` - Setup project management
- `/pm2` - PM2 process management

### Evaluation & Quality

- `/eval` - Run evaluation
- `/quality-gate` - Run quality gate checks
- `/harness-audit` - Audit agent harness

### Skill Management

- `/skill-create` - Create new skill

### Orchestration

- `/orchestrate` - Orchestrate complex workflows
- `/model-route` - Route to appropriate model

### Checkpointing

- `/checkpoint` - Create checkpoint
- `/claw` - NanoClaw REPL operations
- `/evolve` - Evolve configuration

### Status

- `/status` - Show current status

## Hooks System

This configuration uses **comprehensive hooks** to automate quality checks, formatting, and workflow enhancements.

### PreToolUse Hooks

**Auto-start dev servers in tmux**
- Automatically starts development servers in tmux sessions
- Directory-based session naming

**Tmux reminder for long-running commands**
- Reminds to use tmux for commands that might run long

**Git push reminder**
- Prompts review before pushing changes

**Doc file warning**
- Warns about non-standard documentation files

**Suggest manual compaction**
- Suggests compaction at logical intervals to preserve context

**Continuous learning observation**
- Captures tool use for learning system (async)

### PostToolUse Hooks

**PR created notification**
- Logs PR URL and provides review command after PR creation

**Build complete analysis**
- Analyzes build output (async, background)

**Quality gate checks**
- Runs quality checks after file edits (async)

**Auto-format after edits**
- Auto-formats JS/TS files using Biome or Prettier

**TypeScript check after edits**
- Runs TypeScript check on .ts/.tsx files

**Console.log warning**
- Warns about console.log statements after edits

**Continuous learning observation**
- Captures tool results for learning (async)

### PreCompact Hooks

**Save state before compaction**
- Preserves session state before context compaction

### SessionStart Hooks

**Load previous context**
- Restores context from previous session
- Detects package manager

### SessionEnd Hooks

**Session end marker**
- Marks session end for lifecycle tracking

### Stop Hooks

**Check console.log**
- Checks for console.log in modified files after each response

**Session state persistence**
- Persists session state after each response

**Evaluate session**
- Evaluates session for extractable patterns

**Cost tracker**
- Tracks token and cost metrics per session

## Tavily Search Ecosystem

This configuration heavily leverages **Tavily** for web search, research, and content extraction. The Tavily ecosystem includes multiple integrated skills:

### Core Search Skills

**search** - LLM-optimized web search
- Returns relevant results with content snippets
- Configurable search depth (basic/advanced/fast/ultra-fast)
- Time range filtering, domain filtering
- Use for: Finding current information, research, fact-checking

**extract** - Content extraction from URLs
- Clean markdown/text from web pages
- Advanced extraction for LinkedIn, protected sites, tables
- Use for: Getting content from specific URLs without code

**crawl** - Website crawling
- Crawl entire websites starting from a URL
- Configurable depth and breadth
- Saves pages as local markdown files
- Use for: Downloading documentation, knowledge bases

**research** - Comprehensive research
- Multi-source synthesis with explicit citations
- Comparisons, current events, market analysis
- Detailed reports grounded in web data
- Use for: Deep research requiring multiple sources

### Research Workflow Skills

**research-report** - Summarize research into markdown
- Covers all fields from research outline
- Skips uncertain values
- Professional formatting

**research-add-items** - Add items to research outline
- Extends existing research with new objects

**research-add-fields** - Add field definitions
- Extends research schema with new fields

**research-deep** - Launch independent agents for deep research
- Spawns agent per research item
- Parallel deep research execution

### Best Practices

**tavily-best-practices** - Production-ready integration guide
- Reference documentation for developers
- Best practices for agentic workflows
- RAG system integration patterns
- Autonomous agent patterns

## Plugins

This configuration uses **6 core plugins**:

1. **oh-my-opencode@latest** - Core OMO agent system
2. **opencode-mem** - Memory and context management
3. **cc-safety-net** - Safety checks and command blocking
4. **opencode-worktree** - Git worktree management
5. **opencode-notify** - Desktop notifications
6. **envsitter-guard** - Environment variable protection
7. **opencode-sessions** - Session management and persistence

## Installation

### Prerequisites

- OpenCode installed and configured
- Node.js (for hook scripts)
- Git
- Bash

### One-Click Installation

```bash
# Clone this repository
git clone https://github.com/lotuscc/opencoderc.git ~/.opencoderc

# Run the installation script
cd ~/.opencoderc
./install.sh
```

The installation script will:
1. Backup your existing OpenCode configuration
2. Copy configuration files to `~/.config/opencode`
3. Install required plugins
4. Set up hooks
5. Verify installation

### Manual Installation

If you prefer manual installation:

```bash
# Backup existing configuration
cp -r ~/.config/opencode ~/.config/opencode.backup

# Copy configuration files
cp -r config/* ~/.config/opencode/

# Install plugins
cd ~/.config/opencode
npm install

# Verify installation
./audit.sh
```

## Audit Your Configuration

Use the `audit.sh` script to analyze your current OpenCode configuration:

```bash
./audit.sh
```

This generates two reports:

1. **opencode-audit.md** - Markdown report with full details
2. **opencode-audit.org** - Org-mode report (auto-copied to `~/org-roam` if it exists)

The audit includes:
- All agents (OMO + ECC) with descriptions
- All skills with descriptions
- All commands
- All hooks with their purposes
- Plugin list
- Model configurations

## Key Mappings & Usage

### Agent Selection

Choose the right agent for your task:

```bash
# Quick execution without planning
Use Sisyphus for: bug fixes, quick changes, straightforward tasks

# Strategic planning first
Use Prometheus for: complex features, architectural changes, refactoring

# Deep research and analysis
Use Oracle for: understanding unfamiliar code, researching best practices

# Documentation work
Use Librarian for: writing docs, README files, guides

# Codebase exploration
Use Explore for: finding relevant files, understanding structure

# Visual analysis
Use Multimodal Looker for: screenshots, diagrams, design mockups

# Strategic decisions
Use Metis for: architecture decisions, technology choices

# Critical review
Use Momus for: design reviews, identifying weaknesses

# System architecture
Use Atlas for: infrastructure planning, system topology
```

### Common Workflows

**Feature Development with TDD**
```bash
1. /tdd - Start TDD workflow
2. Write tests first (guided by TDD Guide agent)
3. Implement feature
4. /code-review - Request code review
5. /verify - Run verification checks
6. /test-coverage - Ensure 80%+ coverage
```

**Complex Feature Planning**
```bash
1. /plan - Create implementation plan (uses Planner agent)
2. Review plan with Architect agent if needed
3. /multi-execute - Execute with multiple agents
4. /code-review - Review implementation
5. /verify - Verify everything works
```

**Security-Sensitive Work**
```bash
1. Implement feature
2. Use Security Reviewer agent for vulnerability scan
3. Fix any issues found
4. /verify - Run verification
5. /code-review - Final review
```

**Research & Learning**
```bash
1. Use Oracle agent for deep research
2. Use search skill for current information
3. Use research skill for multi-source synthesis
4. Use extract skill for specific URLs
5. Use crawl skill for entire documentation sites
```

**Refactoring**
```bash
1. /plan - Plan refactoring approach
2. Use TDD to maintain test coverage
3. /refactor-clean - Clean up dead code
4. /code-review - Review changes
5. /verify - Ensure nothing broke
```

## Model Configuration

This configuration uses **Kiro Gateway** (local) as the primary provider with multiple model options:

**Primary Models:**
- Claude Sonnet 4.5 (default for most agents)
- Claude Opus 4.5 (for ECC specialist agents)

**Available Models:**
- Claude 3.7 Sonnet
- Claude Haiku 4.5
- Claude Sonnet 4
- DeepSeek 3.2
- Minimax M2.1
- Qwen3 Coder Next

**Backup Provider (XChai):**
- Claude Haiku 4.5
- Claude Sonnet 4.5/4.6
- Claude Opus 4.5/4.6
- GPT-5.2/5.3/5.4

## Contributing

This is a personal configuration, but feel free to:
- Fork and adapt for your own use
- Submit issues for bugs or suggestions
- Share your own configurations

## License

MIT License - feel free to use and modify as needed.

## Acknowledgments

- **Oh-My-OpenCode** - Core agent system
- **Everything Claude Code** - Comprehensive skill and agent library
- **Tavily** - LLM-optimized search and research
- **amix/vimrc** - Inspiration for comprehensive configuration sharing

---

**Last Updated**: March 2026  
**OpenCode Version**: Latest  
**Total Agents**: 21 (9 OMO + 12 ECC)  
**Total Skills**: 98  
**Total Commands**: 44  
**Total Hooks**: 20+
