---
name: nextjs-sanity-prelaunch-check
description: Pre-launch review for a Next.js site that uses Sanity as its CMS. Covers Sanity tokens and CORS, draft preview, content webhooks and revalidation, images, SEO metadata, redirects and multi-language setups. Use before going live, after migrating a site to Next.js and Sanity, or when published content does not update or preview does not work. Not for Sanity schema design from scratch or for sites on other CMSs.
---

# Next.js + Sanity pre-launch check

Review a Next.js site fed by Sanity before it goes live. Report first; change code only after approval. Check version-specific details (Next.js router, `next-sanity` version) against the project and the current docs instead of assuming.

## Inputs to gather first

- Next.js version and router (App Router or Pages), hosting, and the Sanity project and dataset names (names only, never tokens).
- The Sanity Studio schema, the GROQ queries used by the site, and any webhook or API route code.
- Languages served, and whether the site replaces an older one (redirects matter then).

## Checklist

### 1. Sanity access
- Tokens: a **read** token is only needed server-side for drafts or a private dataset. A **write** token must never reach the browser or a `NEXT_PUBLIC_*` variable. If a token is passed to the browser for live preview, it must be a Viewer-level token.
- A token created in the wrong Sanity project is a common cause of strange failures, such as the draft-mode route returning a 500. Confirm project id and dataset match the token.
- Check the repo and built bundle for tokens. Rotate any that leaked.
- CORS origins list only the real domains (production, staging, local). A missing origin, often `localhost`, shows up as a CORS error naming the origin the browser sent. No `*` with credentials.
- If the dataset is public, make sure nothing private is stored in it.

### 2. Queries
- GROQ queries project only the fields the page needs, instead of fetching entire documents.
- Missing or empty fields do not crash pages. Check optional references and arrays.
- Queries are typed or validated, and slugs are unique per document type and language.

### 3. Draft preview
- Preview or draft mode is gated by a secret and works for editors, and published visitors never see drafts.
- Draft queries use the `previewDrafts` perspective or equivalent for the installed client version.
- Enabling draft mode only sets a cookie. If editors still see published content, the data-fetching layer is not switching. Check that a cached or tagged fetch wrapper keys on draft state, so the published result is not served in draft mode.
- Use a separate client for drafts (token, no CDN). Mixing one client for both is a common way to leak unpublished text or pollute the cache.

### 4. Publishing flow (revalidation)
- A Sanity webhook calls a protected route that revalidates affected paths or tags, and the request signature is verified (`next-sanity` provides `parseBody` for this, and it supports App Router route handlers; the Pages Router needs another validation approach). An unverified webhook lets anyone trigger revalidation.
- Test it: edit a document in the Studio, publish, and confirm the live page changes without a redeploy.
- "The webhook fires but the page stays stale" usually means two caches: Next.js revalidates, but Sanity's CDN returns the response it had a moment earlier. Check CDN usage for the fetch and the `revalidateTag` call signature for the installed Next.js version, since the one-argument form is deprecated in Next.js 16. Read the current docs before changing it.
- Pages that should be static are static; pages that need fresh data say so explicitly.
- If the site is exported as static files, check how content changes trigger a rebuild instead.

### 5. Images
- Images go through the Sanity image pipeline or `next/image` with correct `sizes`, width and height, so layout does not jump.
- Alt text exists in the schema and is filled for content images.
- Remote image domains are allowed in the Next.js config, and nothing loads oversized originals.

### 6. SEO
- Each page has a unique title and meta description, a canonical URL and Open Graph image (`generateMetadata` or equivalent).
- `sitemap.xml` and `robots.txt` exist; staging is `noindex` and production is not.
- Structured data where it fits (organisation, article, breadcrumb), validated.
- Heading structure is sensible: one `h1` per page.

### 7. Migrations and redirects
- Old URLs map to new ones with permanent (301/308) redirects. Compare the old sitemap with the new routes.
- Spam, test or old pages from the previous site are not carried over.
- 404 and error pages exist and are styled.

### 8. Multi-language (if used)
- Locale routing, `hreflang` links and a language switcher that keeps the user on the equivalent page.
- Every language has translated slugs where intended, and a fallback rule for missing translations.
- Right-to-left languages (Arabic, Hebrew) set `dir` and are visually checked.

### 9. Performance and privacy
- Run Lighthouse on mobile for the home page and one content page. Look at LCP, CLS and total JavaScript.
- Fonts are self-hosted or preloaded properly. Third-party scripts (analytics, chat, maps) load only after consent where required.
- Forms have spam protection and server-side validation.

### 10. Operations
- Environment variables are documented per environment and set in the host.
- Editors have Studio accounts with the right roles; the developer's access is removed at handover if agreed.
- Someone knows how to roll back a bad deploy.

## Output format

| Severity | Where | Problem | Fix |
|---|---|---|---|

- **Blocks launch:** leaked write token, drafts visible publicly, broken publish flow, missing redirects for ranked URLs, noindex left on production.
- **Fix soon:** image sizing, metadata gaps, performance.
- **Nice to have:** structured data extras.

End with the three first fixes and a list of what could not be verified.

## Rules

- Never print tokens. Use placeholders and recommend rotation if one is exposed.
- Do not edit content in a live dataset without explicit approval.
