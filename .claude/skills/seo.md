# /seo — Add SEO Optimizations

Improve the SEO of a page or the entire site.

## Process

1. **Audit the target**: Read the page file and check for missing or thin metadata.
2. **Implement metadata**: Add/improve `<title>`, `<meta name="description">`, Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`), and Twitter card tags.
3. **Check semantic HTML**: Confirm a single `<h1>` per page, logical heading hierarchy (h1→h2→h3), and that key content is in the HTML (not JS-only rendered).
4. **Structured data**: Add JSON-LD schema markup if relevant (Article, Product, BreadcrumbList, Organization) using the project's head injection method.
5. **Technical checks**: Verify `<link rel="canonical">` is set, images have descriptive `alt` text, and links have meaningful text (no "click here").
6. **Sitemap/robots**: If the project has a sitemap or robots.txt, ensure the new page is included and not inadvertently blocked.

## Rules

- Title format: `Page Name | Site Name`, under 60 characters.
- Meta descriptions: 120–160 characters, unique per page, written for humans.
- Never stuff keywords. Write naturally.
- Do NOT add SEO tags that duplicate what a framework (Next.js `<Head>`, Nuxt `useHead`) already handles globally — only add page-specific overrides.

## Output

Modified file(s) with SEO additions. Note any items that require content decisions (e.g., og:image URL, canonical domain).
