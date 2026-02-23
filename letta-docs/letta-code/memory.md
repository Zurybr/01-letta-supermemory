# Letta Code Memory System Documentation

## Overview

Letta Code provides a self-improving memory system where agents retain information across sessions. Users can customize agent personalities, and agents learn from past interactions to improve over time.

## Core Concepts

### Agents and Conversations

- **Agent**: An entity with a name, memories, model configuration, messages, and state
- **Conversation**: A message thread with an agent; multiple parallel conversations supported

The CLI resumes the default conversation with the last used agent using `letta`. Use `letta --new` for parallel sessions.

## Memory Commands

### `/init`

Initializes the agent's memory system by asking questions about your project and prior coding sessions. The agent reads from prior Claude Code and OpenAI Codex sessions to learn your working style.

### `/remember`

Directs the agent to store specific information. Can be used with explicit guidance or let the agent infer intent from context.

### `/sleeptime`

Configures periodic reflection subagents that run in the background to consolidate memories. Settings include:

- **Trigger**: Off, Step count, or Compaction event
- **Forced**: No (reminder only) or Yes (auto-launch)

### Defragmentation

Trigger via request to launch a defrag subagent that cleans stale information and consolidates memories.

## How MemFS Works

MemFS (Memory Filesystem) organizes memory into git-backed context repositories containing markdown files with frontmatter.

### File Structure Example

```
---
description: '"Who I am, what I value..."'
limit: 50000
---
Content here...
```

### Memory Hierarchy

- **system/ folder**: Pinned to context window; contains critical info (personality, working style)
- **Other folders**: Visible but contents omitted from context unless referenced

### Git Synchronization

Memory is stored in git at `~/.letta/agents/<agent-id>/memory`. Agents must commit and push changes to save memory edits. Subagents use git worktrees for parallel memory modifications.

## Legacy Memory Blocks

Memory blocks is the older system using server-side tools like `memory` and `memory_apply_patch`. MemFS is recommended for Letta Code users with the Letta API (not supported with Docker servers).
