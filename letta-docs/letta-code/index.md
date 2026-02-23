# Letta Code Overview

Letta Code is a **memory-first coding agent** that lives in your terminal. It's an open-source, model-agnostic tool that persists across sessions and learns from experience.

## Key Features

- **Stateful**: Unlike session-based tools, Letta Code maintains the same agent across sessions
- **Persistent memory**: Remembers your codebase, preferences, and past interactions
- **Self-improving**: Can modify its own personality and memory system

## Quick Installation

```
npm install -g @letta-ai/letta-code
```

Requires Node.js version 18 or higher.

## Basic Usage

```
cd your-project
letta
```

On first use, you'll be prompted to log in and authenticate with your Letta account.

## Philosophy: Stateful vs Session-Based

**Session-based agents** (Claude Code, Gemini CLI):
> "Sessions are independent / No learning between sessions"

**Letta Code (Agent-Based)**:
> "Same agent across sessions / Persistent memory and learning over time"

The key difference: session-based tools feel like "meeting a new contractor" each time, while Letta Code feels "like having a coworker or mentee that learns and remembers."

## Core Capabilities

1. **Work locally**: Can write code, edit files, run programs—anything you can do on your computer
2. **Remember interactions**: Memories persist and are searchable via tools, skills, and subagents
3. **Self-improve**: Use `/init` to bootstrap project knowledge and `/remember` to save important context

## Documentation Links

- Quickstart guide
- Memory system
- Models configuration
- Skills creation
- Subagents
- CLI reference
- Headless mode

## Additional Resources

- Docker setup for connecting to a Letta server
- GitHub repository
- Discord community
