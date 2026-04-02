# /loop — Run a Prompt on a Recurring Interval

Repeats a prompt or slash command on a regular schedule within the current session.

## Usage

```
/loop [interval] <prompt or /command>
```

**Intervals:** `Ns`, `Nm`, `Nh`, `Nd` — e.g. `5m`, `30m`, `2h`, `1d`  
Minimum granularity is **1 minute**. If no interval is given, defaults to **10 minutes**.

## Examples

```
/loop 5m /babysit-prs
/loop 30m check the deploy status
/loop 1h /standup 1
/loop check the deploy          ← defaults to 10m
/loop check the deploy every 20m
```

## When to Use

- Polling for CI/deploy status ("check the deploy every 5 minutes")
- Recurring reminders during a work session
- Repeatedly running a skill on new input (e.g., PR review, standup)
- Watching for a condition to become true

## Notes

- The loop runs for the duration of the current session only — it does not persist across sessions.
- For persistent scheduled tasks that run on a cron schedule (across sessions), use `/schedule` instead.
- To stop the loop, use `ctrl+c` or interrupt the session.
