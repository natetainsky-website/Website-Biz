# /page — Create a New Page

Scaffold a new page/route in the project.

## Process

1. **Identify the routing system**: Determine whether the project uses file-based routing (Next.js, Nuxt, SvelteKit), a router config (React Router, Vue Router), or server-side routing.
2. **Check the route structure**: Look at existing pages to match naming, folder depth, and layout conventions.
3. **Create the page file**: Place it in the correct directory with the correct filename/extension.
4. **Wire up layout**: Apply the appropriate layout wrapper or parent component that existing pages use.
5. **Add the route**: If the project requires manual route registration (config file, router setup), add the new route entry.
6. **Add navigation link**: If there is a nav component, add a link to the new page only if the user requests it.

## Rules

- Match the data-fetching pattern of existing pages (getServerSideProps, loader, asyncData, etc.).
- Do NOT add authentication guards unless the user asks.
- Do NOT generate placeholder lorem ipsum content — use minimal, realistic stub content.
- Reuse existing layout components rather than rebuilding page chrome.

## Output

The page file and any required route registration changes only.
