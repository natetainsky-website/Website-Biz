# /deploy-check — Pre-Deployment Checklist

Audit the project and flag anything that could cause problems in production.

## Checklist

Run through each category and report: PASS, FAIL, or N/A.

### Security
- [ ] No hardcoded secrets, API keys, or passwords in source files
- [ ] `.env` / `.env.local` is in `.gitignore`
- [ ] All environment variables used at runtime are documented (e.g., in `.env.example`)
- [ ] No `console.log` statements that expose sensitive data
- [ ] Dependencies have no known critical CVEs (`npm audit` / `yarn audit`)
- [ ] CSP headers configured (if applicable)
- [ ] Auth-protected routes are actually protected server-side (not just client-side)

### Build & Configuration
- [ ] `npm run build` (or equivalent) completes without errors
- [ ] No TypeScript errors (`tsc --noEmit`)
- [ ] No ESLint errors on changed files
- [ ] Production environment variables are set in the deployment platform
- [ ] API base URLs point to production endpoints, not localhost

### Performance
- [ ] Images are optimized (compressed, correct format, have width/height)
- [ ] No development-only dependencies included in the production bundle
- [ ] Source maps disabled or restricted in production (not publicly accessible)

### Functionality
- [ ] All forms submit correctly
- [ ] 404 and error pages are implemented
- [ ] All external links open correctly
- [ ] No broken internal links or routes

### SEO & Meta
- [ ] Each page has a unique `<title>` and `<meta name="description">`
- [ ] `robots.txt` exists and is configured correctly
- [ ] Sitemap exists (if applicable)

## Output

A report listing each item's status. For each FAIL, include the file/location and a brief remediation step.
