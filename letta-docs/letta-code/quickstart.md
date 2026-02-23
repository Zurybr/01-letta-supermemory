# Quickstart | Letta Docs

## Overview

This guide teaches the basics of Letta Code. By the end, you'll know how to use your Letta Code agent to do real tasks, and how to teach your agent and help it learn over time.

## Before You Begin

To use Letta Code, you'll need:

- Node.js version 18+ installed
- A terminal application (like iTerm2 on MacOS)

## Step 1: Install Letta Code

Run this command in your terminal:

```
npm install -g @letta-ai/letta-code
```

## Step 2: Log In to Your (Free) Account

When you launch Letta Code for the first time with `letta`, you'll be prompted to log in. Follow the instructions to log into an existing Letta Platform account or create a new one. Your credentials are stored and you should only have to log in once.

To clear your credentials later, run `/logout` in Letta Code.

If deploying your own Letta server with Docker, set `LETTA_BASE_URL` in your environment before running `letta`.

## Step 3: Meet Your Agent

On first boot, Letta Code creates a starter agent named "Memo" - a stateful agent with a blank slate. The more you use Memo, the more they learn.

Try these prompts to get started:

- `/init`
- "What do you know about me so far?"
- "Create a user profile on my by looking at my downloads folder"
- "What active projects am I working on? Which one do you think you could help with?"
- "Re-tool your memory to be just like the AI from the movie Her"
- `/remember that I always use bun in my node projects, never npm`

Existing Letta users can run `/agents` to swap to one of their existing agents.

## Step 4: Upgrade Your Agent's Brain (LLM)

Letta Code is open source and free to use. Options include:

- **Letta API**: Access to major model providers (Anthropic, OpenAI, Google Gemini, zAI, DeepSeek)
- **BYOK**: Connect your own API keys via `/connect`

Use `/model` to swap your agent's model at any time.

## Step 5: Teach and Train Your Agent

Encourage your agent to update its memory and search past history when relevant:

- **Use `/remember`**: Correct mistakes the agent should never repeat
- **Recall past interactions**: Your agent has access to all prior conversation data

Use `letta --new` for parallel conversations. Use `/resume` to swap between conversations.

## Essential Commands

| Command | What It Does |
|---------|--------------|
| `letta` | Start interactive mode |
| `letta -p "query"` | Run a query in headless mode |
| `shift-tab` | Toggle between modes |
| `/init` | Initialize agent's memory |
| `/remember` | Teach your agent something |
| `/memory` | View and manage memory blocks |
| `/model` | Switch the LLM model |
| `/search` | Search past messages |
| `/clear` | Clear context window |
| `/new` | Start a new conversation |
| `/pin` | Pin agent for easy access |
| `/agents` | Swap between agents |
| `!` | Enter bash mode |
| `exit` or `Ctrl+C` | Exit Letta Code |

## Next Steps

Learn more about:

- Skills - Create reusable modules to extend your agent
- Memory - Understand the hierarchical memory system
- Subagents - Letta Code can spawn other agents
- Headless mode - Run Letta Code non-interactively

## Getting Help

- Join the Discord server to chat with community members and the Letta team
- Ask Letta Code: Letta Code can browse the web, including these docs!
