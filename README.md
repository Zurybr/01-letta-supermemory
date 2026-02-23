# Letta Documentation

This repository contains documentation for Letta products - a memory-first AI coding agent platform. It is a documentation-only repository with no source code, tests, or build configuration.

## What is Letta?

Letta is an open-source platform for building **stateful AI agents** with persistent memory that can learn and self-improve over time.

- **21.2K+ stars** on GitHub
- Previously known as **MemGPT**
- License: Apache-2.0

## Repository Structure

```
letta-docs/
├── README.md                    # Main documentation index
├── CONCEPTOS-CLAVE.md          # Key concepts guide (Spanish)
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

| Product | Description | Installation |
|---------|-------------|--------------|
| **Letta Code** | Terminal coding agent with memory | `npm install -g @letta-ai/letta-code` |
| **Letta API** | REST API for agent management | `pip install letta-client` |
| **Letta Code SDK** | SDK for integrating Letta Code in apps | `npm install @letta-ai/letta-code-sdk` |
| **LettaBot** | Multi-channel bot (Telegram, Slack, WhatsApp) | GitHub |
| **Letta Cowork** | Desktop GUI | GitHub |

## Key Concepts

- **Stateful Agents**: Unlike Claude Code or Gemini CLI (session-based), Letta maintains the same agent between sessions.
- **Memory Blocks**: `human` (user info), `persona` (agent personality), `custom` (user-defined)
- **Skills**: Reusable modules agents can load dynamically
- **Subagents**: Specialized agents the main agent can invoke
- **MemFS**: Git-backed filesystem for persistent memory
- **Agent File (.af)**: Standard format for exporting/sharing agents

## Official Repositories

| Repository | Description |
|------------|-------------|
| [letta](https://github.com/letta-ai/letta) | Main platform + server |
| [letta-code](https://github.com/letta-ai/letta-code) | Terminal CLI |
| [letta-code-sdk](https://github.com/letta-ai/letta-code-sdk) | SDK for apps |
| [letta-node](https://github.com/letta-ai/letta-node) | TypeScript SDK |
| [letta-python](https://github.com/letta-ai/letta-python) | Python SDK |
| [lettabot](https://github.com/letta-ai/lettabot) | Multi-channel bot |
| [letta-cowork](https://github.com/letta-ai/letta-cowork) | Desktop GUI |
| [agent-file](https://github.com/letta-ai/agent-file) | .af format |
| [skills](https://github.com/letta-ai/skills) | Reusable modules |

## Quick Start

### Install Letta Code

```bash
npm install -g @letta-ai/letta-code
letta
```

### Use the API

```python
pip install letta-client

from letta_client import Letta

client = Letta(api_key="YOUR_API_KEY")

agent = client.agents.create(
    model="openai/gpt-4o",
    memory_blocks=[
        {"label": "human", "value": "User: Juan"},
        {"label": "persona", "value": "Helpful assistant"}
    ]
)

response = client.agents.messages.create(
    agent_id=agent.id,
    messages=[{"role": "user", "content": "Hello!"}]
)
```

## Pricing

| Plan | Cost | Limits |
|------|------|--------|
| Free | $0 | 3 agents, bring your own API keys |
| Pro | $20/month | Unlimited agents |
| Enterprise | Contact | RBAC, SSO |

You can run everything in Docker without paying Letta.

## Resources

- Official docs: [https://docs.letta.com](https://docs.letta.com)
- Discord: [https://discord.gg/letta](https://discord.gg/letta)
- GitHub: [https://github.com/letta-ai](https://github.com/letta-ai)
