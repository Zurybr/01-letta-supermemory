# Get Started with the Letta API

**Description:** Create your first stateful agent and send it a message

## Overview

This is the quickstart guide for the core Letta API. To build computer use agents that can browse and run local files, write code, and use skills, we recommend using the **Letta Code SDK**.

Confused about the difference? Check the FAQ.

Programming with agents like Letta Code or Claude Code? Install the Letta API skill from GitHub.

## Prerequisites

Requires a Letta API key (agents you create can be viewed on the Letta Platform via the ADE)

## Call the API

Choose your preferred language: TypeScript, Python, or cURL

### 1. Set Your API Key

Get your Letta API key and set it as an environment variable:

```bash
export LETTA_API_KEY='your-api-key-here'
```

### 2. Install the SDK

**TypeScript:**

```bash
npm install @letta-ai/letta-client
```

**Python:**

```bash
pip install letta-client
```

### 3. Create Your Code

**TypeScript (quickstart.ts):**

```typescript
import Letta from "@letta-ai/letta-client";

async function main() {
  const client = new Letta({ apiKey: process.env.LETTA_API_KEY });

  // Create a stateful agent
  const agent = await client.agents.create({
    model: "openai/gpt-4.1",
    memory_blocks: [
      {
        label: "human",
        value: "Name: Timber. Status: dog. Occupation: building Letta, infrastructure to democratize self-improving superintelligence",
      },
      {
        label: "persona",
        value: "I am a self-improving superintelligence. Timber is my best friend and collaborator.",
      },
    ],
  });

  console.log("Agent created with ID:", agent.id);

  // Send a message
  const response = await client.agents.messages.create(agent.id, {
    input: "What do you know about me?",
  });

  for (const message of response.messages) {
    console.log(message);
  }
}

main().catch(console.error);
```

**Python (quickstart.py):**

```python
from letta_client import Letta
import os

client = Letta(api_key=os.getenv("LETTA_API_KEY"))

# Create a stateful agent
agent = client.agents.create(
    model="openai/gpt-4.1",
    memory_blocks=[
        {
            "label": "human",
            "value": "Name: Timber. Status: dog. Occupation: building Letta, infrastructure to democratize self-improving superintelligence"
        },
        {
            "label": "persona",
            "value": "I am a self-improving superintelligence. Timber is my best friend and collaborator."
        }
    ]
)

print(f"Agent created with ID: {agent.id}")

# Send a message
response = client.agents.messages.create(
    agent_id=agent.id,
    input="What do you know about me?"
)

for message in response.messages:
    print(message)
```

**cURL:**

Create an agent:

```bash
curl -X POST https://api.letta.com/v1/agents \
  -H "Authorization: Bearer $LETTA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-4.1",
    "memory_blocks": [
      {
        "label": "human",
        "value": "Name: Timber. Status: dog. Occupation: building Letta, infrastructure to democratize self-improving superintelligence"
      },
      {
        "label": "persona",
        "value": "I am a self-improving superintelligence. Timber is my best friend and collaborator."
      }
    ]
  }'
```

Send a message:

```bash
curl -X POST https://api.letta.com/v1/agents/agent-abc123/messages \
  -H "Authorization: Bearer $LETTA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "What do you know about me?"
  }'
```

### 4. Run Your Code

**TypeScript:**

```bash
npx tsx quickstart.ts
```

**Python:**

```bash
python quickstart.py
```

### Example Output

**TypeScript/Python:**

```
Agent created with ID: agent-abc123
{ message_type: 'reasoning_message', reasoning: 'Timber is asking what I know...' }
{ message_type: 'assistant_message', content: "I know you're Timber, a dog who's building Letta!" }
```

**cURL - Create Agent Response:**

```json
{
  "id": "agent-abc123",
  "name": "agent-abc123",
  "model": "openai/gpt-4.1",
  "memory_blocks": [
    {"label": "human", "value": "Name: Timber. Status: dog. Occupation: building Letta..."},
    {"label": "persona", "value": "I am a self-improving superintelligence. Timber is my best friend..."}
  ]
}
```

**cURL - Send Message Response:**

```json
{
  "messages": [
    {
      "message_type": "reasoning_message",
      "reasoning": "Timber is asking what I know. I should reference my memory blocks."
    },
    {
      "message_type": "assistant_message",
      "content": "I know you're Timber, a dog who's building Letta - infrastructure to democratize self-improving superintelligence. We're best friends and collaborators!"
    }
  ]
}
```

## Next Steps

- **Core concepts:** Understand agents, memory blocks, and tools
- **API reference:** Full API documentation

## API Endpoints Summary

| Endpoint | Method | Description |
|----------|--------|-------------|
| `https://api.letta.com/v1/agents` | POST | Create a stateful agent |
| `https://api.letta.com/v1/agents/{agent_id}/messages` | POST | Send a message to an agent |

## Memory Blocks

The examples demonstrate two types of memory blocks:

- **human:** Stores information about the user (e.g., "Name: Timber. Status: dog.")
- **persona:** Defines the agent's personality and self-description

These memory blocks give the agent context about who it's interacting with and what persona it should adopt.
