# Letta Subagents Documentation

## Overview

Subagents are specialized agents that main agents can spawn to handle complex tasks autonomously. They help keep the main agent's context window clean and enable parallel task execution.

## How Subagents Work

The main agent launches subagents using a specialized "Task" tool. Each subagent runs with its own system prompt, tools, and model. Only the final message returns to the main agent, preventing context pollution from tool calls and intermediate results.

### Background Subagents

Subagents can run in the foreground (default) or background. Background subagents return immediately while the main agent gets notified upon completion.

### Stateful Subagents

Existing Letta agents can be deployed as subagents by specifying their `agent_id`, allowing the main agent to use agents with their own memories and personalities.

## Built-in Subagents

| Subagent | Purpose | Default Model |
|----------|---------|---------------|
| explore | Fast codebase search | Haiku |
| general-purpose | Full implementation | Sonnet |
| history-analyzer | Migrate conversation history | Sonnet |
| memory | Clean up memory blocks | Opus |
| plan | Break down complex tasks | Opus |
| recall | Search conversation history | Opus |
| reflection | Memory consolidation | Sonnet 4.5 |

## Creating Custom Subagents

Add Markdown files with YAML frontmatter to `.letta/agents/` (project-level) or `~/.letta/agents/` (global).

### Required Frontmatter Fields

- **name**: Unique identifier (lowercase, hyphens allowed)
- **description**: When to use this subagent

### Optional Frontmatter Fields

- **tools**: Comma-separated list of allowed tools (default: all)
- **model**: Model to use (e.g., haiku, sonnet-4.5, opus)
- **memoryBlocks**: Which memory blocks to access (default: all)
- **skills**: Skills to auto-load

### Access Levels

- **explore**: Read-only tools (Glob, Grep, Read) for safer exploration
- **general-purpose**: Full read/write access (Bash, Edit, Write, Read, etc.)

Custom subagents override built-ins with the same name. Project-level subagents override global ones.
