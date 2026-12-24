# Web Design Review Report — medialternatives.com

**Date:** 2026-12-23  
**Site:** https://medialternatives.com/ (Cloudflare Workers, `medialternatives-failover`)  
**Branch / commits:** `recovery` — `cda6db63`, `69a22267`, `beefb03e`, `ec021a40`, `3fcb873a`  
**Deployed Worker version:** `baa19c5c-9256-48c8-a480-547d5b4c50c0`

## Scope

Visual/design review of the live site using the `web-design-reviewer` skill workflow, followed by safe source fixes, rebuild, and live deploy.

**Pages reviewed:** `/`, `/blog`, `/about`, `/handbook`, `/support`, `/republish`, `/case`, `/environment`  
**Viewports:** 375×812 (mobile), 768×1024 (tablet), 1280×900 (desktop), 1920×1080 (wide)

## Method

- Loaded the `web-design-reviewer` skill and followed its checklist (layout, overflow, typography, responsive behavior, accessibility/console issues, source inspection).
- Browser automation: Firefox DevTools MCP could not start in this environment; Playwright/Chromium was used with a normal browser user-agent. The site's WAF blocks `HeadlessChrome` UAs (intentional rule), so a normal UA was required for checks.
- Evidence sources: live DOM geometry/computed styles, console/network logs, Playwright screenshots (`/tmp/opencode/ma-review/`), and source inspection in `frontend-app/src/`.
- Quality gates: `pnpm type-check`, `pnpm lint`, `pnpm build:cloudflare`.
- Verification: local `next start` + Playwright checks, then live Playwright/curl checks after deploy.

## Findings

| Severity | Issue | Evidence | Source | Status |
|---|---|---|---|---|
| P1 | Mobile site title overflow/clipping | At 375px, `h1.site-title a` rendered ~425px wide inside a 351px container (right edge 437px). `overflow-x: hidden` hid the scrollbar but clipped the title. | `frontend-app/src/styles/additional.css` | Fixed |
| P1 | `/about` returns HTTP 500 | Live `/about` returned 500 with empty body/title. Request-time `fs.readFile` of bundled markdown unavailable in Worker. | `frontend-app/src/app/about/page.tsx` | **Fixed** |
| P2 | Font CSS variables not resolving from `:root` | Next font variables were attached to `<body>`, but `:root` defined `--font-body`/`--font-heading`; body/`h2` fell back to Times New Roman. | `frontend-app/src/app/layout.tsx`, `frontend-app/src/app/globals.css` | Fixed |
| P2 | Dead navbar CSS module / `nav-link undefined` | Module rules targeted hashed/global Bootstrap classes incorrectly; links rendered `class="nav-link undefined"` and inherited blue link color. | `frontend-app/src/components/Header/Navbar.tsx`, `frontend-app/src/styles/components/navbar.module.css` | Fixed |
| P2 | Low-contrast "Read Full Story" button | `#00e7ff` on `#04AA6D` = 1.99:1 contrast (WCAG AA fail); tap target ~28px tall on mobile. | `frontend-app/src/components/Posts/PostCard.tsx`, legacy style in `additional.css` | Contrast unchanged (user decision); mobile tap target enlarged to ≥44px |
| P2 | Corrupted handbook cover image | `/images/handbook-cover.jpg` returned 200 but browser decoded `naturalWidth: 0`; file began with UTF-8 replacement bytes, not a valid JPEG. | `frontend-app/public/images/handbook-cover.jpg` | Fixed — valid 819×1157 JFIF JPEG restored from `2c390f96` (`742588e4`, deploy `c6e581fc`, `naturalWidth: 819`) |
| P2 | Console/network noise | `/_vercel/speed-insights/script.js` 404 (Vercel-only component); `audio.com` embed blocked by `X-Frame-Options: sameorigin`; client-side WordPress categories CORS/403; misc 403/404 resource errors. | `frontend-app/src/app/layout.tsx`, handbook embed, sidebar category widgets | SpeedInsights removed; categories CORS/403 no longer reproduces (WordPress.com returns `access-control-allow-origin: https://medialternatives.com` and 200); only external `audio.com/embed.js` block remains (third-party `X-Frame-Options: sameorigin`, cannot fix locally) |
| P3 | Duplicate head tags | `<meta name="viewport">` and `<link rel="manifest">` appeared twice. | `frontend-app/src/app/layout.tsx` | Fixed |
| P3 | Tag/visited-link contrast | Visited link `#B800FF` on `#e3e3e3` = 3.65:1; several tag-cloud chips fail AA. | `frontend-app/src/styles/additional.css` | Not changed (user decision) |

## Fixes Applied

### Source changes (deployed)

#### Design fixes (commits `cda6db63`, `69a22267`)

- `frontend-app/src/styles/additional.css`
  - Changed `h1.site-title` from fixed `40px` to `clamp(26px, 8vw, 40px)` and added `overflow-wrap: break-word`.
