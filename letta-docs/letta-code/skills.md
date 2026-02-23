# Letta Code Skills Documentation

## Overview

Skills are directories containing instructions and resources that agents can load when relevant. They act as reference guides for specialized tasks like API patterns, testing workflows, and deployment procedures. Unlike memory which persists in context, skills load on-demand through tool calls. Letta Code implements the open Agent Skills standard, making skills portable across Cursor, Claude Code, VS Code, and other compatible agents.

## Installing Skills

The easiest method is to "ask your agent to install it" directly. For example, users can request installation from Anthropic's example skills repo. Manual installation involves copying skill folders to supported locations. Skills should only be downloaded from trusted sources due to potential security risks.

## Finding New Skills

Recommended skills include the Letta API client for building apps on Letta's API, frontend design for building consistent websites, Slack GIF creator, PDF parsing tools, Powerpoint editing, Excel editing, and Remotion for product videos. Users can browse the Letta and Anthropic skills repositories or ask their agent to browse them.

## Creating New Skills

Letta Code includes a built-in "skill creator" skill, allowing users to prompt their agent to create new skills from recent work. The official Agent Skills documentation covers manual creation methods.

## Skill Scopes and Discovery

| Location | Scope |
|----------|-------|
| `.skills/` | Project-scoped |
| `~/.letta/agents/{id}/skills/` | Agent-scoped |
| `~/.letta/skills/` | Global |
| (bundled) | Built-in |

Skills are discovered at startup through directory scanning, with conflicting names resolved by priority: project skills override agent skills, which override global and bundled skills.
