# /component — Create a UI Component

Build a new UI component based on the user's description.

## Process

1. **Understand the component**: Identify its purpose, props/inputs, states, and interactions.
2. **Check existing patterns**: Scan the codebase for similar components, shared utilities, design tokens, and style conventions before writing anything new.
3. **Implement**: Create the component file following the project's framework (React/Vue/Svelte/etc.), naming conventions, and folder structure.
4. **Style**: Apply styles using the project's method (CSS modules, Tailwind, styled-components, etc.). Match the existing visual language.
5. **Export**: Add the component to the appropriate index/barrel file if the project uses them.
6. **Verify**: Confirm the component renders correctly by checking for obvious errors and that all props are handled.

## Rules

- Do NOT add props, variants, or features beyond what was requested.
- Do NOT create a new styling system if one already exists — use what's there.
- Keep the component self-contained and avoid global side effects.
- Accessibility: always include appropriate ARIA attributes, semantic HTML, and keyboard interaction for interactive elements.
- Never hardcode colors, spacing, or typography values that belong in a design token or theme file.

## Output

Produce the component file(s) only. Do not generate stories, tests, or documentation unless explicitly asked.
