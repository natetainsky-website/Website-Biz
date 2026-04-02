# /keybindings-help — Customize Keyboard Shortcuts

Create or modify `~/.claude/keybindings.json` to rebind keys in Claude Code.

## Critical Rules

- **Always read the file first** before editing — merge changes, never replace the entire file.
- Use **Edit** for existing files, **Write** only if the file does not exist yet.
- Run `/doctor` to validate — it reports keybinding errors and warnings.

## File Format

```json
{
  "$schema": "https://www.schemastore.org/claude-code-keybindings.json",
  "$docs": "https://code.claude.com/docs/en/keybindings",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor"
      }
    }
  ]
}
```

Always include `$schema` and `$docs` fields.

## Keystroke Syntax

- **Modifiers:** `ctrl`, `alt`/`opt`, `shift`, `meta`/`cmd`
- **Special keys:** `escape`, `enter`, `tab`, `space`, `backspace`, `delete`, `up`, `down`, `left`, `right`
- **Chords:** Space-separated, e.g. `ctrl+k ctrl+s` (1-second timeout between)
- **Examples:** `ctrl+shift+p`, `alt+enter`, `ctrl+k ctrl+n`

## Unbinding a Key

Set to `null` to remove a default binding:
```json
{ "bindings": { "ctrl+s": null } }
```

## Common Patterns

**Rebind a key** (unbind old, bind new):
```json
{
  "context": "Chat",
  "bindings": {
    "ctrl+g": null,
    "ctrl+e": "chat:externalEditor"
  }
}
```

**Add a chord:**
```json
{
  "context": "Global",
  "bindings": {
    "ctrl+k ctrl+t": "app:toggleTodos"
  }
}
```

## Reserved Keys (Do Not Rebind)

- `ctrl+c` — Terminal interrupt (hardcoded)
- `ctrl+d` — Exit (hardcoded)
- `ctrl+m` — Identical to Enter in terminals
- `ctrl+z` — Unix process suspend
- `cmd+c/v/x/q/w/tab/space` — macOS system shortcuts

## Available Contexts

`Global`, `Chat`, `Autocomplete`, `Confirmation`, `Help`, `Transcript`, `HistorySearch`, `Task`, `ThemePicker`, `Settings`, `Tabs`, `Attachments`, `Footer`, `MessageSelector`, `DiffDialog`, `ModelPicker`, `Select`, `Plugin`

## Key Actions (Most Useful)

| Action | Default | Context |
|---|---|---|
| `app:toggleTodos` | `ctrl+t` | Global |
| `app:toggleTranscript` | `ctrl+o` | Global |
| `chat:externalEditor` | `ctrl+g` | Chat |
| `chat:submit` | `enter` | Chat |
| `chat:stash` | `ctrl+s` | Chat |
| `chat:cycleMode` | `shift+tab` | Chat |
| `chat:modelPicker` | `meta+p` | Chat |
| `chat:fastMode` | `meta+o` | Chat |
| `chat:thinkingToggle` | `meta+t` | Chat |
| `history:search` | `ctrl+r` | Global |
| `task:background` | `ctrl+b` | Task |
| `autocomplete:accept` | `tab` | Autocomplete |

## Validation

`/doctor` reports issues in the "Keybinding Configuration Issues" section:

| Issue | Fix |
|---|---|
| `Unknown context "X"` | Use exact context names from the list above |
| `Duplicate key "X"` | Remove the duplicate in the same context |
| `Could not parse keystroke "X"` | Check `+` between modifiers, valid key names |
| `Invalid action for "X"` | Actions must be strings or `null` |
