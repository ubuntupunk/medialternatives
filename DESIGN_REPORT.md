# Web Design Review Report — medialternatives.com

**Date:** 2026-12-23  
**Site:** https://medialternatives.com/ (Cloudflare Workers, `medialternatives-failover`)  
**Branch / commits:** `recovery` — `cda6db63`, `69a22267`, `f502f6e9`  
**Deployed Worker version:** `6fe32eb5-b653-48a6-9875-edbeec54a414`

## Scope

Visual/design review of the live site using the `web-design-reviewer` skill workflow, followed by safe source fixes, rebuild, and live deploy.

**Pages reviewed:** `/`, `/blog`, `/about`, `/handbook`  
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
| P1 | `/about` returns HTTP 500 | Live `/about` returned 500 with empty body/title. | `frontend-app/src/app/about/page.tsx` reads `src/content/about.md` via `fs.readFile` at request time; file not available in Worker bundle. | Open (`medialternatives-rds`) |
| P2 | Font CSS variables not resolving from `:root` | Next font variables were attached to `<body>`, but `:root` defined `--font-body`/`--font-heading`; body/`h2` fell back to Times New Roman. | `frontend-app/src/app/layout.tsx`, `frontend-app/src/app/globals.css` | Fixed |
| P2 | Dead navbar CSS module / `nav-link undefined` | Module rules targeted hashed/global Bootstrap classes incorrectly; links rendered `class="nav-link undefined"` and inherited blue link color instead of intended black Revalia nav style. | `frontend-app/src/components/Header/Navbar.tsx`, `frontend-app/src/styles/components/navbar.module.css` | Fixed |
| P2 | Low-contrast "Read Full Story" button | `#00e7ff` on `#04AA6D` = 1.99:1 contrast (WCAG AA fail); tap target ~28px tall on mobile. | `frontend-app/src/components/Posts/PostCard.tsx`, legacy style in `additional.css` | Not changed (user decision) |
| P2 | Corrupted handbook cover image | `/images/handbook-cover.jpg` returns 200 but browser decodes `naturalWidth: 0`; file begins with UTF-8 replacement bytes, not a valid JPEG. | `frontend-app/public/images/handbook-cover.jpg` | Open (`medialternatives-sn3`) |
| P2 | Console/network noise | `/_vercel/speed-insights/script.js` 404 (Vercel-only component on Cloudflare); `audio.com` embed blocked by `X-Frame-Options: sameorigin`; client-side WordPress categories fetch blocked by CORS/403 in browser; misc 403/404 resource errors. | `frontend-app/src/app/layout.tsx`, handbook embed, sidebar category widgets | Partially fixed (`medialternatives-sn3` remains) |
| P3 | Duplicate head tags | `<meta name="viewport">` and `<link rel="manifest">` appeared twice (Next metadata + manual tags). | `frontend-app/src/app/layout.tsx` | Fixed |
| P3 | Tag/visited-link contrast | Visited link `#B800FF` on `#e3e3e3` = 3.65:1; several tag-cloud chips fail AA (e.g. `#5CB85C` 2.48:1, `#FF8C00` 2.33:1, `#00CED1` 1.95:1). | `frontend-app/src/styles/additional.css` | Not changed (user decision) |

## Fixes Applied

### Source changes (deployed)

- `frontend-app/src/styles/additional.css`
  - Changed `h1.site-title` from fixed `40px` to `clamp(26px, 8vw, 40px)` and added `overflow-wrap: break-word`.
- `frontend-app/src/app/layout.tsx`
  - Moved Next font variable classes to `<html>` so `:root` CSS custom properties resolve.
  - Removed duplicate manual viewport/manifest/PWA head tags (kept non-duplicated theme/MS meta).
  - Removed Vercel `<SpeedInsights />` import/render (not valid on Cloudflare Worker host).
- `frontend-app/src/components/Header/Navbar.tsx`
  - Removed nonexistent `styles.navLink` usage (eliminated `class="nav-link undefined"`).
