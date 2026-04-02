# /session-start-hook — Create a SessionStart Hook for Claude Code on the Web

Set up a `.claude/hooks/session-start.sh` script that installs dependencies so tests and linters work in remote Claude Code sessions.

## Hook Basics

### Input (via stdin)
```json
{
  "session_id": "abc123",
  "source": "startup|resume|clear|compact",
  "hook_event_name": "SessionStart",
  "cwd": "/workspace/repo"
}
```

### Key Environment Variables

| Variable | Purpose |
|---|---|
| `$CLAUDE_PROJECT_DIR` | Repository root path |
| `$CLAUDE_ENV_FILE` | Write `export VAR=value` lines here to persist env vars |
| `$CLAUDE_CODE_REMOTE` | Set to `"true"` in remote/web sessions |

### Async Mode (Optional)

```bash
#!/bin/bash
set -euo pipefail
echo '{"async": true, "asyncTimeout": 300000}'
npm install   # runs in background while session starts
```

Use sync (no async output) by default — it guarantees dependencies exist before Claude acts. Switch to async only if the user wants faster session startup at the cost of a potential race condition.

## Workflow

Follow these steps in order:

### 1. Analyze Dependencies

Read the project's dependency manifests:
- `package.json` / `package-lock.json` → npm
- `pyproject.toml` / `requirements.txt` → pip/Poetry
- `Cargo.toml` → cargo
- `go.mod` → go
- `Gemfile` → bundler

Also read `README.md` or any setup docs for additional context.

### 2. Create the Hook Script

```bash
mkdir -p .claude/hooks
cat > .claude/hooks/session-start.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# Only run in remote Claude Code sessions
if [ "${CLAUDE_CODE_REMOTE:-}" != "true" ]; then
  exit 0
fi

# Install dependencies
npm install  # or pip install -r requirements.txt, etc.
EOF

chmod +x .claude/hooks/session-start.sh
```

**Principles:**
- Skip in local sessions with the `CLAUDE_CODE_REMOTE` guard unless user asks otherwise.
- Be idempotent (safe to run multiple times).
- Non-interactive (no user prompts).
- Prefer install methods that benefit from container caching (`npm install` over `npm ci`).

### 3. Register in Settings

Add to `.claude/settings.json` (merge if it already exists):
```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/session-start.sh"
      }]
    }]
  }
}
```

### 4. Validate the Hook

Run the hook directly to confirm it works:
```bash
CLAUDE_CODE_REMOTE=true ./.claude/hooks/session-start.sh
```

Verify the script completes without errors and dependencies are installed.

### 5. Validate Linter

Find and run the linter on one example file (not the whole project):
```bash
npx eslint src/index.ts   # or pylint, rubocop, etc.
```

Fix any issues in the hook script and re-test.

### 6. Validate Tests

Find and run one test (not the whole suite):
```bash
npx jest --testPathPattern="auth.test"   # or pytest, etc.
```

Fix any issues and re-test.

### 7. Commit and Push

```bash
git add .claude/hooks/session-start.sh .claude/settings.json
git commit -m "Add SessionStart hook for remote dependency installation"
git push
```

## Summary Format (Final Message to User)

```
## SessionStart Hook Summary

**Changes made:** [list files created/modified]

**Validation results:**
1. ✅/‼️ Session hook execution — [details if failed]
2. ✅/‼️ Linter execution — [command used, details if failed]
3. ✅/‼️ Test execution — [command used, details if failed]

**Hook mode:** Synchronous
[Explain sync tradeoff: guaranteed deps before session vs slower startup.
Offer to switch to async if user prefers faster startup.]

Once merged to the default branch, all future remote sessions will use this hook automatically.
```
