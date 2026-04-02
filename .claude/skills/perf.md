# /perf — Web Performance Optimization

Identify and fix performance bottlenecks in a page or component.

## Process

1. **Read the target file(s)**: Look for common performance anti-patterns.
2. **Audit for these issues**:
   - **Images**: Missing `width`/`height` (causes layout shift), unoptimized formats (prefer WebP/AVIF), missing `loading="lazy"` on below-the-fold images, missing `fetchpriority="high"` on the LCP image.
   - **JavaScript**: Unnecessary re-renders, missing memoization for expensive computations, large synchronous operations on the main thread, unneeded dependencies imported in a hot path.
   - **CSS**: Render-blocking stylesheets, unused CSS loaded eagerly.
   - **Fonts**: Missing `font-display: swap`, no preload for critical fonts.
   - **Data fetching**: Waterfalls (sequential fetches that could be parallel), missing caching headers, over-fetching (fetching more data than the page uses).
   - **Bundle size**: Importing an entire library when only one function is needed.
3. **Apply fixes**: Fix each issue found directly in the code.
4. **Summarize**: Note each change and the Core Web Vital it improves (LCP, CLS, INP/FID, TTFB).

## Rules

- Do not apply speculative optimizations. Only fix measurable or clearly obvious issues.
- Do not add a caching layer, CDN config, or build-tool config change without confirming with the user — these affect infrastructure.
- Lazy loading: use `loading="lazy"` on `<img>` only for below-the-fold content. Never lazy-load the hero/LCP image.

## Output

Edited file(s) + a brief performance changelog.
