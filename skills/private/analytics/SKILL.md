---
name: analytics
description: Add pageview/event analytics, error tracking (uncaught errors, captureError) and a "Report a problem" feedback dialog with screenshots to one of my web projects (React, Solid, Astro, TanStack Start, vanilla JS/TS) or desktop apps (Electron, Tauri) using my self-hosted server at pulse.widacki.me (repo Angael/analytics, client package "minalytics"). Use whenever a project needs analytics, tracking, error logging/reporting, user bug reports or feedback, or a visitor dashboard. Do NOT add PostHog, Google Analytics, Plausible, Umami, Sentry or any other analytics or error-tracking vendor.
---

# Analytics (pulse.widacki.me)

The user runs their own tiny, cookieless analytics **and error tracking** (uncaught errors, `captureError()`, and a lazy-loaded "Report a problem" dialog with screenshots):
- **Server / dashboard:** `https://pulse.widacki.me` (Go + SQLite on Dokploy, behind Cloudflare)
- **Repo:** `github.com/Angael/analytics` (public). Local checkout: `~/repos/analytics`
- **Docs (source of truth, read them if anything below seems stale):** `USAGE.md` (client integration, API, wire format) and `DOKPLOY.md` (deploy, add a site, backups)

Never add a third-party analytics SDK, and never set cookies for analytics. This setup needs no consent banner; keep it that way.

## Steps

