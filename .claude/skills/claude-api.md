# /claude-api — Build Apps with the Claude API

Helps build LLM-powered applications using the Anthropic Claude API or Agent SDK.

## Defaults (Unless User Specifies Otherwise)

- **Model:** `claude-opus-4-6`
- **Thinking:** `thinking: {type: "adaptive"}` for anything non-trivial
- **Streaming:** default to streaming for long inputs/outputs to prevent timeout

## Which Surface to Use

| Need | Use |
|---|---|
| Classification, summarization, Q&A | Claude API — single request |
| Multi-step pipelines with your own tools | Claude API + tool use |
| Agent that reads files/web/runs shell commands | Agent SDK |
| Batch processing | Claude API Batches endpoint |

**Decision rule:** Only reach for the Agent SDK when Claude itself needs to discover and access files, the web, or shell — not just when your app does those things and hands data to Claude.

## Language Detection

Check project files to determine language:
- `*.py`, `requirements.txt`, `pyproject.toml` → Python
- `*.ts`, `*.tsx`, `tsconfig.json`, `package.json` → TypeScript
- `*.java`, `pom.xml`, `build.gradle` → Java
- `*.go`, `go.mod` → Go
- `*.rb`, `Gemfile` → Ruby
- `*.cs`, `*.csproj` → C#
- `*.php`, `composer.json` → PHP

If ambiguous, ask the user which language they're targeting.

## Current Models

| Model | ID | Context | Cost (in/out per 1M) |
|---|---|---|---|
| Claude Opus 4.6 | `claude-opus-4-6` | 200K (1M beta) | $5 / $25 |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 200K (1M beta) | $3 / $15 |
| Claude Haiku 4.5 | `claude-haiku-4-5` | 200K | $1 / $5 |

**Always use `claude-opus-4-6` as the default.** Only change model if the user explicitly requests it.

## Thinking

- **Opus 4.6 / Sonnet 4.6:** Use `thinking: {type: "adaptive"}` — `budget_tokens` is **deprecated** on both.
- **Older models only:** Use `thinking: {type: "enabled", budget_tokens: N}` where N < `max_tokens` (min 1024).
- Effort parameter: `output_config: {effort: "low"|"medium"|"high"|"max"}` — `max` is Opus 4.6 only.

## Quick Examples

### Python
```python
import anthropic
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    messages=[{"role": "user", "content": "Solve this problem..."}]
)
for block in response.content:
    if block.type == "text":
        print(block.text)
```

### TypeScript
```typescript
import Anthropic from "@anthropic-ai/sdk";
const client = new Anthropic();

const response = await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages: [{ role: "user", content: "Solve this problem..." }],
});
for (const block of response.content) {
    if (block.type === "text") console.log(block.text);
}
```

## Tool Use (Manual Loop)

```python
while True:
    response = client.messages.create(model="claude-opus-4-6", tools=tools, messages=messages, max_tokens=16000)
    if response.stop_reason == "end_turn":
        break
    messages.append({"role": "assistant", "content": response.content})
    tool_results = []
    for block in response.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            tool_results.append({"type": "tool_result", "tool_use_id": block.id, "content": result})
    messages.append({"role": "user", "content": tool_results})
```

Use `client.beta.messages.tool_runner()` (Python/TS) for automatic loop handling.

## Agent SDK (Python)

```python
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage
import anyio

async def main():
    async for message in query(
        prompt="Scan this codebase for bugs",
        options=ClaudeAgentOptions(
            cwd="/path/to/project",
            allowed_tools=["Read", "Glob", "Grep", "Bash"],
            permission_mode="acceptEdits"
        )
    ):
        if isinstance(message, ResultMessage):
            print(message.result)

anyio.run(main)
```

## Key Rules

- API keys must come from environment variables — never hardcode them.
- Always check `block.type` before accessing type-specific fields (`.text`, `.thinking`, etc.).
- `max_tokens`: use ~16000 for non-streaming, ~64000 for streaming. Don't lowball it.
- Opus 4.6 supports up to 128K `max_tokens` but **requires streaming** for large values.
- Use `output_config: {format: {...}}` for structured outputs (not the deprecated `output_format`).
- For prompt caching: stable content first, volatile content last, `cache_control: {type: "ephemeral"}` at stability boundaries.
