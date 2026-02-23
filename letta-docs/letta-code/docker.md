# Docker | Letta Docs

## Use Letta Code with a Letta server running in Docker

## Key Recommendations

Letta Code is a demanding agent harness. The docs warn that most open weights models won't perform well. They recommend starting with "frontier models (e.g. Claude Opus 4.5 or GPT-5.2)" before experimenting with open weights options like "GLM-4.7, MiniMax M2.1."

## Prerequisites

Users need a Letta server running in Docker. See the Docker setup guide for detailed instructions.

## Docker Command Example

```
docker run \
  -v ~/.letta/.persist/pgdata:/var/lib/postgresql/data \
  -p 8283:8283 \
  -e OPENAI_API_KEY="your_openai_api_key" \
  -e ANTHROPIC_API_KEY="your_anthropic_api_key" \
  -e OLLAMA_BASE_URL="http://host.docker.internal:11434/v1" \
  letta/letta:latest
```

This configures the server with OpenAI and Anthropic API keys, plus an Ollama URL pointing to the host machine's port 11434.

## Connecting Letta Code

Set the environment variable to point to your server:

```
export LETTA_BASE_URL="http://localhost:8283"
```

Then run Letta Code normally with `letta`, or inline with `LETTA_BASE_URL="http://localhost:8283" letta`.

Available models will appear in the `/model` menu.