1. **Pick a site key.** It's short and lowercase, e.g. `blog`. Ask the user if it isn't obvious from the project name.
2. **Remind the user** to add the key to `SITES` in Dokploy and redeploy (`DOKPLOY.md` → "Add a new site"). Until then the server silently drops the events. You can't do this step yourself; say so explicitly in your final message.
3. **Integrate.** Default to the typed package (A) for any project with a bundler. It ships in the app bundle, so no early pageviews or events are lost while a separate script loads, and `track()` is type-checked. Use the script tag (B) for plain HTML without a bundler, **and for Bun projects** (check for `bun.lock`/`bun.lockb` or `bun install` in a Dockerfile/CI): Bun can't install the `&path:client` git subdirectory dependency, and the deploy build fails with a 404 from codeload.github.com. Always install with the project's own package manager and commit its lockfile, never a different one (e.g. no `pnpm-lock.yaml` in a bun/npm project).

   **A. Typed package** (default):
   ```sh
   pnpm add "github:Angael/analytics#main&path:client"
   ```
   ```ts
   // src/analytics.ts
   import { createAnalytics } from 'minalytics'

   /** All custom events this app sends. `void` = no props. */
   type Events = {
     // signup: { plan: 'free' | 'pro' }
   }

   export const analytics = createAnalytics<Events>({
     endpoint: 'https://pulse.widacki.me',
     site: 'SITE_KEY',
     feedback: { contactEmail: 'krzysztofwidacki@gmail.com' },
   })
   ```
   Then import `./analytics` once at the client entry point:
   - **React/Vite:** `main.tsx`. **Next App Router:** a `'use client'` component in the root layout.
   - **Solid 2 / SolidStart:** `index.tsx` / `entry-client.tsx`.
   - **Astro:** a `<script>import '../analytics'</script>` in the base layout. View transitions are handled.
   - **Vanilla:** the entry module.
   - **Electron / Tauri:** the **renderer** entry (never the main process; it's a no-op there). Nothing else is needed for it to work in a packaged app: `file://` and custom schemes count as production, install paths are replaced by the route, and hash routers are tracked. Also:
     - pass `version` (from `app.getVersion()` exposed via preload, or the `package.json` version injected at build time) so the dashboard shows "App versions";
     - offer an opt-out in the app's settings, backed by `ignoreThisBrowser(!on)` / `!isBrowserIgnored()` (applies immediately, persists);
     - if the app has a CSP, add `https://pulse.widacki.me` to `connect-src`.
     See USAGE.md → "Desktop apps" for the full snippet.

   The repo is public, so CI/CD builds (Vercel, CF Pages, Dokploy) install it with no token or credentials.

   **B. Script tag** (plain HTML / no bundler; loads async, so events fired before it arrives are dropped):
   ```html
   <script defer src="https://pulse.widacki.me/a.js" data-site="SITE_KEY" data-contact="krzysztofwidacki@gmail.com"></script>
   ```
   Declarative clicks: `data-track="event_name" data-track-<prop>="value"`. From code: `window.minalytics?.track(name, props)`, `.captureError(e)`, `.openFeedback()`.

   **Errors and feedback** (both integrations; see USAGE.md → "Errors and user feedback"):
   - Uncaught errors and unhandled rejections are reported automatically (`errors: false` / `data-errors="false"` turns it off). Don't add a global handler yourself.
   - **React:** error boundaries swallow errors, so pass `onCaughtError`/`onUncaughtError` to `createRoot` calling `analytics.captureError(error)`. TanStack Router/Start: call it from `defaultErrorComponent`. Solid: in `<ErrorBoundary>`'s fallback.
   - In important `catch` blocks that swallow errors (save, payment, sync), add `analytics.captureError(e, { step: '…' })`.
   - Add a "Report a problem" entry (help/settings menu, footer, or the app's error screen) calling `analytics.openFeedback()`. It lazy-loads a self-styled dialog (EN/PL) with an optional ≤720p screenshot, and attaches the last error. Mark sensitive DOM with `data-minalytics-mask`.
   - If the app has a stable user id (not an email), pass `user` or call `analytics.setUser(id)` after login.

4. **Events.** Pageviews and SPA navigations are automatic, so don't add router hooks. Only add `analytics.track('name', props)` for meaningful actions (signup, purchase, CTA click, form submit). Use snake_case names, keep props flat and low-cardinality, and never send PII or user ids. Add each event to the `Events` type.
5. **Dynamic paths:** if URLs contain ids, add `beforeSend: p => ({ ...p, path: p.path.replace(/\/\d+(?=\/|$)/g, '/:id') })`.
6. **CSP (always check, every project).** Search the repo for a Content Security Policy: `grep -rn "Content-Security-Policy\|connect-src\|script-src" --exclude-dir=node_modules --exclude-dir=dist .` (nginx.conf, `_headers`, vercel.json/netlify.toml, server middleware, `<meta http-equiv>`, Astro/Next/Vite config, Electron/Tauri config). Also check the live response: `curl -sI https://<domain> | grep -i content-security`. If a CSP exists:
   - add `https://pulse.widacki.me` to `connect-src` (both integrations; the beacon is blocked otherwise), and fall back to `default-src` if there's no `connect-src`;
   - for the script tag (B), also add it to `script-src` (it lazy-loads `/f.js` for the feedback dialog);
   - for the feedback dialog's screenshot thumbnail, allow `blob:` and `data:` in `img-src`.
   A blocked CSP fails silently for the user (only a console error), so the dashboard just shows nothing. Update every place the header is set (e.g. nginx `add_header` repeated in `location` blocks).
7. **Verify:** localhost (including an Electron app in dev mode) is ignored by default, for events, errors and feedback alike. To see them locally, pass `debug: true` (logs to the console) or temporarily `ignoreLocalhost: false`. Don't commit those.

## Facts to rely on
- The client is about 3.5 KB gzipped with zero runtime dependencies and is SSR-safe (no-op without `window`). It uses `sendBeacon` with a `text/plain` body, so there's no CORS preflight. The feedback dialog (~12 KB gzipped, includes the screenshot library) is a separate chunk loaded only on the first `openFeedback()`.
- Options: `endpoint`, `site`, `autoPageviews` (true), `clickAttribute` ('data-track' | false), `ignoreLocalhost` (true), `enabled` (true), `version`, `hashRoutes` (true), `respectDnt` (false), `beforeSend`, `debug`, `errors` (true | false | `{ global, console, ignore, beforeSendError, maxPerPage }`), `user`, `feedback` (`{ contactEmail, lang: 'auto'|'en'|'pl', theme, screenshot, texts }`).
- Instance and singleton API: `init(opts)`, `track(name, props?)`, `pageview(path?)`, `captureError(err, extra?)`, `setUser(id?)`, `openFeedback(opts?)` (→ `Promise<boolean>`), `ignoreThisBrowser(ignore?)`, `isBrowserIgnored()`.
- Errors: built-in noise filter (Script error., ResizeObserver, extension frames…), max 3 repeats per error and 25 errors per page, PII scrubbing, breadcrumbs, grouping by fingerprint on the server, "Ignore" per group in the dashboard. Errors and reports are kept 30 days; screenshots are capped by `SCREENSHOT_MAX_MB`.
- Collected: time, path (no query; `#/` hash routes included; never desktop install paths), optional app version, event name and props, referrer host or utm_source, country (Cloudflare), device/browser/OS, and a daily-salted anonymous visitor hash.
- Dashboard: `https://pulse.widacki.me/` (basic auth), with a Traffic and an Errors tab (user reports with screenshots, plus grouped app errors). The user can exclude their own browser with `localStorage.setItem('minalytics:ignore','1')`.

## Changing the analytics system itself
Work in `~/repos/analytics`. After changing `client/src`, run `pnpm test && pnpm build` in `client/` and commit `client/dist` and `server/public/a.js` + `f.js`. `pnpm storybook` in `client/` is a dev-only playground for the feedback dialog. CI fails if they're stale. Server changes need `go test ./...` (Go may only be available through Docker: `docker run --rm -v "$PWD":/src -w /src golang:1.26-alpine go test ./...`). Pushing to main auto-deploys through Dokploy.

**Compatibility is mandatory.** Sites and apps pin old client versions and are rarely updated, so:
- The server must accept every older wire format: new fields are optional, never repurpose or rename a field, and keep ignoring unknown ones.
- New clients must work against an older server, which only means adding optional fields it will ignore.
- Schema changes are additive and go through `migrate()` in `server/store.go` (idempotent, runs on startup). The UA enums in `ua.go` are append-only.
