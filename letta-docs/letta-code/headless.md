# Letta Code Headless Mode

Letta Code's headless mode enables non-interactive execution for scripting, CI/CD pipelines, and UNIX tool composition. The `-p` flag passes prompts directly, and input can also be piped.

## Output Formats

Three output formats are supported:

- **plain text** (default)
- **JSON** with metadata (including token usage)
- **stream-json** for line-delimited real-time events

## Bidirectional Mode

Bidirectional mode uses `--input-format stream-json` and `--output-format stream-json` for programmatic control, enabling external programs to send JSON messages via stdin and receive responses through stdout.

Interactive tools behave differently in headless versus bidirectional mode. One-shot mode denies `AskUserQuestion` and `ExitPlanMode` when they require runtime input, while bidirectional mode emits `control_request` messages for permission handling.

## Key Flags

| Flag | Description |
|------|-------------|
| `--new` | New conversations |
| `--new-agent` | New agents |
| `--conversation <id>` | Resume specific conversations |
| `--continue` | Resume the last session |
| `--name <name>` | Resume by agent name |
| `--model` or `-m` | Model selection |
| `--tools` | Remove tools from the context |
| `--permission-mode` | Permission control (acceptEdits, plan for read-only) |

## Advanced Options

Custom system prompts via `--system`, `--system-custom`, or `--system-append`, and memory block configuration using `--init-blocks`, `--block-value`, or `--memory-blocks`.

For automation, `--yolo` auto-allows all tools, while `--tools` restricts which tools are available.
