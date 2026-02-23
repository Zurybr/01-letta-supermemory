# Letta Code Models Documentation

## Overview

Letta Docs describes Letta Code as a **model-agnostic** platform. "Agents can use Claude, GPT, Gemini, or other supported models." Users can change an agent's underlying model at any time, even mid-conversation.

## Recommended Models

First-time users should start with:

- **Opus 4.6** / **GPT-5.2-Codex** (excellent)
- **Sonnet 4.5** / **GPT-5.2** (very good)

## Switching Models

### Interactive Mode

```
> /model
```

This "opens a model selector with two categories: Supported - Pre-configured models with optimized settings, and All Available - All models available on your account."

### CLI

```
letta --model gpt-5-codex
letta -m haiku
```

## Toolsets

Toolsets are "optimized tool configurations for each model family." When switching models, Letta Code automatically switches to the optimal toolset.

| Toolset | Optimized for |
|---------|---------------|
| Default | Claude models (Anthropic) |
| Codex | GPT models (OpenAI) |
| Gemini | Google models |

### Default Toolset (Claude)

- File editing: `Edit`, `Write`
- File reading: `Read`, `Glob`
- Shell: `Bash`
- Search: `Grep`

### Codex Toolset (OpenAI)

- File editing: `ApplyPatch` (unified patch-based edit and write)
- File reading: `ReadFile`, `ListDir`, `view_image`
- Shell: `ShellCommand`, `Shell`
- Search: `GrepFiles`

### Gemini Toolset (Google)

- File editing: `Replace`, `WriteFileGemini`
- File reading: `ReadFileGemini`, `ReadManyFiles`, `ListDirectory`, `GlobGemini`
- Shell: `RunShellCommand`
- Search: `SearchFileContent`

## Memory Tools

Every Letta Code agent has a server-side memory tool. The memory tool is "automatically selected based on the model":

- Claude and Gemini: `memory` - omni-tool with subcommands
- OpenAI: `memory_apply_patch` - patch-based memory editing

## Manual Toolset Override

### CLI

```
letta --toolset codex
```

### Interactive

```
> /toolset
```
