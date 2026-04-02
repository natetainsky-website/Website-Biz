# /style — Style a Component or Section

Apply or improve styles on a target component or page section.

## Process

1. **Read the file**: Understand the current markup and any existing styles.
2. **Identify the styling system**: Determine the project's CSS approach (Tailwind, CSS Modules, global CSS, styled-components, Sass, etc.).
3. **Apply styles**: Use the project's system exclusively. Do not introduce a new method.
4. **Design tokens**: Pull colors, spacing, fonts, and shadows from the project's token/theme system — never hardcode raw values that belong there.
5. **States**: Cover all interactive states — `:hover`, `:focus-visible`, `:active`, `:disabled`, loading states — where applicable.
6. **Dark mode**: If the project supports dark mode, add dark mode variants.

## Rules

- Do not change the HTML structure to work around a styling challenge — fix the styles.
- Remove any inline styles you encounter on elements you're editing, and replace with the project's system.
- Do not add `transition: all` — always specify the property being transitioned.
- `z-index` must use values from a defined scale or comment why an arbitrary value is needed.
- Accessibility: ensure sufficient color contrast (WCAG AA minimum: 4.5:1 for normal text, 3:1 for large text).

## Output

Edited file(s) with style changes. No prose explanation needed unless a design decision was ambiguous.
