# Cloudflare Workers Hosting / Failover Plan — medialternatives.com

**Status**: Active — site currently served by Cloudflare Workers Routes on Workers Free (kept for now due to performance; reversible). CPU hardening deployed; failback procedure ready.  
**Owner**: Dev Team  
**Created**: 2026-11-24  
**Tracking**: `medialternatives-8vv` (hosting/failover), `medialternatives-a6n` (Vercel CPU root cause)

---

## 1. Incident summary

Vercel reports:

> Total CPU time of Vercel functions running on Fluid for medialternatives: 6h 20m, 93.7% of the free-tier 4-hour limit.

Production is currently returning:

```text
HTTP/2 402
x-vercel-error: DEPLOYMENT_DISABLED
Payment required

DEPLOYMENT_DISABLED
cpt1::...
```

Confirmed on `/`, `/wp-login.php`, `/xmlrpc.php`, `/sitemap.xml`, and `/api/robots`.

This is an active outage. Code fixes alone will not restore service until Vercel billing/deployment is re-enabled.

---

## 2. Evidence collected

### Cloudflare account and DNS

- Account: `Ubuntupunk@gmail.com's Account`
- Account ID: `17f6081fecc2e14456c47f0628cf17f5`
- Zone: `medialternatives.com`
- Zone ID: `13d78476de4fb4c3dfa307b6ec9760c4`
- Nameservers: `curt.ns.cloudflare.com`, `ulla.ns.cloudflare.com`
- Existing proxied origin:
  - `medialternatives.com` → `A 216.198.79.1`, proxied, comment `vercel verify`
  - `www.medialternatives.com` → CNAME to apex, proxied
- Cloudflare Pages projects: none found
- Existing unrelated Workers: `chat-gpt-muddy-union-9f27`, `mcp-server-chart`, `startup-connect`
- Cloudflare MCP: connected via OAuth for reads; classic token verification still returns `401 / 1000 Invalid API Token`
- Wrangler OAuth login: successful as `ubuntupunk@gmail.com` for Worker deploys/tails; its REST scopes are `zone:read` only, so it cannot edit rulesets and must not be copied into `CLOUDFLARE_API_TOKEN`

### WordPress.com API

- 1,292 posts (`x-wp-total: 1292`)
- `GET /posts?per_page=100&_embed=true`: 1,295,607 bytes in 14.7s

### Likely CPU drivers on Vercel

Hypothesis, not yet proven because Vercel CLI is unauthenticated here:

- `next.config.ts` rewrite `/:slug` → `/post/:slug` makes any single-segment path eligible for a WordPress lookup before a 404.
- `src/middleware.ts` matches nearly every path except auth/static/image assets.
- ISR revalidation is frequent: 300s on home/blog/category, 600s on posts.
- `_embed: true` is globally enabled and returns very large payloads.
- Bot probes hit `/wp-login.php`, `/xmlrpc.php`, `/sitemap.xml`, and `/api/*`.

---

## 3. Decision

Use **Cloudflare Workers with the OpenNext Cloudflare adapter**, routed by **Workers Routes** in front of the existing proxied Vercel origin.

Rejected alternatives:

- **Custom Domain** — makes the Worker the origin and manages DNS/certificates; rollback requires DNS/origin change.
- **Cloudflare Pages** — no Pages project exists; Cloudflare now recommends Workers for full-stack Next.js.
- **DNS failover** — slower, more error-prone, and unnecessary because the zone is already proxied.

Workers Routes run before the existing proxied origin and can be removed instantly to return traffic to Vercel.

---

## 4. Target architecture

```text
Visitor
   │
   ▼
Cloudflare edge
   │
   ├─ Route: medialternatives.com/*       ─┐
   └─ Route: www.medialternatives.com/*   ─┤
                                             ▼
                               medialternatives-failover Worker
                                             │
                                             ├─ public content served from Worker
                                             └─ unsupported paths:
                                                fetch(request) → Vercel origin
   │
   └─ routes removed ───────────────────────► Vercel origin again
```