- `frontend-app/src/styles/components/navbar.module.css`
  - Rewrote module selectors to target Bootstrap globals via `:global(...)` so the intended navbar styling applies.
- `frontend-app/open-next.config.ts`
  - Updated stale comment from "temporary Vercel failover" to "current Cloudflare Workers host".

### Documentation / tracking

- Updated `README.md`, `FALLOVER.md`, `TASK.md`, `.continue-here.md` for Cloudflare-as-current-host status and the design review outcome.
- Filed beads issues:
  - `medialternatives-rds` (P1): Fix `/about` 500 on Cloudflare Workers (bundled markdown read).
  - `medialternatives-sn3` (P2): Resolve remaining web design review findings.

## Verification

### Automated checks

- `pnpm type-check` — pass
- `pnpm lint` — pass
- `pnpm build:cloudflare` — pass
- `pnpm test` — **not clean (pre-existing, unrelated):** 5 failed suites / 15 failed tests / 36 passed (`AdSenseWidget.test.tsx`, `utils/__tests__/helpers.test.ts`, `api/__tests__/generate-image.test.ts`, `ImageGenerator/__tests__/ImageGenerator.test.tsx`, `dashboard/image-generator/__tests__/page.test.tsx`).

### Local render verification (`next start`, Playwright)

- Mobile (375px): `scrollWidth === innerWidth === 375`; title right edge 347px (was 437px); title width 318px.
- Desktop (1280px): title right edge 852px, width 425px.
- Computed styles: body `Copse`; `h2` `Quattrocento`; nav links `Revalia`, `rgb(0,0,0)`, class `nav-link`.
- Head: `viewport` meta count 1, manifest link count 1, no `speed-insights` script.

### Live verification (after deploy)

- Worker deployed: `medialternatives-failover` version `6fe32eb5-b653-48a6-9875-edbeec54a414`.
- Routes/pages: `/` 200, `/blog` 200, `/handbook` 200.
- Mobile/desktop Playwright checks on live site: no horizontal overflow; title/body/heading/nav styles correct; single viewport/manifest; no SpeedInsights.
- Security controls unchanged: unauthenticated `POST /api/revalidate` → 401; authenticated `POST /api/revalidate` → 200; `GPTBot` UA → 403.

## Decision

- **Legacy palette kept (user decision):** the original green/cyan button and multi-colored tag-cloud/visited-link colors remain unchanged despite WCAG AA contrast failures, to preserve the original Blaskan visual identity.

## Remaining Work

1. **`medialternatives-rds` (P1):** Fix `/about` 500. Move `about.md` content into a Worker-safe bundle/import or render from a build-time/static source/WordPress page.
2. **`medialternatives-sn3` (P2):** Replace corrupted `public/images/handbook-cover.jpg`; move sidebar category fetch server-side to remove browser CORS/403 noise; address `audio.com` iframe/X-Frame-Options block; improve mobile tap-target sizes where practical.
3. **`medialternatives-a6n` (P1, blocked):** Investigate Vercel CPU overage when Vercel auth/telemetry is available.
4. **Failback (when Vercel restored):** delete Workers Routes `2d38c55884a443c3a6b678fd42a24e9e` (`medialternatives.com/*`) and `06f5022d9829401593b9adda44ed74b1` (`www.medialternatives.com/*`) — no DNS change.

## Notes / Constraints

- Do not commit `.documents` (pre-existing modified submodule pointer).
- `wrangler` is currently a transitive dependency of `@opennextjs/cloudflare`; direct deploy command used: `OPEN_NEXT_DEPLOY=true node node_modules/.pnpm/wrangler@4.167.0_@types+node@20.19.42/node_modules/wrangler/bin/wrangler.js deploy --env-file /dev/null`.
- `opennextjs-cloudflare preview` may fail locally during D1 cache population when `.env.local` contains an invalid `CLOUDFLARE_API_TOKEN`; use `next start` for local visual checks.
- Pre-existing test failures and existing Vercel-specific avatar/storage code paths were not modified by this design review.
