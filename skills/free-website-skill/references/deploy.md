# Deploying to Cloudflare Workers and troubleshooting

This skill deploys one of two kinds of Astro site to Cloudflare Workers:

- **Static site (default):** an assets-only Worker. Static asset requests are free and unlimited; see `limits.md`.
- **EmDash CMS site (optional):** a full-stack Worker with D1 (content), R2 (media), KV (sessions), Images, and a Cron Trigger. It runs server-side on the Workers free plan (100,000 requests/day, 10 ms CPU per request) and admin actions count as requests. See `limits.md` and `cms-emdash.md`.

## Requirements

- Node.js **22.23.4 or newer** (the current LTS; Astro 7 and EmDash need 22.23.4+, `cf` needs 22.19+; Bun is not supported). Check with `node -v`. Install from <https://nodejs.org>.
- `cf` is in beta — commands and config can change. If a flag or behavior differs from this guide, check `npx cf --help` or <https://developers.cloudflare.com/cf/>.
- A free Cloudflare account: <https://dash.cloudflare.com/sign-up>. Static sites need no credit card; EmDash uses R2, which may require a payment method on file (still $0 within the free allowance — the user adds it themselves if asked).
- For static sites: the `cf` CLI as a project dev dependency (`npm install -D cf`) and the assets-only `cloudflare.config.ts` below.
- For EmDash sites: use the template's Cloudflare configuration and Worker entrypoint (see the EmDash section below); do **not** replace it with the static config.

## Project configuration

`cloudflare.config.ts` in the project root:

```ts
import { defineConfig } from 'cf/config';

export default defineConfig({
  worker: {
    name: 'my-site', // must be lowercase letters, digits, hyphens; match the Worker name in Cloudflare
    compatibilityDate: '2026-12-21', // date the project was set up
    assets: {
      notFoundHandling: '404-page', // serve dist/404.html for unknown paths
    },
  },
});
```

- `package.json` must have `"type": "module"`.
- Omit `entrypoint` — this is an assets-only Worker (no server code). `cf` detects Astro and runs the Astro build itself; there is no `assets.directory` field in `cloudflare.config.ts`.
- Do not also create `wrangler.jsonc`/`wrangler.toml` for a new project. If an older tutorial or a copied project left a Wrangler config, pick one tool: either run `cf migrate` per Cloudflare docs or stay on Wrangler — never mix them in one project.
- `.gitignore` should include `.cloudflare/`, `dist/`, `.astro/`, `node_modules/`.

Useful commands (all via `npx` so nothing needs a global install):