No DNS records, nameservers, or Vercel domain settings were changed.

---

## 5. Plan limits and cost

| Item | Workers Free | Workers Paid |
|---|---:|---:|
| Requests | 100,000/day | No daily request cap |
| CPU per HTTP request | 10 ms | 30s default, configurable up to 5 min |
| Base price | $0 | $5/month |
| Notes | Likely too tight for SSR/ISR + bots | Recommended for this failover |

Workers CPU time excludes network wait. WordPress.com fetch latency does not count as CPU, but JSON parsing, RSC rendering, and Middleware execution do.

**Decision recorded**: use **Workers Free** for the failover. Accepted risk: 100,000 requests/day and 10 ms CPU/request. Monitor request volume and CPU closely; upgrade to Workers Paid if limits are approached.

---

## 6. Implementation checklist

### 6.1 Prepare repository

In `frontend-app/`:

- [x] `pnpm add @opennextjs/cloudflare@latest` — installed `1.20.18`
- [x] `pnpm add -D wrangler@latest` — installed `4.167.0`
- [x] Add `wrangler.toml`:
  - `name = "medialternatives-failover"`
  - `main = ".open-next/worker.js"`
  - `upload_source_maps = true`
  - `compatibility_date = "2026-11-24"`
  - `compatibility_flags = ["nodejs_compat"]`
  - `[assets] directory = ".open-next/assets"`, `binding = "ASSETS"`
  - `[observability] enabled = true`
- [x] Add `open-next.config.ts` using `defineCloudflareConfig()`
- [x] Add scripts:
  - `build:cloudflare`: builds with unoptimized images and prepares asset exclusions/redirects
  - `preview`: `pnpm build:cloudflare && opennextjs-cloudflare preview`
  - `deploy`: `pnpm build:cloudflare && opennextjs-cloudflare deploy`
  - `cf-typegen`: `wrangler types --env-interface CloudflareEnv cloudflare-env.d.ts`
- [x] Allowed `esbuild` and `workerd` builds in `pnpm-workspace.yaml`

### 6.2 Port Vercel-only behavior

- [x] Move `vercel.json` rewrites into `next.config.ts`:
  - `/robots.txt` → `/api/robots`
  - `/sitemap.xml` → `/api/sitemap`
  - `/feed.xml` → `/api/feed`
