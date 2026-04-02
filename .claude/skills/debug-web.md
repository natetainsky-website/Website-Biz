# /debug-web — Debug a Web Issue

Systematically diagnose and fix a reported bug.

## Process

1. **Reproduce the problem**: Read the bug description carefully. Identify the specific file(s), component(s), and conditions where the issue occurs.
2. **Read the relevant code**: Do not guess. Read the actual file before proposing a fix.
3. **Form a hypothesis**: State what you believe is causing the bug and why.
4. **Verify the hypothesis**: Look for evidence in the code — check data flow, conditional logic, side effects, timing, and environment assumptions.
5. **Fix**: Apply the minimal change that resolves the root cause. Do not rewrite surrounding code.
6. **Explain**: Briefly describe what the bug was and why the fix works.

## Common Web Bug Categories

- **Layout/rendering**: Incorrect CSS specificity, stacking context issues (`z-index`), flex/grid misconfiguration, missing `key` props in lists.
- **State bugs**: Stale closure, missing dependency array entries in `useEffect`, mutation of state directly instead of via setter.
- **Async/data fetching**: Race conditions, unhandled promise rejections, missing loading/error states, data fetched before component mounts.
- **Hydration mismatches**: Server-rendered HTML differs from client render (common with dates, random values, `window` access on server).
- **Event handling**: Missing `preventDefault()`, event delegation issues, memory leaks from unremoved event listeners.
- **Network**: Wrong HTTP method, missing auth header, CORS error, incorrect Content-Type.

## Rules

- Fix the reported bug only. Do not refactor unrelated code.
- If the root cause is ambiguous after reading the code, say so and ask a targeted question rather than guessing.
- Do not add workarounds that hide the bug — fix the underlying cause.

## Output

Fixed file(s) + a one-paragraph explanation of the root cause and fix.
