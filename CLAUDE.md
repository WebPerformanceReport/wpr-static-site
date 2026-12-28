# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install the pinned Eleventy version (Node 22 or later)
npm ci

# Build once
npm run build

# Build and serve locally with live reload
npm start

# Watch mode (build without serving)
npx eleventy --watch

# Debug mode
DEBUG=* npx eleventy
```

Built output goes to `_site/`. There are no tests or linters configured.

## Deployment

| Workflow | Branch | Target |
|---|---|---|
| `deploy-staging-website.yml` | `dev` | `staging.webperformancereport.com` (new server) |
| `deploy-preview.yml` | `dev` | `preview.webperformancereport.com` (old server) |
| `deploy-production-website.yml` | `main` | `webperformancereport.com` (new server) |
| `deploy-production.yml` | `main` | old copy of the website on the old server, no longer public |

The two `-website` workflows build the site and copy only `_site/`. The other two run `git pull` on the server without building, so **keep committing `_site/`** until they are retired.

`report/proxy` and `report/wpt` are separate repositories inside `_site/` on the server. The `-website` workflows never upload or delete them.

`deploy-production-website.yml` runs on every push to `main`. A manual run is a dry run unless you clear that option. Cloudflare keeps pages for a long time, so purge its cache after a deployment. The workflow needs the secrets `PRODUCTION_SSH_HOST`, `PRODUCTION_SSH_USER`, `PRODUCTION_SSH_KEY` and `PRODUCTION_SSH_KNOWN_HOSTS`.

## Architecture

This is an **Eleventy (11ty)** static site. The config is `eleventy.config.js` at the root. It registers the passthrough copies (`style.css`, `assets`, `fonts`, `favicon.ico`, `apple-touch-icon.png`), two date filters used by blog templates (`readableDate`, `htmlDateString`), and the `videoFacade` shortcode used by post layouts. A `.eleventyignore` keeps root Markdown (`CLAUDE.md`, `README.md`) from being built as pages.

**Site metadata:** `_data/site.json` holds the canonical origin and branding (`url`, `name`, `logo`, `defaultImage`). `sitemap.njk` → `/sitemap.xml` and `robots.njk` → `/robots.txt` are generated from it; the sitemap has an `excluded` array at the top for pages that should stay out. `_includes/layouts/shared/schema-post.njk` emits `BlogPosting` + `BreadcrumbList` JSON-LD and is included from `blog/base.njk` when `pageClass == "page--post"`.

**Template system:** Pages are `.liquid` files (front matter + HTML); layouts are `.njk` (Nunjucks) files in `_includes/layouts/`. Liquid files declare their layout in front matter (`layout: layouts/home.njk`) and Nunjucks layouts use `{% block %}` / `{% include %}` for composition.

**Layout structure per section:**
- Each top-level section (home, plans, wave, httpo, about-us) has its own `base.njk` that contains the full HTML shell (head, header, nav, footer). These are intentionally duplicated per section rather than using a single shared base.
- Section-specific layouts live in `_includes/layouts/{section}/`.
- Shared partials (footer, testimonials, catalog, FAQ, subscribe form script) are in `_includes/layouts/shared/`.

**Nunjucks block slots** used across layouts:
- `pagemaincontent` — main section content
- `shared_content_testimonials`, `shared_content_catalog`, `shared_content_footer` — injected shared sections

**CSS:** Single `style.css` at root, loaded with a cache-busting query string (e.g. `?20260114`). Update this string when releasing CSS changes.

**Pricing amounts** on the plans page live in `plans/index.liquid`. Each card has four price spans, one per billing period and currency: `.ui-price--m-eur`, `.ui-price--y-eur`, `.ui-price--m-usd` and `.ui-price--y-usd` (`m` = monthly, `y` = annual). `style.css` only shows the span that matches the checked Monthly/Annual and EUR/USD radios, so a price change means editing all four spans in the card. The compare table repeats each price under the plan name in its header (`.ui-table-compare__price`, same four spans, no decimal markup), so edit those four as well.

**Subscription form** (`_includes/layouts/home-formular.njk`) posts to `/report/proxy/subscribe.php` on the same website, so live, staging, preview and local copies each use their own proxy. The Observatory and WAVE forms do the same. The honeypot field (`name="company"`) and hidden timestamp (`name="ts"`) are anti-spam measures — do not remove them.

**Sub-products** (`/wave/`, `/httpo/`) each have their own entry `.liquid`, layout chain, and thanks pages, following the same pattern as the main site.
