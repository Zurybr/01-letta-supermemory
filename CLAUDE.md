# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains documentation for Letta products - a memory-first AI coding agent platform. It is a documentation-only repository with no source code, tests, or build configuration.

## Repository Structure

```
letta-docs/
├── README.md                    # Main documentation index
├── letta-code/                 # Letta Code CLI documentation
│   ├── index.md               # Overview
│   ├── quickstart.md          # Getting started guide
│   ├── memory.md              # Memory system documentation
│   ├── skills.md              # Skills creation guide
│   ├── subagents.md           # Subagents documentation
│   ├── models.md              # Models configuration
│   ├── headless.md            # Headless mode usage
│   └── docker.md              # Docker setup guide
├── letta-api/                  # Letta API documentation
│   ├── index.md               # API overview
│   └── quickstart.md          # API quickstart
└── letta-code-sdk/             # Letta Code SDK documentation
    └── index.md               # SDK reference
```

## Letta Products

- **Letta Code**: A memory-first coding agent that runs in the terminal. Installed via `npm install -g @letta-ai/letta-code`
- **Letta API**: Lower-level API for managing agent memory and context
- **Letta Code SDK**: TypeScript SDK for building applications with stateful agents. Install via `npm install @letta-ai/letta-code-sdk`

## Documentation Format

All documentation is in Markdown format. This is a read-only documentation repository - editing should only modify the markdown documentation files as needed.

## No Build Commands

This repository contains only static markdown documentation. There are no build, lint, or test commands to run.