- `frontend-app/src/app/layout.tsx`
  - Moved Next font variable classes to `<html>` so `:root` CSS custom properties resolve.
  - Removed duplicate manual viewport/manifest/PWA head tags.
  - Removed Vercel `<SpeedInsights />` import/render.
- `frontend-app/src/components/Header/Navbar.tsx`
  - Removed nonexistent `styles.navLink` usage (eliminated `class="nav-link undefined"`).
- `frontend-app/src/styles/components/navbar.module.css`
  - Rewrote module selectors to target Bootstrap globals via `:global(...)` so intended navbar styling applies.
- `frontend-app/open-next.config.ts`
  - Updated stale comment from "temporary Vercel failover" to "current Cloudflare Workers host".

#### `/about` 500 fix and related pages (commits `beefb03e`, `ec021a40`, `3fcb873a`)

The core issue: `fs.readFile` at request-time reads `src/content/*.md` but markdown files are not bundled into the Worker, causing 500.

- `frontend-app/next.config.ts`
  - Added webpack rule: `config.module.rules.push({ test: /\.md$/, type: 'asset/source' })` to bundle `.md` files as source strings.
- `frontend-app/src/types/markdown.d.ts`
  - New file: TypeScript module declaration for `*.md` to allow import as string.
- `frontend-app/src/app/about/page.tsx`
  - Changed from `fs.readFile(path.join(process.cwd(), 'src', 'content', 'about.md'))` to static import `import aboutContent from '@/content/about.md'`.
  - Component changed from async (server action) to sync.
- `frontend-app/src/app/support/page.tsx`
  - Same pattern: bundled import of `support.md`.
- `frontend-app/src/app/republish/page.tsx`
  - Same pattern: bundled import of `publish.md`.
- `frontend-app/src/app/case/page.tsx`
  - Same pattern: bundled import of `case.md`.
- `frontend-app/src/app/environment/page.tsx`
  - Same pattern: bundled import of `environment.md`; URLs loaded from string directly.

**Deployed version:** `baa19c5c-9256-48c8-a480-547d5b4c50c0`

## Verification

### Automated checks

- `pnpm type-check` — pass
- `pnpm lint` — pass
- `pnpm build:cloudflare` — pass
- `pnpm test` — **pre-existing (unrelated):** 5 failed suites / 15 failed tests / 36 passed

### Live verification (after second deploy)

| Path | Status | Notes |
|---|---|---|
| `/` | 200 | Homepage loads |
| `/blog` | 200 | Blog page loads |
| `/about` | 200 | **Fixed** — previously 500 |
| `/support` | 200 | **Fixed** — previously 500 |
| `/republish` | 200 | **Fixed** — previously 500 |
| `/case` | 200 | **Fixed** — previously 500 |
| `/environment` | 200 | **Fixed** — previously 500 |
| `/handbook` | 200 | Handbook loads |
| `POST /api/revalidate` (unauth) | 401 | Security working |
| `POST /api/revalidate` (auth) | 200 | On-demand revalidation working |
| `GPTBot` UA request | 403 | WAF blocking working |

## Decision

- **Legacy palette kept (user decision):** the original green/cyan button and multi-colored tag-cloud/visited-link colors remain unchanged despite WCAG AA contrast failures, to preserve the original Blaskan visual identity.

## Remaining Work

1. **`medialternatives-sn3` (P2):** Replace corrupted `public/images/handbook-cover.jpg` — **DONE** (commit `742588e4`). Image restored from valid JFIF JPEG at `2c390f96`; deployed version `c6e581fc`. Mobile tap targets enlarged to ≥44px (`additional.css`). Categories CORS/403 noise no longer reproduces on live `/` or `/blog` (WordPress.com returns 200 with `access-control-allow-origin: https://medialternatives.com`), so no server-side refactor needed. Only external `audio.com/embed.js` block remains (third-party `X-Frame-Options: sameorigin`; cannot be fixed from our origin; alternative would require replacing the embed with a link to audio.com). Final mobile tap-target verification passed live at 375px on Worker version `8fd865cb-73dc-4ebb-95e8-2557a1020a53`.
2. **`medialternatives-a6n` (P1, blocked):** Investigate Vercel CPU overage when Vercel auth/telemetry is available.
3. **Failback (when Vercel restored):** delete Workers Routes `2d38c55884a443c3a6b678fd42a24e9e` (`medialternatives.com/*`) and `06f5022d9829401593b9adda44ed74b1` (`www.medialternatives.com/*`) — no DNS change required.

## Notes / Constraints

- `.documents` is a pre-existing modified submodule pointer; do not commit changes.
- `wrangler` is currently a transitive dependency of `@opennextjs/cloudflare`; deploy command: `OPEN_NEXT_DEPLOY=true node node_modules/.pnpm/wrangler@4.167.0_@types+node@20.19.42/node_modules/wrangler/bin/wrangler.js deploy --env-file /dev/null`.
- `opennextjs-cloudflare preview` fails locally during D1 cache population when `.env.local` contains invalid `CLOUDFLARE_API_TOKEN`; use `next start` for local visual checks.