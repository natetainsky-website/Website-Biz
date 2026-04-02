# /simplify — Code Review and Cleanup

Review all recently changed files for reuse, quality, and efficiency. Fix every issue found.

## Phase 1: Identify Changes

Run `git diff` (or `git diff HEAD` if staged) to see what changed. If no git changes, review the most recently modified files mentioned in the conversation.

## Phase 2: Launch Three Review Agents in Parallel

Use the Agent tool to launch all three agents **concurrently in a single message**. Pass the full diff to each agent for complete context.

### Agent 1: Code Reuse Review

For each change:
1. **Search for existing utilities** that could replace newly written code — check utility directories, shared modules, and files adjacent to the changed ones.
2. **Flag new functions that duplicate existing functionality** — suggest the existing function instead.
3. **Flag inline logic that could use an existing utility** — hand-rolled string manipulation, manual path handling, custom env checks, ad-hoc type guards.

### Agent 2: Code Quality Review

Review for hacky patterns:
1. **Redundant state** — state that duplicates existing state, cached values that could be derived
2. **Parameter sprawl** — adding new params instead of generalizing existing ones
3. **Copy-paste with slight variation** — near-duplicate blocks that should be unified
4. **Leaky abstractions** — exposing internal details, breaking existing abstraction boundaries
5. **Stringly-typed code** — raw strings where constants, enums, or branded types already exist
6. **Unnecessary JSX nesting** — wrapper elements that add no layout value
7. **Unnecessary comments** — comments explaining WHAT (well-named identifiers do that), narrating the change, or referencing the task — delete them; keep only non-obvious WHY

### Agent 3: Efficiency Review

Review for efficiency issues:
1. **Unnecessary work** — redundant computations, repeated file reads, duplicate API calls, N+1 patterns
2. **Missed concurrency** — independent operations run sequentially that could run in parallel
3. **Hot-path bloat** — new blocking work added to startup or per-request/per-render paths
4. **Recurring no-op updates** — state updates in polling loops or event handlers that fire unconditionally without change detection
5. **Unnecessary existence checks** — pre-checking file/resource existence before operating (TOCTOU anti-pattern) — operate directly and handle the error
6. **Memory** — unbounded data structures, missing cleanup, event listener leaks
7. **Overly broad operations** — reading entire files when only a portion is needed

## Phase 3: Fix Issues

Wait for all three agents to complete. Aggregate their findings and fix each issue directly in the code.

- If a finding is a false positive or not worth addressing, note it briefly and skip — do not argue.
- When done, briefly summarize what was fixed (or confirm the code was already clean).
