# Letta Code SDK Documentation

## Overview

The Letta Code SDK provides a programmatic interface to Letta Code. It enables building applications with advanced coding agent capabilities, including persistent memory across sessions.

**Installation:**

```bash
npm install @letta-ai/letta-code-sdk
```

## Quick Start

### One-Shot Prompt

```typescript
import { prompt } from "@letta-ai/letta-code-sdk";

const result = await prompt("What is 2 + 2?");
console.log(result.result);
```

### Persistent Agent with Multi-Turn Conversations

```typescript
import { createAgent, resumeSession } from "@letta-ai/letta-code-sdk";

// Create agent with custom configuration
const agentId = await createAgent({
  persona: "You are a Python expert specialized in data science.",
});

console.log("Agent ID:", agentId);

// Resume session on agent's default conversation
await using session = resumeSession(agentId);

// Turn 1
await session.send("What's the best way to load a CSV?");
for await (const msg of session.stream()) {
  if (msg.type === "assistant") console.log(msg.content);
}

// Turn 2 - agent remembers previous context
await session.send("Show me an example with pandas");
for await (const msg of session.stream()) {
  if (msg.type === "assistant") console.log(msg.content);
}
```

### Managing Conversations

Start a new conversation:

```typescript
import { createSession } from "@letta-ai/letta-code-sdk";

await using session = createSession(agentId);
await session.send("Let's start a new topic");
```

Resume a specific conversation by ID:

```typescript
await using session = resumeSession("conv-abc123");
```

## Core Concepts

- **Agent** (`agentId`): A persistent entity with memory
- **Conversation** (`conversationId`): A message thread within an agent
- **Session**: A single execution/connection
- **Default conversation**: Always exists after `createAgent()`; use `resumeSession(agentId)`
- **Default agent**: Most recently used agent; use `createSession()` or `prompt(message)`

## Configuration

### Agent Creation Options

```typescript
const agentId = await createAgent({
  memory: [
    { label: "persona", value: "You are a Python expert specialized in data science." },
    { label: "rules", value: "Always include type hints and docstrings." },
  ],
  // Or use preset memory blocks
  memory: ["persona", "human"],
  // Convenience shortcuts
  persona: "You are a helpful coding assistant.",
  human: "User prefers TypeScript and functional programming.",
});
```

Valid memory presets: `persona`, `human`

### Runtime Session Options

```typescript
await using session = resumeSession(agentId, {
  model: "claude-sonnet-4-5",
  cwd: "/path/to/project",
  memfs: true,
  skillSources: ["project", "global"],
  systemInfoReminder: false,
  sleeptime: {
    trigger: "step-count",
    behavior: "reminder",
    stepCount: 8,
  },
  allowedTools: ["Read", "Grep", "Glob"],
  disallowedTools: ["AskUserQuestion", "EnterPlanMode", "ExitPlanMode"],
  permissionMode: "default",
  canUseTool: async (toolName, toolInput) => {
    if (toolName === "Bash" && typeof toolInput.command === "string" && toolInput.command.includes("rm")) {
      return { behavior: "deny", message: "Destructive commands not allowed" };
    }
    return { behavior: "allow" };
  },
});
```

### System Prompts

At agent creation:

```typescript
// Custom system prompt
const agentId = await createAgent({
  systemPrompt: "You are a Python expert. Always use type hints.",
});

// Preset with append
const agentId2 = await createAgent({
  systemPrompt: {
    type: "preset",
    preset: "letta-claude",
    append: "Always respond in Spanish.",
  },
});
```

Available presets: `letta-claude` / `default`, `letta-codex`, `letta-gemini`, `claude`, `codex`, `gemini`

### Cleanup

**Automatic (TypeScript 5.2+):**

```typescript
await using session = resumeSession(agentId);
// Session closes automatically
```

**Manual:**

```typescript
const session = resumeSession(agentId);
try {
  // ... use session
} finally {
  session.close();
}
```

## API Reference

### Core Functions

| Function | Description |
|----------|-------------|
| `createAgent(options?)` | Create a new persistent agent |
| `createSession(agentId?, options?)` | Start a new conversation |
| `resumeSession(id, options?)` | Resume session (agent-xxx for default, conv-xxx for specific) |
| `prompt(message, agentId?)` | One-shot query |

### Session Interface

```typescript
interface Session {
  send(message: string): Promise<void>;
  stream(): AsyncGenerator<SDKMessage>;
  close(): void;
  readonly agentId: string;
  readonly conversationId: string | null;
  readonly sessionId: string;
}
```

### CreateAgentOptions

```typescript
interface CreateAgentOptions {
  model?: string;
  embedding?: string;
  memory?: Array<string | { label: string; value: string }>;
  persona?: string;
  human?: string;
  systemPrompt?: string | SystemPromptPreset | { type: "preset"; preset: SystemPromptPreset; append?: string };
  memfs?: boolean;
  skillSources?: SkillSource[];
  systemInfoReminder?: boolean;
  sleeptime?: SleeptimeOptions;
}
```

### CreateSessionOptions

```typescript
interface CreateSessionOptions {
  model?: string;
  systemPrompt?: SystemPromptPreset;
  allowedTools?: string[];
  disallowedTools?: string[];
  permissionMode?: "default" | "acceptEdits" | "plan" | "bypassPermissions";
  canUseTool?: (toolName: string, toolInput: object) => Promise<CanUseToolResponse>;
  cwd?: string;
  memfs?: boolean;
  skillSources?: SkillSource[];
  systemInfoReminder?: boolean;
  sleeptime?: SleeptimeOptions;
}
```

Supporting types:

```typescript
type SkillSource = "bundled" | "global" | "agent" | "project";

interface SleeptimeOptions {
  trigger?: "off" | "step-count" | "compaction-event";
  behavior?: "reminder" | "auto-launch";
  stepCount?: number;
}
```

## Example Apps

- **LettaBot** - Interact via Telegram with a personalized, always-on assistant
- **Letta Cowork** - Open source alternative to Claude Cowork using stateful agents