- [x] Recreate security headers in `next.config.ts` and `public/_headers`:
  - `X-Frame-Options: DENY`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: origin-when-cross-origin`
  - immutable cache header for `/_next/static/*`
- [x] Confirmed `src/middleware.ts` remains Edge-compatible (only imports `next/server`)
- [x] Configured image handling:
  - temporary fallback: `NEXT_IMAGE_UNOPTIMIZED=true` for Cloudflare builds
  - Cloudflare Images binding left as a future option
- [x] Worker secrets/build vars taken from `.env.local` without committing values
- [x] Avoided the invalid `CLOUDFLARE_API_TOKEN` from `.env.local` with `--env-file /dev/null`; Wrangler then uses its own OAuth config and refresh token

### 6.3 Configure ISR caching

The app uses time-based revalidation and has an on-demand revalidation API.

Configured for failover:

- [x] R2 incremental cache binding: `NEXT_INC_CACHE_R2_BUCKET` → `medialternatives-failover-cache`
- [x] Durable Object queue: `NEXT_CACHE_DO_QUEUE`, class `DOQueueHandler`
- [x] D1 tag cache: `NEXT_TAG_CACHE_D1` → `medialternatives-failover-tags` (`7ac09614-7163-4116-8c0c-46bacf765624`)
- [x] Self-reference service binding: `WORKER_SELF_REFERENCE`
- [x] Migration for SQLite Durable Object classes
- [x] R2 public dev URL enabled for oversized PDFs:
  - `https://pub-2b74eecbeae64a8492463f9cf7a95392.r2.dev`
- [x] Three oversized PDFs uploaded to R2 and excluded from Worker assets with 302 redirects

Avoided Workers KV as the primary incremental cache because it is eventually consistent.

### 6.4 Deploy without production cutover

- [x] Authenticated Wrangler via OAuth device login
- [x] Created R2 bucket / D1 database
- [x] Ran OpenNext Cloudflare build
- [x] Populated remote R2 cache: 59 entries
- [x] Created D1 tag cache table
- [x] Deployed Worker
- [x] Confirmed Worker is live at:
  - `https://medialternatives-failover.ubuntupunk.workers.dev`
  - Current Version ID: `4d7bf8bf-dfe0-44b7-a26e-c2b2ca1bf4c6`

Deploy command used (Wrangler OAuth credentials stay in `~/.config/.wrangler/config/default.toml`):

```bash
cd frontend-app
pnpm exec wrangler deploy --env-file /dev/null
```

`--env-file /dev/null` is required so the invalid `CLOUDFLARE_API_TOKEN` in `.env.local` is ignored. Do not copy the OAuth token into `CLOUDFLARE_API_TOKEN`; that bypasses refresh and causes `503 / 10001` on several Cloudflare API endpoints.

`workers.dev` validation passed. Production Workers Routes were added only after explicit user approval on 2026-11-24.

---

## 7. Validation checklist

Validated against `https://medialternatives-failover.ubuntupunk.workers.dev` on 2026-11-24:

| Check | Result | Notes |
|---|---|---|
| `/` | ✅ 200 | 145,875 bytes, 1.63s first request |
| `/post/<slug>` | ✅ 200 | 82,320 bytes, 0.81s |
| `/<clean-slug>` | ✅ 200 | 82,900 bytes, 0.24s; rewrite works and cache hit is faster |
| `/blog` | ✅ 200 | 146,393 bytes, 1.62s |
| `/page/2` | ✅ 200 | 68,063 bytes, 2.56s |
| `/category/activism` | ✅ 200 | 157,688 bytes, 2.05s |
| `/tag/feesmustfall` | ✅ 200 | 96,041 bytes, 1.63s |
| `/robots.txt` | ✅ 200 | rewrite works |
| `/sitemap.xml` | ✅ 200 | rewrite works |
| `/feed.xml` | ✅ 200 | rewrite works |
| `_next/static/*` | ✅ 200 | `cache-control: public,max-age=31536000,immutable` |
| Security headers | ✅ present | `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` |
| Featured images | ✅ present | home HTML includes WordPress.com image URLs; no `/_next/image` paths |
| Oversized PDF redirects | ✅ 302 | all three PDFs redirect to public R2 URLs |
| R2 PDF objects | ✅ 200 | `application/pdf`; responses are large and slow to download over the public dev URL |
| Unknown paths | ✅ 404 | no accidental catch-all pass-through |
| Bot probes | ✅ 404 | `/wp-login.php`, `/xmlrpc.php` return 404 |
| Vercel outage header | ✅ absent | no `x-vercel-error` on Worker responses |

### Production validation after cutover

Validated on 2026-11-24 on both apex and `www`:

| Check | Result | Notes |
|---|---|---|
| Apex and `www` routes active | ✅ | Both patterns listed on zone `13d78476de4fb4c3dfa307b6ec9760c4` |
| `/` | ✅ 200 | `server: cloudflare`, no `x-vercel-error` |
| `/blog` | ✅ 200 | apex and `www` |
| Clean post URL | ✅ 200 | apex and `www` |
| `/robots.txt`, `/sitemap.xml`, `/feed.xml` | ✅ 200 | rewrites work in production |
| Security headers | ✅ present | `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` |
| Oversized PDF redirect | ✅ 302 | redirects to public R2 URL |
| `/wp-login.php` | ✅ 404 | no Vercel outage response |

Post-cutover findings (2026-11-26):

- [x] Workers CPU-limit failures identified: 1,633 `Worker exceeded CPU time limit.` events, ~10,900 invocations over 10 ms CPU (avg 73 ms, max 951 ms), 551 HTTP 503s (`medialternatives-56k`)
- [x] Worker HTML caching verified after enabling Workers Cache: `cf-cache-status: MISS` then `HIT`, plus `x-opennext-cache: HIT`
- [x] Legacy WordPress probes short-circuited: `/wp-login.php` and `/xmlrpc.php` return 404 without rendering Next.js
- [x] Workers Free request volume after hardening: 17,199 Worker invocations from `2026-11-26T16:00Z` to `2026-11-27T15:17Z` — well under 100,000/day
- [x] Post-hardening CPU/error trend: GraphQL analytics show 0 `exceededResources` errors across those 17,199 invocations; the last CPU-limit error was in the `2026-11-26T15:00Z` hour
- [ ] Full 300s/600s ISR revalidation cycle
- [x] Durable Object queue behavior on on-demand revalidation: live tail captured `purgeCacheByTags`, `revalidate`, and a scheduled revalidation RPC with no exceptions
- [ ] WordPress.com request volume under real traffic (edge `cf-cache-status: HIT` is confirmed, but a hit-rate percentage was not measured)

Deployment emitted a non-fatal Wrangler warning that `DOQueueHandler` was not found as an exported Durable Object class. The generated `.open-next/worker.js` does export it, and the Worker deployed and served requests successfully. Monitor revalidation; if queue errors appear, fix the generated export/bundling before relying on on-demand revalidation.

---

## 8. Cutover procedure

Completed on 2026-11-24 after validation and explicit user approval.

1. Audited existing Workers Routes on `medialternatives.com` — none existed.
2. Added route:
   - pattern: `medialternatives.com/*`
   - worker: `medialternatives-failover`
   - zone: `medialternatives.com`
   - route ID: `2d38c55884a443c3a6b678fd42a24e9e`
3. Added route:
   - pattern: `www.medialternatives.com/*`
   - worker: `medialternatives-failover`
   - zone: `medialternatives.com`
   - route ID: `06f5022d9829401593b9adda44ed74b1`
4. Verify:
   - `curl -I https://medialternatives.com/`
   - `curl -I https://www.medialternatives.com/`
   - no `x-vercel-error: DEPLOYMENT_DISABLED`
   - Worker logs show requests
5. Monitor Cloudflare CPU, request volume, cache hit rate, R2 operations, and WordPress.com API calls.

Hardening after cutover is documented in section 8a. Remaining optional work:

- Cloudflare rate limiting for `/api/*` if abuse appears (WAF blocks for bot UAs and legacy WordPress paths are already live)
- longer ISR intervals if revalidation churn remains high after cache interception is verified under live traffic

---

## 8a. Workers Free CPU hardening (2026-11-26)

The failover stayed on Workers Free. No Paid upgrade was made.

### Root causes

- Cached ISR/SSG pages were still being rendered by the Worker on many hits.
- Time-based revalidation produced repeated DO queue work; 105 revalidation failures were observed.
- Zone CDN cache rules do not cache Worker-generated responses. Before `cache.enabled = true`, responses had no `cf-cache-status` and every request invoked the Worker.
- Bots and legacy WordPress probes generated expensive 404 renders.

### Changes

- `open-next.config.ts`:
  - `withRegionalCache(r2IncrementalCache, { mode: 'long-lived' })`
  - `queueCache(doQueue, { regionalCacheTtlSec: 30 })`
  - `purgeCache({ type: 'durableObject' })`
  - `enableCacheInterception: true`
- `wrangler.toml`:
  - `[cache] enabled = true`
  - `NEXT_CACHE_DO_PURGE` binding for `BucketCachePurge`
  - migration `v2`
- `src/middleware.ts`:
  - cheap 404 for `/wp-login.php`, `/xmlrpc.php`, `/wp-admin/`, `/wp-content/`, `/wp-includes/`
  - cheap 403 for high-volume scraper/AI-crawler UAs (deployed 2026-11-27)
- Worker secret `CACHE_PURGE_API_TOKEN` and `CACHE_PURGE_ZONE_ID` were set with a token that only has Cache Purge permission. The token value is not stored in the repository.

### Verified

- Deployed cache-hardened version: `a3cb274b-671a-45d3-a04a-e4186e25da4c`
- Deployed bot-UA short-circuit version: `65910e4d-9af6-4927-92ce-b918dcb89a8b` (2026-11-27)
- `/` → `200`, `x-opennext-cache: HIT`
- `cf-cache-status: MISS` on first request, then `HIT`
- `/wp-login.php`, `/xmlrpc.php`, `/wp-admin/`, `/wp-content/`, `/wp-includes/` → `403` at the Cloudflare WAF edge (previously `404` from Worker middleware)
- `PetalBot`, `MJ12bot`, `meta-webindexer`, `pixellm-research-pilot`, `HeadlessChrome`, `GPTBot`, `ClaudeBot`, `Amazonbot` → `403`; normal browser UA → `200`
- Live tail of 7 forced-uncached requests: all `ok`, avg CPU 67.4 ms, p50 34 ms, max 233 ms; repeated fixed URLs are edge-cached and do not invoke the Worker
- Live tail during 10 WAF-blocked requests recorded zero Worker invocations; the single cache-busting normal request invoked the Worker once and returned `ok` at 16 ms CPU
- Cloudflare GraphQL analytics: 17,199 Worker invocations and 0 CPU-limit errors from `2026-11-26T16:00Z` to `2026-11-27T15:17Z`; last `exceededResources` hour was `2026-11-26T15:00Z`
- On-demand revalidation: `POST /api/revalidate` returned `200`, and the live tail captured `purgeCacheByTags`, a scheduled revalidation, and `rpcMethod: revalidate` with all invocations `ok`
- Set Worker secret `REVALIDATE_SECRET` (value stored outside the repo at `/home/ubuntupunk/.config/medialternatives/revalidate-secret`); unauthenticated POST now returns `401`, authenticated POST returns `200`
- `pnpm type-check` and `pnpm lint` passed; `pnpm build:cloudflare` succeeded

### WAF edge protection (2026-11-27)

Created via Cloudflare MCP ruleset tools in phase `http_request_firewall_custom`:

- Ruleset ID: `ab1fdaf4374e4665af5d69b3e174a978`
- Rule `682dbd3db1a449b395d8862a46d56ae6`: block scraper/AI-crawler UAs (case-insensitive substring match)
- Rule `3cf210e601e54bda9c62a710b726482c`: block legacy WordPress paths (`/wp-login.php`, `/xmlrpc.php`, `/wp-admin/`, `/wp-content/`, `/wp-includes/`)
- Deleted redundant zone cache rule `e39615356e0b492c97034e8002f51e2e` from ruleset `e5c625c248844bf6be54046d360bb507`; the pre-existing `Cache Everything [Template]` rule was left untouched.

### WAF edge protection extension (2026-12-24)

Cloudflare notice: "Your Workers hit the free tier CPU time limit at least 1,000+ times in the past 24 hours." Observability telemetry showed this was **not** caused by the December 23 design/markdown deploys:

- All ~3,000 sampled `Worker exceeded CPU time limit.` events in the prior 7 days occurred in a single burst on **2026-12-22 13:51–14:26 UTC** on old Worker version `ee352132-59f4-4306-bb00-c4fe9fa8012e` (mixed post/tag pages and legacy WP config probes).
- Zero CPU-limit errors in the 24h window 2026-12-23 04:44 → 2026-12-24 04:44 UTC, and zero on versions `6fe32eb5`, `baa19c5c`, `c6e581fc`.
- The notice's rolling 24h window most likely ended near 2026-12-23 14:00 UTC, capturing the tail of the Dec 22 burst.

Added two rules to ruleset `ab1fdaf4374e4665af5d69b3e174a978` (now version 3):

- Rule `38b9ff8b385e4dab86e4d79078b1c5b7`: block config/exploit probe paths before the Worker (`%2e` encoded-dot evasion, `phpinfo`, `docker-compose`, `docker-cloud`, `/.env`, `/var/task/`, `/s3/`, `/tool/view/`, `/.git/`, `/cgi-bin/`, `/actuator/`, `/.aws/`, `/wp-`, `xmlrpc.php`).
- Rule `902b688d6490454c95712931cb1cf80a`: block additional aggressive SEO/scraper UAs (`serankingbacklinksbot`, `epochal-search`, `semrushbot`, `ahrefsbot`, `bytespider`, `dotbot`, `python-requests`, `scrapy`). Major search engines (e.g. Baiduspider) are intentionally not blocked.

Verified live: normal `/` and `/about` return 200; `/wp-comments-post.php`, `/tool/view/phpinfo%2eview%2ephp`, `/var/task/docker-compose%2eyaml`, and `SERankingBacklinksBot` return 403 at the edge.

Also fixed `/legal-archive` and `/legal-archive-timeline` `readFileSync` 500s by bundling their markdown via the existing webpack `asset/source` rule (commit `4f6610f3`), removing the last remaining `fs.readFileSync` page renders (only `src/app/api/adsense/auth/token-storage.ts` still uses `fs.readFile`, for local AdSense token storage).

Deployed Worker version `ee815311-d56f-453e-8229-83a9e055e753` and verified live: `/legal-archive` (200, 152 KB, full archive content), `/legal-archive-timeline` (200, 235 KB, timeline content), `/`, `/about`, `/support`, `/republish`, `/case`, `/environment`, `/handbook` all 200. Telemetry for the 6h window before this deploy showed 500s only on `/legal-archive` (5), `/legal-archive-timeline` (3), and dashboard API probes (`/api/analytics`, `/api/auth/*`, `/api/social/facebook/post`); zero CPU-limit errors in the 24h window ending 2026-12-24 04:44 UTC.

Final mobile tap-target CSS deployed as Worker version `8fd865cb-73dc-4ebb-95e8-2557a1020a53` (verified at 375px: read-more 130×44, share buttons 44×44, navbar toggler 56×44, tag chips 48px tall, search submit ≥44px, legacy colors unchanged, no horizontal overflow). Note: root disk reached 100% during this deploy; cleared regenerable `frontend-app/.next/cache` and `.wrangler/tmp` (~1 GB) before retrying successfully.

### Monitoring status

- `medialternatives-56k` and `medialternatives-23n` are closed: the post-hardening analytics window shows zero CPU-limit errors, and on-demand revalidation was observed end-to-end with no exceptions.
- Forced-uncached requests still show high raw CPU in telemetry, but repeated URLs are served from Workers Cache without invoking the Worker, and WAF-blocked traffic invokes no Worker at all. Continue periodic monitoring; a longer trend is not required to keep the failover stable.

---

## 9. Rollback to Vercel

When Vercel is available again:

1. Delete or disable both Workers Routes.
2. Traffic returns automatically to the proxied Vercel A/CNAME records.
3. Confirm:
   - `curl -I https://medialternatives.com/`
   - Vercel deployment serves the site
4. Keep the Worker deployed but idle for future failovers.
5. Close `medialternatives-8vv`.

No DNS edit, TTL wait, certificate change, or Vercel domain reconfiguration is required.

### Quick Worker troubleshooting recipes

```bash
just cf-tail             # live logs as JSON
just cf-tail-errors      # only failed invocations
just cf-deployments      # deployment history
just cf-versions         # version history
just cf-deploy-debug     # redeploy with Wrangler debug logging
```

Each recipe runs from `frontend-app/` and passes `--env-file /dev/null` so the invalid `.env.local` token is ignored.

---

## 10. Known blockers and follow-ups

- Vercel CLI is unauthenticated; no route-level CPU telemetry available. Tracked in `medialternatives-a6n`.
- Workers Free is active by user decision; 100,000 requests/day and 10 ms CPU/request limits are accepted and must be monitored.
- `.windsurfconfig` referenced by project docs does not exist in the repo root.
- Local Node is `v24.10.0`; project target is `22.x.x`. The Cloudflare build still passed.
- Existing `.documents` submodule is modified from prior work and must be left untouched.
- Cloudflare MCP `user_tokens_verify` returns `401 / 1000 Invalid API Token`, but the MCP ruleset tools work with the session's configured scopes and were used for the WAF changes. Wrangler OAuth works for Worker deploys/tails but its REST token only has `zone:read`; do not use it for ruleset API calls.
- `.env.local` contains an invalid `CLOUDFLARE_API_TOKEN`; always use `--env-file /dev/null`. Do not copy the OAuth token into `CLOUDFLARE_API_TOKEN` because that bypasses refresh and causes API auth failures.
- Wrangler emits a non-fatal `DOQueueHandler`/`BucketCachePurge` export warning; generated worker exports both classes. Runtime on-demand revalidation was verified, so this is informational only.
- `REVALIDATE_SECRET` is set as a Worker secret; its value is kept outside the repo at `/home/ubuntupunk/.config/medialternatives/revalidate-secret`. Rotate with `wrangler secret put REVALIDATE_SECRET`.

---

## 11. Change log

- 2026-11-24 — Created plan, verified Cloudflare zone/DNS/Workers/Pages state, opened tracking issues.
- 2026-11-24 — Added OpenNext/Wrangler config, ported Vercel rewrites/headers, configured R2/D1/DO caching, excluded oversized PDFs, and deployed Worker.
- 2026-11-24 — Validated all core routes, rewrites, security headers, static assets, PDF redirects, and clean URLs on `workers.dev`. No production routes or DNS changed.
- 2026-11-24 — After explicit approval and Workers Free selection, added both production Workers Routes and verified apex/www traffic is served by the Worker with no Vercel outage response.
- 2026-11-24 — Added reusable `just` recipes for Wrangler log tails, deployment history, version history, and debug deploys.
- 2026-11-26 — Diagnosed Workers Free CPU-limit notices: uncached Worker HTML, ISR revalidation failures, and bot/legacy traffic.
- 2026-11-26 — Deployed OpenNext cache interception, regional cache, queue dedupe, DO purge binding, and Workers Cache; verified `cf-cache-status` and `x-opennext-cache` hits.
- 2026-11-26 — Added legacy-path and scraper-UA middleware short-circuits; legacy 404s went live and WAF rules were blocked (`medialternatives-esx`).
- 2026-11-27 — Wrangler OAuth access restored; deployed bot-UA middleware as version `65910e4d-9af6-4927-92ce-b918dcb89a8b` and verified 403/200/404 behavior plus live CPU telemetry.
- 2026-11-27 — Created Cloudflare WAF custom ruleset `ab1fdaf4374e4665af5d69b3e174a978` for scraper UAs and legacy WordPress paths; verified edge blocks with zero Worker invocations. Deleted redundant zone cache rule `e39615356e0b492c97034e8002f51e2e`.
- 2026-11-27 — Verified post-hardening analytics (17,199 invocations, 0 CPU-limit errors) and end-to-end on-demand revalidation; closed `medialternatives-56k` and `medialternatives-23n`.
- 2026-11-27 — Set `REVALIDATE_SECRET` Worker secret to protect `/api/revalidate`; unauthenticated POST is now `401`, authenticated POST is `200`.
