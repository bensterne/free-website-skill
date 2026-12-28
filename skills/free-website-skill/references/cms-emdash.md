# EmDash CMS (optional): edit your site in the browser

EmDash is an optional add-on. If the user didn't ask for a browser dashboard, the default static site needs none of this.

**EmDash** is Cloudflare's open-source content management system for Astro. With it, the site has a browser admin panel at `/_emdash/admin/` where the owner can edit pages and posts, upload media, and publish changes — no code editor or GitHub needed.

How it runs on Cloudflare:

```
Browser admin panel (/_emdash/admin/)
  → Cloudflare Worker (the Astro site + EmDash)
      → D1 database (content, users, settings)
      → R2 bucket (uploaded media)
      → KV (sessions) + Images (resizing) + Cron (scheduled tasks)
```

## Cost and limits (checked December 2026)

For a typical personal site these free allowances are plenty — don't alarm the user with the numbers below; they're here for troubleshooting and edge cases.

EmDash is free to use and runs inside Cloudflare's **Workers Free** allowances — it is not the unlimited static setup:

- **Workers Free:** 100,000 requests/day, 10 ms CPU per request. Every page view and every admin action counts. Past 100k/day, Cloudflare returns error 1027 until the daily reset.
- **D1 Free:** 5 million rows read/day, 100,000 rows written/day, 5 GB storage total (10 databases).
- **R2 Free:** 10 GB-month storage, 1 million Class A (writes) and 10 million Class B (reads) per month. **R2 may ask for a payment method on file** before it activates — still $0 inside the free allowance. Never add a payment method yourself; tell the user if Cloudflare asks.
- **KV Free:** 100,000 reads/day, 1,000 writes/day, 1 GB.
- **Images Free:** 5,000 unique transformations/month (resized images beyond that fail or serve originals).
- **Cron:** the template runs every minute (`* * * * *`) = 1,440 invocations/day.
- **Sandboxed plugins** (marketplace/registry) need Dynamic Workers, which are **Workers Paid only ($5/month)**. Do not enable them: answer **No** to sandboxed plugins and keep `sandboxRunner`/`LOADER` out of the config.
- **Site import/export** requires Workers Paid too (free CPU is too low); don't offer it.
- If traffic grows past the free limits, the user can upgrade at $5/month — never do that without an explicit request.

Sources: <https://docs.emdashcms.com/deployment/cloudflare/> · <https://developers.cloudflare.com/workers/framework-guides/web-apps/emdash/> · <https://developers.cloudflare.com/workers/platform/pricing/> · <https://developers.cloudflare.com/d1/platform/pricing/> · <https://developers.cloudflare.com/r2/pricing/> · <https://developers.cloudflare.com/kv/platform/pricing/>

---

## Part A — Agent setup (when the user chose the EmDash CMS)

### 1. Scaffold the EmDash project

Use the official Cloudflare starter instead of the plain Astro minimal project. Pick the template closest to the site type:

| Site type | Template flag |
| --- | --- |
| Personal homepage | `--template cloudflare:starter` |
| Portfolio | `--template cloudflare:portfolio` |
| Blog / writing | `--template cloudflare:blog` |
| Small business / landing page | `--template cloudflare:marketing` |

- **Non-empty folder or empty folder:** `create-emdash` takes a project name (lowercase letters, numbers, hyphens — not a path), so always scaffold in an empty temp folder using the name `site` and merge into `$SITE` without overwriting the user's files:
  ```bash
  TMP="$(mktemp -d)"
  cd "$TMP"
  npm create emdash@latest -- site --template cloudflare:<template> --no-install --no-sandboxed-plugins --yes
  ```
  Check `npm create emdash@latest -- --help` if a flag differs. Check for collisions (`README.md`, `.gitignore`, `AGENTS.md`, `.env`, `package.json`, `cloudflare.config.ts`, `.claude`, `.agents`, `.cursor`, `.vscode`, `seed`, `src`) and ask before changing user files. Copy non-colliding files in (`cp -a "$TMP/site/." "$SITE/"` when safe), then `rm -rf "$TMP"`. Keeping `--no-sandboxed-plugins` guarantees the paid-only sandbox stays off; the template comments out `LOADER` in `cloudflare.config.ts`.
