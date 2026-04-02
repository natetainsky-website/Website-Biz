# /update-config — Modify Claude Code Settings

Configure Claude Code behavior by editing `settings.json` files and hooks.

## When to Use Hooks vs Preferences

Hooks are required for **automated reactions to events** (not memory/preferences):
- "After writing files, run prettier" → `PostToolUse` hook on `Write|Edit`
- "Before bash commands, log them" → `PreToolUse` hook on `Bash`
- "Always run tests after code changes" → `PostToolUse` hook

**Hook events:** `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PreCompact`, `PostCompact`, `Stop`, `Notification`, `SessionStart`, `UserPromptSubmit`

## Critical Rules

1. **Always read the target file before writing** — merge, never replace.
2. When adding to permission or hook arrays, preserve existing entries.
3. Validate JSON syntax after every edit.

## Settings File Locations

| File | Scope | Use For |
|---|---|---|
| `~/.claude/settings.json` | Global | Personal preferences for all projects |
| `.claude/settings.json` | Project | Team-wide hooks, permissions (commit this) |
| `.claude/settings.local.json` | Project-local | Personal overrides (gitignore this) |

## Common Settings

```json
{
  "permissions": {
    "allow": ["Bash(npm:*)", "Bash(git:*)"],
    "deny": ["Bash(rm -rf:*)"],
    "defaultMode": "default"
  },
  "env": { "DEBUG": "true" },
  "model": "sonnet"
}
```

## Hook Structure

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "your-command-here",
        "timeout": 60
      }]
    }]
  }
}
```

## Common Hook Patterns

**Auto-format after writes:**
```json
{
  "type": "command",
  "command": "jq -r '.tool_response.filePath // .tool_input.file_path' | { read -r f; prettier --write \"$f\"; } 2>/dev/null || true"
}
```

**Log all bash commands:**
```json
{
  "type": "command",
  "command": "jq -r '.tool_input.command' >> ~/.claude/bash-log.txt"
}
```

**Run tests after code changes:**
```json
{
  "type": "command",
  "command": "jq -r '.tool_input.file_path // .tool_response.filePath' | grep -E '\\.(ts|js)$' && npm test || true"
}
```

## Hook Construction Workflow

1. **Read the target file** — check for existing hooks on the same event+matcher.
2. **Build the command** — extract stdin payload safely with `jq -r` into a quoted variable.
3. **Pipe-test the raw command** before writing: `echo '{"tool_name":"Edit","tool_input":{"file_path":"<real-file>"}}' | <cmd>`
4. **Write the JSON** — merge into the target file.
5. **Validate syntax**: `jq -e '.hooks.<event>[] | select(.matcher == "<matcher>") | .hooks[] | .command' <file>`
6. **Prove the hook fires** by triggering the matching tool, then confirm the side effect occurred.

## Hook Input (stdin)

```json
{
  "session_id": "abc123",
  "tool_name": "Write",
  "tool_input": { "file_path": "/path/to/file.txt", "content": "..." },
  "tool_response": { "success": true }
}
```

## Hook JSON Output

Hooks can return JSON to control behavior:
```json
{
  "continue": false,
  "stopReason": "Blocked by hook",
  "decision": "block",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "Context injected back to model"
  }
}
```

## Permission Rule Syntax

- Exact: `"Bash(npm run test)"`
- Prefix wildcard: `"Bash(git:*)"` — matches `git status`, `git commit`, etc.
- Tool only: `"Read"` — allows all Read operations

## Troubleshooting

If a hook isn't running after writing it:
1. Check JSON syntax with `jq . <file>`
2. Verify the matcher matches the tool name exactly (`Bash`, `Write`, `Edit`)
3. Open `/hooks` in the UI to reload config — the settings watcher only watches directories that had a settings file at session start
