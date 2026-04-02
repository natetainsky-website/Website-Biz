# /responsive — Make a Layout Responsive

Audit and fix a component or page so it renders well across all breakpoints.

## Process

1. **Read the target file(s)**: Understand the current layout structure before touching anything.
2. **Identify the breakpoint system**: Check the project's CSS framework or custom breakpoint tokens (mobile-first vs desktop-first, specific px/rem values).
3. **Find the problem areas**: Look for fixed widths, overflow issues, unscaled fonts, touch targets smaller than 44px, and horizontal scroll on small screens.
4. **Apply fixes**: Use the project's breakpoint utilities (Tailwind responsive prefixes, CSS media queries, CSS Grid/Flexbox intrinsic sizing) to resolve each issue.
5. **Verify key viewports**: Check logic covers at minimum: 375px (mobile), 768px (tablet), 1280px (desktop).

## Rules

- Mobile-first by default unless the project is already desktop-first.
- Never use `!important` to override existing responsive styles — fix the root cause.
- Prefer intrinsic sizing (`min-content`, `max-content`, `clamp()`, `auto-fit`) over hard breakpoint overrides where possible.
- Do not restructure the component's HTML solely for responsive reasons — prefer CSS solutions.
- Images: ensure `width: 100%` and appropriate `aspect-ratio` are set; use `srcset`/`sizes` only if the project already does so.

## Output

Edited file(s) with responsive fixes. Briefly list what was changed and why.
