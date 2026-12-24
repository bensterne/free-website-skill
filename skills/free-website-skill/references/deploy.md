# Deploying to Cloudflare Workers and troubleshooting

The site is a static Astro build served as a Workers static-assets project via Cloudflare's
`cf` CLI. Static asset requests are free and unlimited; see `limits.md`.

## Requirements

- Node.js **22.23.4 or newer** (the current LTS; Astro 7 needs 22.23.4+, `cf` needs 22.19+; Bun is not supported). Check with `node -v`. Install from <https://nodejs.org>.
- `cf` is in beta — commands and config can change. If a flag or behavior differs from this guide, check `npx cf --help` or <https://developers.cloudflare.com/cf/>.
- A free Cloudflare account: <https://dash.cloudflare.com/sign-up> (no credit card needed).
- The `cf` CLI as a project dev dependency (`npm install -D cf`) and a `cloudflare.config.ts`.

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

## First deploy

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
5. Free plan only — there is no billing to set up.

## Custom domain

See `domains.md` for buying and nameserver steps. Dashboard path for adding the domain to the Worker:

**Cloudflare dashboard → Workers & Pages → (the site's Worker) → Settings → Domains & Routes → Add → Custom domain**

- Add both the apex (`example.com`) and `www.example.com` for simplicity, or pick one and redirect the other.
- Wait until the domain shows active (certificate issued). Then update `site` in the Astro config, redeploy, and check `https://example.com` and `https://www.example.com`.

## Optional: auto-deploy with GitHub + Workers Builds

Free plan includes 3,000 build minutes/month. The site rebuilds on every push to the production branch.

1. Put the project in a GitHub repo (private or public both work):
   - User creates a GitHub account at <https://github.com> if needed.
   - If `git` is available: `git init -b main`, check `git config user.name`/`user.email` (ask the user if unset), `git add -A`, `git commit -m "Initial site"`, then create a repo on GitHub and follow its push instructions (or `gh repo create` if the GitHub CLI is installed and authenticated).
   - If git isn't installed, the GitHub Desktop route is friendlier for beginners (see `cms-obsidian.md`).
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
| `cf deploy` build fails | Reproduce with `npm run build` locally and read the first error. Common causes after Obsidian edits: missing/invalid frontmatter (quote values containing `:`, use valid dates), missing required fields, wrong image paths. Fix locally, rebuild, redeploy. |
| Deploy works but custom domain stuck "pending" | Zone must be Active (nameservers changed at registrar), ICANN verification email confirmed, then wait a few minutes. Check Cloudflare's DNS/SSL status in the dashboard. |
| Worker name mismatch on Workers Builds | Align `worker.name` in `cloudflare.config.ts` with the dashboard Worker name (or rename/recreate), then push again. |
| 404 page missing / refresh shows wrong content | Create `src/pages/404.astro` (Astro emits `404.html`) and keep `assets.notFoundHandling: '404-page'` in `cloudflare.config.ts`. |
| Site stale after an edit | Local edits need `npx cf deploy` unless GitHub auto-deploy is set up. With auto-deploy, check the latest build in the dashboard's **Deployments** / build history. |
| A server API or dynamic route doesn't work | This setup is static on purpose (free, unlimited requests). Dynamic code invokes the Worker (100k requests/day free) and needs a proper Worker entrypoint/import. Explain the tradeoff; don't quietly add server code. |
| Want to preview without deploying | `npm run dev` or `npx cf dev`; test production output with `npm run build && npx astro preview`. |
| Old Wrangler files exist | Don't mix Wrangler and `cf` in one project. Either migrate (`cf migrate` docs) or keep using Wrangler for that project. |

Official references:

- Cloudflare CLI getting started: <https://developers.cloudflare.com/cf/get-started/>
- Develop, build, deploy with `cf`: <https://developers.cloudflare.com/cf/projects/>
- Static assets billing & limitations: <https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/>
- Workers Builds: <https://developers.cloudflare.com/workers/ci-cd/builds/> and limits: <https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/>
- Astro's Cloudflare deploy guide: <https://docs.astro.build/en/guides/deploy/cloudflare/>