- The generated project includes `cloudflare.config.ts` (with D1/R2/cron/Durable Object bindings and `cf` in devDependencies), `src/worker.ts`, `seed/seed.json`, `npm run deploy` (`astro build && cf deploy --prebuilt`), and `.env`.
- The scaffolder writes a generated `EMDASH_ENCRYPTION_KEY` into `.env`. **Never commit `.env`**; make sure `.gitignore` includes `.env`/`.env.*`, and tell the user to keep a backup of that file somewhere safe (without it, encrypted plugin settings can't be recovered). Do not print the key to the user or chat.

### 2. Understand the scaffolded Cloudflare setup (don't replace it with static config)

- Latest templates use **`@astrojs/cloudflare` 15** with `cloudflare.config.ts` (Worker entrypoint at `src/worker.ts`, D1 `DB`, R2 `MEDIA`, optional co-editing Durable Object `EMDASH_ROOMS`, Cron Trigger, `cf` in devDependencies). Older/other templates use `wrangler.jsonc` with the same resources.
- **Never hand-write a static `cloudflare.config.ts`** (the assets-only one used for static sites) into an EmDash project; keep what the template generated. Check which config exists and follow it:
  - `cloudflare.config.ts` → build with `npm run build`, deploy with `npx cf deploy --prebuilt`.
  - `wrangler.jsonc` → deploy with the project's `npm run deploy` (or `npx wrangler deploy`; authenticate with `npx cf auth login` or `npx wrangler login` as the template expects).
- Keep sandboxed plugins off: `sandboxRunner` should not be passed, and keep the `LOADER` / `worker_loaders` binding commented out or removed. It is paid-only.
- Keep the Cron Trigger and the `scheduled` handler exported by `src/worker.ts`; otherwise scheduled posts and maintenance stop working.

### 3. Customize content and design

- EmDash pages query content from the CMS (for example `getEmDashCollection("posts")` from `emdash`) rather than reading Markdown files from `src/content/posts/`. Customize the content model in `seed/seed.json` (or the seed path in `package.json#emdash.seed`) **before the first deploy**, and replace the template's demo copy/branding with the user's.
- Apply the site's design direction and inspiration to the templates' layouts, styles, and pages (Phase 2/5 of `SKILL.md`); no generative-AI visuals rule still applies.
- The first deploy applies the initial seed/schema on the first request; later content lives in D1 and is edited in EmDash. Changing the schema of an already-deployed site is an advanced step (see EmDash "Evolving a deployed site") — avoid it unless asked.
- Keep EmDash's admin routes (`/_emdash/...`) working; don't add catch-all route rules that swallow them.

### 4. Deploy, secure, and verify

1. Authenticate: `npx cf auth login` (user completes sign-in in browser — never show commands or jargon to them; see `SKILL.md` Phase 7 message rules).
2. `npm run build`, then deploy using the command for the project's config (above). First deploy provisions the named D1 database and R2 bucket. If Cloudflare asks for a payment method for R2, stop and tell the user they need to add one in their Cloudflare dashboard themselves (no charge within the free allowance).
3. **Order with a custom domain:** EmDash passkeys are tied to the hostname where setup runs. If the user is buying a custom domain, connect it **before** completing the EmDash setup wizard (or set `EMDASH_SITE_URL` to the final domain before setup). If no domain, use the `https://<worker>.<subdomain>.workers.dev` address. See `SKILL.md` Phase 8 for domain steps.
4. Open `https://<final-address>/_emdash/admin/` and guide the user through the setup wizard:
   - Site title + tagline; choose sample content or empty site.
   - Enter admin email/name; create a **passkey** when the browser prompts (this is the admin login; it's tied to this browser/device + hostname).
   - **First person to finish the wizard becomes the administrator** — have the owner do it immediately after deploy so nobody else can claim it.
5. Verify:
   - The public site loads and reflects the content (edit something in the admin and publish it; reload the public page).
   - Upload a test image in the admin and confirm it displays via EmDash media.
   - Confirm the admin is reachable and the user can sign in again on their device.
   - EmDash sites start in **staging** (hidden from search engines). When the user is ready, use EmDash's go-live setting in the admin/SEO settings to let search engines index it.
6. Leave a short `EDITING.md` in the site folder:
   - Admin URL (`https://<address>/_emdash/admin/`) and that login uses the passkey they created.
   - How to edit a page or post: open admin → Pages or Posts → edit → **Save** → **Publish changes**.
   - How to add an image: Pages/Posts editor → media/image → upload.
   - Where the `.env`/encryption key backup lives (not in the repo) and not to share it.
   - What costs money later (Workers Paid $5/month only if they outgrow free limits or want sandboxed plugins).

---

## Part B — User setup checklist (walk them through, one step at a time)

### 1. Finish first-time setup

1. Open the admin link the agent gives you: `https://<your-site>/_emdash/admin/`.
2. Enter your site title and tagline; choose whether to start from sample content or an empty site.
3. Enter your email and name, then create a **passkey** when your browser/device prompts. This becomes your login — use the same device/browser or add another passkey later.
4. You're now the administrator; open the dashboard.

### 2. Edit and publish

- **Posts/Pages** → pick an item → edit → **Save** → **Publish changes** (saved changes aren't public until you publish).
- Add images with the editor's media/image controls; they're stored in your site's media library.
- Schedule a post by setting its publish date/time in the future (scheduled publishing runs automatically once deployed).
- Make the site visible to search engines when ready (the go-live setting; new sites start hidden to search engines).

### 3. Troubleshooting

| Symptom | Fix |
| --- | --- |
| Admin page won't load | Confirm the site URL is live and the path is exactly `/_emdash/admin/` (or your custom domain + `/_emdash/admin/`). |
| Passkey prompt doesn't work or you're on a new domain | Passkeys are tied to the address where they were created. Sign in on the original address, or add a new passkey from the admin account settings; don't move to a custom domain without setting up on it (or setting `EMDASH_SITE_URL` first). |
| Changes saved but not visible publicly | Click **Publish changes** — saving alone keeps the previous public version. |
| Images missing or broken after moving | Media lives in R2; make sure the project still has the `MEDIA` R2 binding and, if a custom domain was added, redeploy. |
| Site errors or shows "rate limited" | The free plan allows 100,000 Worker requests/day and limited D1/KV/Images usage. Wait for the daily reset or ask the site owner about Workers Paid ($5/month). |
| Admin asks for payment method / R2 error | R2 storage needs a payment method on file in the user's Cloudflare dashboard (free allowance still $0). The user adds it themselves. |
| Need to change content structure (new collections/fields) | That's a schema change on a deployed site; ask the agent — it's an advanced EmDash change, not a quick admin toggle. |
| Forgot whether `.env` is backed up | Ask the owner to confirm they saved `EMDASH_ENCRYPTION_KEY` somewhere safe outside the project; never commit `.env`. |
