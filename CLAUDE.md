# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains documentation for Letta products - a memory-first AI coding agent platform. It is a documentation-only repository with no source code, tests, or build configuration.

## Products Documented

- **Letta Code**: Terminal-based AI coding agent with persistent memory (`npm install -g @letta-ai/letta-code`)
- **Letta API**: REST API for managing agents (`pip install letta-client`)
- **Letta Code SDK**: TypeScript SDK for building apps with stateful agents (`npm install @letta-ai/letta-code-sdk`)

## Key Concepts

- **Stateful Agents**: Unlike session-based agents, Letta maintains the same agent between sessions
- **Memory Blocks**: `human` (user info), `persona` (agent personality), `custom` (user-defined)
- **Skills**: Reusable modules agents can load dynamically
- **Subagents**: Specialized agents the main agent can invoke
- **MemFS**: Git-backed filesystem for persistent memory
- **Agent File (.af)**: Standard format for exporting/sharing agents

## Repository Structure

```
letta-docs/
├── README.md                    # Documentation index
├── CONCEPTOS-CLAVE.md          # Key concepts (Spanish)
├── letta-code/                 # CLI documentation
├── letta-api/                  # API documentation
└── letta-code-sdk/             # SDK documentation
```

## Documentation Format

All documentation is in Markdown format. Editing should only modify the markdown documentation files. There are no build, lint, or test commands to run.
