---
name: dokploy
description: How the user hosts apps on their Dokploy server and how to write lean Dockerfiles for it. Use when creating or changing a Dockerfile, deploying or hosting an app, adding a domain or env vars, or telling the user what to set in the Dokploy UI.
---

# Dokploy hosting

## The setup

- About 99% of the user's apps run on one self-hosted **Dokploy** server (Hetzner, **8 GB RAM** shared by every service and database). Every service must be **lean**: small image, low idle memory, no sidecars you can avoid.
- Domain **`widacki.me`** has a wildcard DNS record pointing at Dokploy, so any `<name>.widacki.me` works without touching DNS. Only the domain has to be added in Dokploy. The exception is Cloudflare R2 CDN hostnames, which stay on Cloudflare.
- Most apps are SPAs served by Nginx, TanStack Start or Astro (static or Node). This skill is not about frameworks: it covers Docker images and Dokploy settings only.
- Dokploy builds images itself from GitHub on push. Don't add GitHub Actions for building or deploying unless asked.

## Lean images

- Use multi-stage builds: build in a full image, then copy only the output into a minimal runtime image.
- Runtime base by kind of app:
  - Static SPA / static Astro: `nginx:<ver>-alpine` (or `nginxinc/nginx-unprivileged:alpine`) serving the built files.
  - Node server (SSR): `node:<ver>-alpine` (or `-slim`) with production dependencies only.
  - Compiled binary: `gcr.io/distroless/static-debian12:nonroot` or `scratch`, plus CA certificates when it makes HTTPS calls.
- Pin major versions (`node:24-alpine`). Never use `latest`.
- Copy lockfiles and install dependencies before copying the source, so the dependency layer is cached.
- Always add a `.dockerignore` (`node_modules`, `.git`, `dist`, tests, `.env*`, local data). A missing one makes the context huge and slow.
- Run as a non-root user where the base image allows it.
- `EXPOSE` the real port and read it from `PORT` with a sensible default.
- SPA on Nginx: add `try_files $uri /index.html`, gzip, long cache headers for hashed assets and `no-cache` for `index.html`.
- Persistent data goes in a declared directory (e.g. `/data`) that the user mounts as a volume, never in the image. Create it in the image owned by the runtime user, so a fresh named volume is writable.
- Secrets come from env vars at runtime. Never bake them into the image. Build-time public values (e.g. `VITE_*`) need build args (see below).
- Check the image size (`docker build` + `docker images`) when Docker is available, and report it.

## Dokploy: what each input does

### Provider (GitHub)

- **Github Account / Repository / Branch:** what to build. Usually `main`.
- **Build Path:** the folder inside the repo that Dokploy treats as the build root. Use `/` for a repo with one app.
  - In a monorepo, keep Build Path `/` and set the Dockerfile and context paths below to the app's subfolder. Setting Build Path to the subfolder has produced an empty build context.
- **Trigger Type:** `On Push` redeploys on every push to the branch. Use `Tag` for release-only deploys.
- **Watch Paths:** globs that limit which pushes trigger a deploy (e.g. `apps/web/**`). Always set them in monorepos so unrelated changes don't rebuild the service.
- **Enable Submodules:** only if the repo uses git submodules.

### Build Type

- **Dockerfile:** the default choice, since images stay lean and predictable.
  - Railpack, Nixpacks, Buildpacks and Static are auto-builders. They are heavier and less predictable, so avoid them unless asked.
- **Docker File:** path to the Dockerfile, relative to the Build Path (e.g. `apps/web/Dockerfile`). Empty means `Dockerfile`.
- **Docker Context Path:** the folder sent to Docker as the build context; `COPY` paths are relative to it.
  - Usually the app's folder (`apps/web`), or `.` when the Dockerfile needs files from the whole repo, like a pnpm workspace.
  - A "file not found" error on the first `COPY` (context of a few bytes) means this path is wrong.
- **Docker Build Stage:** target a named stage of a multi-stage Dockerfile. Leave empty to build the last stage.

### Other tabs

- **Environment:** runtime env vars, one `KEY=value` per line. Changing them needs a redeploy.
  - **Build-time args:** values a frontend bundles at build time (e.g. `VITE_API_URL`) must be build args.
  - In the Dockerfile, declare them as `ARG` and pass them to the build step as `ENV`.
- **Domains:** host `<name>.widacki.me`, path `/`, **container port** = the port the app listens on, HTTPS on with Let's Encrypt. No DNS change is needed thanks to the wildcard.
- **Volumes / Mounts:** a named volume with the mount path the app writes to (e.g. `/data`). Without it, data is lost on every redeploy.
- **Advanced → Resources:** set a memory limit for heavy services so one service can't starve the 8 GB box.
- **Databases:** create them as separate Dokploy database services and pass the internal connection URL from that service's page through Environment. Don't expose database ports publicly.
- **Deploy** rebuilds and restarts. **Logs** and **Deployments** show build and runtime output for debugging.

## Telling the user what to change

After creating or changing anything that affects hosting (Dockerfile, ports, env vars, data paths, domains, new service), finish with a short **"In Dokploy"** checklist. List only what to set or change, with exact values per tab:

```
In Dokploy (<app name>):
- Provider: Build Path `/`, Watch Paths `apps/web/**`
- Build Type: Dockerfile, Docker File `apps/web/Dockerfile`, Context `apps/web`
- Environment: add `API_URL=https://api.widacki.me` (and any secret, as a placeholder the user fills in)
- Domains: `web.widacki.me` → port 80, HTTPS
- Volumes: named volume → `/data`
Then Deploy. Check: https://web.widacki.me/healthz shows ok
```

- Say which settings are new or changed compared with before, and that unchanged settings stay as they are.
- Name any secret the user must get from elsewhere (OAuth clients, API keys) and where to get it.
- Give one quick way to verify the deploy (a URL to open, or what the logs should show).
