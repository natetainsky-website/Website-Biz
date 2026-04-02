# /schedule — Create and Manage Scheduled Remote Agents

Create, update, list, or run scheduled remote agents (triggers) that execute on a cron schedule — persisting across sessions.

## Usage

```
/schedule <subcommand> [args]
```

## Subcommands

| Subcommand | Description |
|---|---|
| `create` | Create a new scheduled trigger with a cron expression and prompt |
| `list` | List all existing scheduled triggers |
| `run <id>` | Manually trigger a scheduled agent immediately |
| `update <id>` | Update an existing trigger's schedule or prompt |
| `delete <id>` | Delete a scheduled trigger |

## Examples

```
/schedule create "0 9 * * 1-5" /standup     ← run standup Mon–Fri at 9am
/schedule create "*/30 * * * *" check deploy status
/schedule list
/schedule run abc123
/schedule delete abc123
```

## Cron Expression Format

```
┌─ minute (0–59)
│ ┌─ hour (0–23)
│ │ ┌─ day of month (1–31)
│ │ │ ┌─ month (1–12)
│ │ │ │ ┌─ day of week (0–7, 0/7 = Sunday)
│ │ │ │ │
* * * * *
```

**Common patterns:**
- `0 9 * * 1-5` — 9am on weekdays
- `*/30 * * * *` — every 30 minutes
- `0 0 * * *` — daily at midnight
- `0 */4 * * *` — every 4 hours

## When to Use

- **`/loop`** — for recurring tasks within the current session only (transient)
- **`/schedule`** — for persistent recurring tasks that must run on a cron schedule, across sessions and when the Claude Code window is closed

## Notes

- Scheduled agents run remotely and require an active Claude Code account connection.
- The agent context is derived from the prompt you provide at creation time.
- Use `/schedule list` to see status and next-run times for all your triggers.