| Command | What it does |
| --- | --- |
| `npx cf dev` | Runs the Astro dev server with Cloudflare's tooling |
| `npm run dev` | Plain Astro dev server (usually <http://localhost:4321>) |
| `npm run build` | Builds to `dist/` |
| `npx cf build` | Builds the Cloudflare "Build Output" into `.cloudflare/output/v1/` |
| `npx cf deploy` | Builds and deploys a new Worker version |
| `npx cf deploy ./dist` | Deploys an already-built static folder directly (assets-only) |
| `npx cf deploy --prebuilt` | Deploys existing Build Output without rebuilding (used in CI) |

## EmDash projects (optional CMS)

If the user chose EmDash, the project was created from the official EmDash Cloudflare template (`npm create emdash@latest`), which already includes the Astro Cloudflare adapter, a Worker entrypoint (`src/worker.ts`), D1/R2/KV/Images bindings, the Cron Trigger, and `/_emdash/admin/` routes.

- **Keep the template's configuration.** Current templates use `@astrojs/cloudflare` 15 with `cloudflare.config.ts` (and `cf` in devDependencies); older ones use `wrangler.jsonc`. Never replace it with the static assets-only `cloudflare.config.ts` example above, and don't add a second config type.
- **Keep sandboxed plugins off.** Don't pass `sandboxRunner`, don't uncomment `LOADER`/`worker_loaders` — Dynamic Workers are Workers Paid only ($5/month). The site works fully on the free plan without them.
- **Keep the Cron Trigger and the `scheduled` handler** exported from `src/worker.ts`; scheduled publishing and background maintenance depend on both.
- **Secrets:** the scaffolder writes a generated key into `.env`; never commit `.env`, and tell the user to back up that value somewhere safe outside the repo. If they later use encrypted plugin settings in production, upload it as a Worker secret (`npx cf workers secrets update EMDASH_ENCRYPTION_KEY` on `cf` projects, or `npx wrangler secret put EMDASH_ENCRYPTION_KEY` on wrangler projects).
- **Build and deploy:** `npm run build`, then `npx cf deploy --prebuilt` on `cloudflare.config.ts` projects (the template's `npm run deploy` runs `astro build && cf deploy --prebuilt`), or `npm run deploy` / `npx wrangler deploy` on older `wrangler.jsonc` projects. Authenticate with `npx cf auth login` (or `npx wrangler login` for wrangler-only projects). The first deploy provisions the named D1 database and R2 bucket. If Cloudflare asks for a payment method for R2, stop — the user adds it in their dashboard themselves.
- **First-run setup:** the first request applies EmDash's schema/seed. Open `https://<address>/_emdash/admin/` and have the owner complete the setup wizard immediately — the first person to finish becomes the administrator. Login uses a passkey tied to the hostname. If the user is buying a custom domain, connect it **before** the setup wizard (or set `EMDASH_SITE_URL` to the final domain before setup) so the passkey works on the final address. New EmDash sites start in staging (hidden from search engines); use EmDash's go-live setting once ready.
- **Free-tier limits:** 100k Worker requests/day, 10 ms CPU; D1 5M reads/day, 100k writes/day, 5 GB; R2 10 GB-month, 1M Class A, 10M Class B; KV 100k reads/day, 1k writes/day; Images 5,000 transforms/month; Cron every minute uses 1,440 requests/day. Site import/export needs Workers Paid. Full details: `cms-emdash.md` and `limits.md`.
- **More:** <https://docs.emdashcms.com/deployment/cloudflare/> · <https://developers.cloudflare.com/workers/framework-guides/web-apps/emdash/>

## First deploy (static sites)

1. Sign in (opens a browser window with a link and one-time code; the user approves it themselves):
   ```bash
   npx cf auth login
   npx cf auth whoami
   ```
   - On SSH/remote: `npx cf auth login --no-browser` prints the link.
   - Sign in again later with `--force`.
   - If multiple accounts exist and `cf` asks, have the user pick theirs. (Set `accountId` in `cloudflare.config.ts` only if needed.)
2. Deploy:
   ```bash
   npx cf deploy
   ```
   This builds the project, uploads a new Worker version, and deploys it. The first run creates the Worker and returns its `workers.dev` URL. Capture the URL from the output (or from the dashboard under **Workers & Pages**).
3. Verify: open the URL in the browser and fetch it from the shell. Check `/`, a couple of pages, an image, and the 404 page. Ask the user to check on their phone.
4. Save the URL in `SITE.md`, set `site` in the Astro config (`astro.config.mjs`/`.ts`), then rebuild/redeploy so canonical URLs and social cards are correct.
5. Free plan only — there is no billing to set up for the static site.

## Custom domain

See `domains.md` for buying and nameserver steps. Dashboard path for adding the domain to the Worker:

**Cloudflare dashboard → Workers & Pages → (the site's Worker) → Settings → Domains & Routes → Add → Custom domain**

- Add both the apex (`example.com`) and `www.example.com` for simplicity, or pick one and redirect the other.
- Wait until the domain shows active (certificate issued). For static sites, update `site` in the Astro config, redeploy, and check `https://example.com` and `https://www.example.com`.
- For EmDash sites, the domain must be an active Cloudflare zone in the same account; add it to the Worker (dashboard, or `worker.domains` in `cloudflare.config.ts` on `cf` projects) and deploy. Connect the domain **before** the EmDash setup wizard so the admin passkey is created on the final address (or set `EMDASH_SITE_URL` to the final domain before setup).

## Optional: auto-deploy with GitHub + Workers Builds (static sites)

Free plan includes 3,000 build minutes/month. A static site rebuilds on every push to the production branch. (For EmDash, Workers Builds would also need every D1/R2/KV binding and secret configured — use EmDash's docs if you set that up.)

1. Put the project in a GitHub repo (private or public both work):
   - User creates a GitHub account at <https://github.com> if needed.
   - If `git` is available: `git init -b main`, check `git config user.name`/`user.email` (ask the user if unset), `git add -A`, `git commit -m "Initial site"`, then create a repo on GitHub and follow its push instructions (or `gh repo create` if the GitHub CLI is installed and authenticated).
   - If git isn't installed, the GitHub Desktop route is friendlier for beginners.
   - Make sure `.gitignore` is committed and no `.env`/secrets/tokens are staged.
2. In Cloudflare dashboard: **Workers & Pages → (the Worker) → Settings → Builds → Connect**, choose GitHub, authorize, select the repo and the production branch (`main`).
3. Build settings (from Astro's Cloudflare guide):
   - Root directory: `/` (or the folder containing the site, if the repo has more than the site)
   - Build command: `npx cf build`
   - Deploy command: `npx cf deploy --prebuilt`
4. Save and deploy. Then push a small change and confirm a new build runs and the live site updates.
5. The Worker `name` in `cloudflare.config.ts` **must match** the Worker name in the Cloudflare dashboard or the build fails with a name mismatch.

Limits: 3,000 build minutes/month, 1 concurrent build, 20-minute timeout on the free plan.

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| `cf: command not found` | Use `npx cf ...` (the project has `cf` as a dev dependency). Don't install globally unless needed. |
| `cf` complains about Node version / config won't load | Node is too old. Install Node 22.23.4+ (current LTS), reopen the terminal/OpenCode, retry. Check `node -v`. `cloudflare.config.ts` also needs `"type": "module"` in `package.json`. |
| `cf` says it can't find/parse config or imports fail | Run commands from the project root where `cloudflare.config.ts` lives. Ensure `npm install` has been run. |
| Login doesn't stick / wrong account | `npx cf auth whoami`, then `npx cf auth login --force`. On remote sessions use `--no-browser`. Multiple accounts: select the right one when prompted or set `accountId` in config. |
| `cf deploy` build fails | Reproduce with `npm run build` locally and read the first error. For static sites, common causes are broken imports or invalid content; for EmDash, check the Cloudflare/Astro config and bindings from the template. Fix locally, rebuild, redeploy. |
| Deploy works but custom domain stuck "pending" | Zone must be Active (nameservers changed at registrar), ICANN verification email confirmed, then wait a few minutes. Check Cloudflare's DNS/SSL status in the dashboard. |
| Worker name mismatch on Workers Builds | Align `worker.name` in `cloudflare.config.ts` with the dashboard Worker name (or rename/recreate), then push again. |
| 404 page missing / refresh shows wrong content (static) | Create `src/pages/404.astro` (Astro emits `404.html`) and keep `assets.notFoundHandling: '404-page'` in `cloudflare.config.ts`. |
| Site stale after an edit | Static: local edits need `npx cf deploy` unless GitHub auto-deploy is set up. EmDash: make sure the edit was published in the admin (**Publish changes**) and the site is not in staging where relevant; check Workers Cache/settings if caching was enabled. |
| `R2` / payment method error on first EmDash deploy | R2 may require a payment method on file in the user's Cloudflare dashboard (free allowance still $0). The user adds it themselves; never enter card details. |
| EmDash site hits errors / stops responding | Check the free-tier caps in `limits.md` (100k Worker requests/day, 10 ms CPU, D1/KV/Images limits). Wait for the daily reset or discuss Workers Paid with the owner; never upgrade automatically. |
| EmDash admin unreachable / login fails | Use the exact URL `https://<site>/_emdash/admin/`; passkeys only work on the hostname where they were created (set up on the final domain, or set `EMDASH_SITE_URL` before setup). See `cms-emdash.md`. |
| EmDash scheduled post didn't publish | The Cron Trigger and `worker.scheduled` handler must both be present and deployed; Cloudflare can take up to 15 minutes to start a new/changed cron. |
| A server API or dynamic route doesn't work (static site) | A static assets-only Worker has no server code. EmDash adds a server Worker (100k requests/day free); for custom APIs, explain the tradeoff instead of quietly adding server code. |
| Want to preview without deploying | `npm run dev` or `npx cf dev`; test production output with `npm run build && npx astro preview`. EmDash: `npm run dev` and open `/_emdash/admin/` locally. |
| Old Wrangler files exist | Pick one tool per project: keep `cloudflare.config.ts` with `cf`, or keep `wrangler.jsonc` with Wrangler — never mix them. Never paste the static `cloudflare.config.ts` into an EmDash project. |

Official references:

- EmDash docs: <https://docs.emdashcms.com/> · Cloudflare guide: <https://developers.cloudflare.com/workers/framework-guides/web-apps/emdash/>
- Cloudflare CLI getting started: <https://developers.cloudflare.com/cf/get-started/>
- Develop, build, deploy with `cf`: <https://developers.cloudflare.com/cf/projects/>
- Static assets billing & limitations: <https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/>
- Workers Builds: <https://developers.cloudflare.com/workers/ci-cd/builds/> and limits: <https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/>
- Astro's Cloudflare deploy guide: <https://docs.astro.build/en/guides/deploy/cloudflare/>
