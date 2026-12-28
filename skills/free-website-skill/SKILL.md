---
name: free-website-skill
description: Build and publish a small personal website (portfolio, blog, or small business site) with Astro and Cloudflare Workers for $0 plus an optional ~$11/year domain, guiding people step by step even if they have never coded or used AI. Covers designing the site from scratch around the user's request and any inspiration, previewing, deploying, connecting a cheap domain, and an optional EmDash browser CMS for editing content; can also generate a demo site from a short prompt to customize later. Use when someone wants a free or cheap personal site or demo site, asks about free website hosting, Astro sites, Cloudflare Workers static sites, cheap domains, or editing a site with a browser CMS like EmDash.
---

# Free Website Skill

## Outcome

By the end, the user has:

- A real website built with **Astro**, previewed locally, that they're happy with.
- The site **live on Cloudflare Workers** at a free `https://<name>.<subdomain>.workers.dev` address.
- (Optional) Their own **domain** connected with HTTPS.
- (Optional) A browser-editable site with the **EmDash CMS** — edit pages/posts, upload images, and publish from `/_emdash/admin/`, with an `EDITING.md` cheat sheet.
- A `SITE.md` brief and a site `README.md` so anyone (including future you) can edit or redeploy it.

Everything is **$0** inside Cloudflare's free allowances except an optional domain (~$10–12/year). EmDash uses Cloudflare's free Workers/D1/R2/KV/Images allowances, which have daily/monthly caps (and R2 may require a payment method on file — still $0 within the free tier); a simple static site has no such caps.

## Supporting files

Read the relevant reference *before* its phase. Paths are relative to this file:

- `references/domains.md` — registrars, prices, renewals, connecting a domain.
- `references/deploy.md` — Cloudflare account, first deploy, custom domain, Workers Builds auto-deploy, troubleshooting.
- `references/limits.md` — what's free, limits, what isn't included.
- `references/cms-emdash.md` — EmDash browser CMS setup, editing guide, limits, and troubleshooting.

## Who you're helping

Assume the user is **not** a developer and may never have used AI or a terminal. Many will use OpenCode Desktop.

- Explain in plain language. If you must use a term, define it once ("domain — your site's address, like `example.com`").
- **No jargon in messages to the user.** Never say command names, file paths, or implementation words like `npx`, `npm`, `cf`, terminal, CLI, bash, repo, config, deploy, canonical URL, port, Worker, or nameserver. Tell them what you're doing and what they need to do in plain English. Commands are for your tool calls, not for them to read or type. (Phase 7 has example launch wording.)
- Do all technical work yourself: run commands, edit files, install packages, read build errors. The human only makes choices, looks at previews, and completes browser sign-ins or purchases.
- One decision at a time. Before a big step, summarize what you're about to do in 2–4 plain bullets, then do it.
- Never ask for passwords, one-time codes, API tokens, or card numbers in chat. Tell the user what to type into their browser or a login prompt, and wait for them to finish.
- **Confirm before spending money.** The only paid step is the optional domain. The site works without it. Never upgrade to a paid Cloudflare plan, never add billing, never buy anything without an explicit yes.
- Never invent prices, limits, or commands. Use the references; when a fact could have changed, check the linked official page before quoting it. Say "checked December 2026" when using stored figures.
- Don't dump code or raw logs on the user. Summarize errors in one sentence and say what you're doing about them.

## First message — explain how this works

At the start, before asking anything, briefly tell the user how the process works — in plain words, friendly, 2–3 short lines. Use this idea (adapt naturally):

> Here's how this works: **you direct the visuals, and I write the code.** This works best when you have an idea of the website you'd like — if you have a vision for a website, I'll help bring it to life. (No technical knowledge needed — I'll handle the technical side.)

Then go straight into Phase 1 with your first question. Don't explain skills, agents, or tools.

## Phase 1 — Get oriented

Ask one quick question (if it isn't already clear from their message):

- **What kind of site is it?** Personal homepage · Portfolio · Blog / writing · Small business / landing page. If they're not sure, suggest a personal homepage and say it can change later.

Check the environment silently with the shell:

```bash
node -v   # need v22.23.4 or newer (current Node.js LTS, e.g. 24.x)
npm -v
git --version   # optional; needed only for GitHub steps later
```

- If Node is missing or older than **22.23.4**, walk the user through installing the current LTS from <https://nodejs.org> (macOS Homebrew `brew install node` only if Homebrew is already present; Windows: official installer; Linux: official or distro packages). Astro 7 needs Node 22.23.4+; `cf` needs 22.19+. After install, have them fully quit and reopen OpenCode if the terminal can't see the new version, then check `node -v` again.
- Don't fix things the user didn't ask about. Git can wait until Phase 9.
- Project folder: run `pwd` and `ls -A`, and note any files the user placed there (logo, photos, text, or a design screenshot). Ask only if it's unclear from the name whether an image is site content or a design reference. If you're in an empty folder the user created for the site (or one with only files they added for it), that's the project folder — build in it directly. If you're in their home directory, Downloads, Desktop, or an unrelated project, create `~/sites/<site-slug>` in Phase 4 and tell the user the path. Never overwrite a non-empty folder or build inside this skill's repo.

## Phase 2 — Design direction and inspiration

**The skill designs the site from scratch — there are no templates to pick from.** The site type sets a sensible default, and any inspiration the user shares shapes the look.

| Site type | Default layout |
| --- | --- |
| Personal homepage | One page: name + tagline, short bio, links (email/social), optional photo |
| Portfolio | Intro + project grid (thumbnails, titles, short descriptions) + About/Contact |
| Blog / writing | Home with recent posts + About; each post on its own page |
| Small business / landing page | Hero saying what they offer, services/features, about, contact |

- Tell them in one sentence what you're building, e.g. "I'll design a clean blog for you from scratch — you can change anything." Reassure them: **colors, fonts, layout, images, and text can all be changed.**

**Invite inspiration — ask this once before building** (skip only if they already shared a screenshot/link or said "you pick"):

> Have a site or look you love? Drop a screenshot in your folder, paste a link, or describe the vibe — I'll style the site to match. It can even be your current site on Squarespace or Wix — I can rebuild that for free. If you don't have one, I'll start with a clean look and you can tell me what you think.

If they don't have one — or would rather not think about it yet — that's completely fine: **seeing a first draft is often the easiest way to find what you like.** The first preview is a draft to react to; ask what they think of it then.

- Inspiration image or reference site (attached in chat, in the project folder, or a link) → treat it as **style guidance, not a design to clone**:
  1. Images: if the current model can't read images, say so and ask for a short description of the look (or suggest switching to a vision-capable model) — never pretend to have seen an image. A link: try fetching the page (and its CSS) to read colors, fonts, and layout; if it can't be fetched or is mostly JavaScript, ask for a screenshot or a plain description.
  2. Pull out what matters: color palette, fonts/type feel, spacing and density, photo style, and the layout structure (hero, nav, cards, sections). Use the reference only as guidance — never ship the screenshot or the other site's assets.
  3. Turn it into the site's design in Phase 5: CSS custom properties for the palette, type choices, spacing, and section order — keeping readable contrast and a mobile-first layout.
  4. For a site that isn't theirs: don't copy its branding, logo, photos, text, or code — use it as style inspiration only. Say plainly: "I'll get you a close match in style, not an exact pixel copy." Record the design notes in `SITE.md` (palette, fonts, vibe, reference note).

- **Their own current website on Squarespace, Wix, Webflow, WordPress, Carrd, etc.** → rebuild it as a free site:
  1. Fetch the live URL (and CSS if accessible) to map its pages, palette, fonts, spacing, photo style, and section order. These builders are often JavaScript-heavy or block automated fetches — if the page won't load or looks empty, ask for full-page desktop + mobile screenshots, their logo/photos, and the text they want kept. Never pretend you saw a page you couldn't load.
  2. Recreate the look and structure from scratch in Astro — clean original HTML/CSS, with none of the builder's scripts, trackers, or copied platform code. Reuse the user's own text, logo, and photos (they own them); ask them to provide the files if needed.
  3. Rebuild the pages they actually use. Platform-specific features (store/checkout, member logins, booking, forms, blog comments) may not carry over — say which need a free alternative or a small serverless function, and don't promise a pixel-perfect copy.
  4. They can cancel the paid builder only after checking the new site and moving their domain — never cancel anything yourself.

**Demo request:** use the default layout for the site type they name (or a personal homepage if they have no preference), then follow Phase 3 → Demo mode (then Phase 4).

Record the design direction in `SITE.md` when the folder exists (Phase 4).

## Phase 3 — Interview and site brief

### Demo mode

Skip the interview. Use the default layout for the site type (or a personal homepage if none), fill it with tasteful placeholder content (no lorem ipsum, no real person's contact details), and mark placeholder copy so it's easy to replace. Mention in one sentence that the text, images, colors, and layout can all be changed later. Go straight to Phase 4.

### Full interview

Ask only what you still need — 5–6 quick questions, suggesting sensible defaults. Don't interrogate.

1. Site name/title and a one-sentence description.
2. What pages they want. Default: **Home** + **About/Contact**; add **Posts** if they want a blog/CMS.
3. Existing content: paste text, file paths for photos/logo, links to include.
4. Any colors, fonts, or vibe they want — skip if they already shared inspiration or said you pick. (Design notes from Phase 2 go in the brief.)
5. Would they like to edit pages/posts themselves in a browser dashboard after launch? (optional EmDash CMS — explain in one sentence: "You'll log into a simple admin page in your browser to edit text, add images, and publish changes." Mention it runs on Cloudflare's free allowances with caps and may ask for a payment method on file for media storage; a simple site doesn't need it.)
6. Domain: use the free Cloudflare address for now, or buy your own (~$10–12/yr) now or later? If yes, any name ideas.

If the user doesn't care about something, pick a sensible default and say so.

Confirm the summary in chat, then create the project (Phase 4) and save the brief as `SITE.md` in the project root: title, purpose, pages, content notes, design direction (vibe, palette, fonts, reference notes), domain status, CMS decision (yes/no/undecided), and whether this is a **demo** site. In demo mode, just state what you're building in one sentence and proceed.

## Phase 4 — Create the project

Pick the location: if the session is open in a folder the user made for the site (checked in Phase 1) — even if they dropped a logo, photos, text, or a screenshot in it — use that folder. Otherwise use `~/sites/<slug>` and tell the user the path. Don't put the project inside this skill's repo. Below, `$SITE` is that folder, and every remaining shell command should run with `$SITE` as its working directory (pass the directory to the shell tool, or `cd "$SITE"` at the start of each call).

**Project name:** derive a slug from the folder/name — lowercase, spaces and underscores → hyphens, drop anything that isn't a letter, digit, or hyphen, and trim leading/trailing hyphens (max 63 chars). For a static site use the slug for `package.json` `"name"` and the Worker `name` in `cloudflare.config.ts`; for EmDash keep/align the scaffolded project and Worker name.

### Option A — the user chose the EmDash CMS

Read `references/cms-emdash.md` first and follow its setup. Use the official EmDash Cloudflare starter instead of the minimal Astro project:

- Pick the template closest to the site type: `cloudflare:starter` (personal homepage), `cloudflare:portfolio`, `cloudflare:blog`, or `cloudflare:marketing` (small business/landing).
- `create-emdash` takes a **project name** (lowercase letters, numbers, hyphens — not a path), so always scaffold in a temp folder with the name `site`, then merge into `$SITE`:
  ```bash
  TMP="$(mktemp -d)"
  cd "$TMP"
  npm create emdash@latest -- site --template cloudflare:<template> --no-install --no-sandboxed-plugins --yes
  for f in README.md .gitignore AGENTS.md package.json cloudflare.config.ts; do [ -e "$SITE/$f" ] && echo "collision: $f"; done
  ```
  Also check for existing `.env`, `.claude`, `.agents`, `.cursor`, `.vscode`, `seed`, or `src` in `$SITE` and ask before touching them. Copy non-colliding files in (`cp -a "$TMP/site/." "$SITE/"` when safe), then `rm -rf "$TMP"`. If a flag differs, check `npm create emdash@latest -- --help`.
  - The template creates `cloudflare.config.ts` (with `cf` in devDependencies and `npm run deploy` = `astro build && cf deploy --prebuilt`) plus `src/worker.ts`, `seed/seed.json`, EmDash content, and an admin setup. Starter template is for personal homepages; `blog`, `marketing`, `portfolio` match the other site types. Keeping `--no-sandboxed-plugins` keeps the paid-only `LOADER`/sandbox disabled.
- Keep the template's Cloudflare configuration and Worker entrypoint as generated (`cloudflare.config.ts` + `src/worker.ts` on `@astrojs/cloudflare` 15, or `wrangler.jsonc` on older templates). **Do not** replace it with the static assets-only config below.
- The scaffold writes a generated `EMDASH_ENCRYPTION_KEY` into `.env`. Never print it or commit `.env`; ensure `.gitignore` includes `.env`/`.env.*`, `node_modules/`, `dist/`, `.astro/`, `.cloudflare/`, `.DS_Store`, and any reference/screenshot files. Tell the user to keep a backup of `.env` somewhere safe outside the project.
- Run `npm install` and `npm run build` in `$SITE`; fix baseline issues. Then continue to Phase 5 (customize pages, styles, and the seed/content model). Don't create a local Markdown posts collection for EmDash.
- Windows: these commands are POSIX; use PowerShell equivalents or WSL/Git Bash.

### Option B — default static site (no CMS)

**Scaffold the minimal Astro project.** `create-astro` does *not* error on a non-empty folder — with `--yes` it quietly creates a randomly named subfolder (e.g. `./lonely-velocity`). So:

- **Empty folder** (nothing in `ls -A "$SITE"` except `.DS_Store`): scaffold directly into it.
  ```bash
  mkdir -p "$SITE" && cd "$SITE"
  npm create astro@latest . -- --template minimal --no-install --no-git --yes --no-ai
  ```
- **Folder already has the user's files:** scaffold in a temp folder, check for collisions, then merge — never overwrite the user's own files.
  ```bash
  TMP="$(mktemp -d)"
  npm create astro@latest "$TMP/site" -- --template minimal --no-install --no-git --yes --no-ai
  for f in README.md .gitignore package.json .vscode; do [ -e "$SITE/$f" ] && echo "collision: $f"; done
  ```
  - For any collision with something the user wrote or needs (e.g. their `README.md` or `package.json`), ask before changing it. Copy non-colliding scaffold files in, and for `.gitignore` append the missing entries instead of replacing it.
  - If there are no collisions, `cp -a "$TMP/site/." "$SITE/"`; then `rm -rf "$TMP"`.
- If a flag like `--no-ai` isn't recognized, run `npm create astro@latest -- --help` and drop it.
- **Windows:** these commands are POSIX. Use PowerShell equivalents (`New-Item`, `Copy-Item`, `Remove-Item`, `Join-Path $env:TEMP …`) or ask the user to run this part in WSL/Git Bash — don't run them in cmd/PowerShell as-is.

Then (with `$SITE` as the working directory):

1. `npm install`.
2. Set `"name"` in `package.json` to the slug and make sure `"type": "module"` is present (needed for `cloudflare.config.ts`). Keep any `"engines"` Node requirement the scaffold adds; Node must be 22.23.4+.
3. `npm install -D cf` (Cloudflare's CLI).
4. Create `cloudflare.config.ts` in the project root:

```ts
import { defineConfig } from 'cf/config';

export default defineConfig({
  worker: {
    name: '<worker-name>', // the slug — lowercase letters, digits, hyphens; must match the Worker name in Cloudflare
    compatibilityDate: '<YYYY-MM-DD>', // today's date
    assets: {
      notFoundHandling: '404-page',
    },
  },
});
```

5. Ensure `.gitignore` contains: `node_modules/`, `dist/`, `.astro/`, `.cloudflare/`, `.DS_Store`, `.env*`, `!.env.example`.
6. Run `npm run build`. Fix any baseline problems before building the site.

Write `SITE.md` now from the Phase 3 brief (in demo mode: what you built, the layout used, and that it's a demo to customize).

## Phase 5 — Build the site

Work in small iterations and show progress.

1. Set up the shared foundation: a base layout (`BaseLayout.astro`) with head metadata, header/nav, and footer; global CSS with design tokens (colors, fonts, spacing as CSS custom properties) based on the design direction and any inspiration. For EmDash projects, customize the template's existing layouts/pages/styles instead. Keep it original, clean, and readable — one font family (or a system font stack) and at most one accent color go a long way.
2. Build the pages from the brief using the default layout for the site type (Phase 2). Use the files the user placed in the folder — copy photos/logo into the right asset folders. For visuals, prefer the user's assets, CSS/SVG, or clearly licensed free photos the user chooses. Strongly avoid generative-AI imagery unless the user explicitly asks — then warn them that AI art on a website can hurt trust and look like generic slop, and confirm they're sure first. Keep inspiration screenshots out of the published site: move reference files outside the project folder, or into a `reference/` folder listed in `.gitignore`, so they don't get committed later.
3. Quality basics:
   - Unique page `<title>` and meta description; Open Graph defaults; canonical URL driven by `site` in the Astro config (for EmDash, EmDash's site URL/settings manage this).
   - Semantic HTML, skip link, visible focus styles, good color contrast, `alt` text for meaningful images.
   - Responsive on narrow screens; test around 375px wide.
   - A `404` page (static: `404.astro` matching `notFoundHandling: '404-page'`; EmDash: verify the template's not-found handling and keep `/_emdash/` routes working).
   - Optimize large photos (`astro:assets` `<Image>` where practical); don't ship 5 MB hero images.
4. Content:
   - **EmDash site:** follow `references/cms-emdash.md` — customize the content model/seed before first deploy if the site needs different collections/fields, replace the template's demo copy/branding, and have pages read from EmDash collections (e.g. `getEmDashCollection("posts")`) rather than hardcoded posts or local Markdown files.
   - **Static site with a blog:** create a small local Markdown posts collection (`src/content/posts/`, schema `title`, `description`, `pubDate`, `tags`, `draft` via `defineCollection` + `glob()` loader), a `/posts` listing page (newest first), a `/posts/[id].astro` detail page with `getStaticPaths()`, and one sample post. Filter drafts in production in both places: `getCollection('posts', ({ data }) => (import.meta.env.PROD ? data.draft !== true : true))`. Skip this if no blog/posts are wanted.
5. Start the dev server in the background (`npm run dev`, usually <http://localhost:4321>). Ask the user to open it in their browser and tell you what they think in plain words. Give them the exact working link (if it uses a different port, just share that link — no need to explain why). **Make the visual check-in a highlight, not an afterthought** — many people don't know what they want until they see it. Always ask specifically what they think of the look — colors, fonts, mood, layout — not just the text. Say what you chose and why, and offer 2–3 simple directions they could pick from (e.g. warmer, simpler, bolder headings, a different accent color, rearranged sections). Welcome any reaction, big or small; the first preview is a draft to react to whether or not they shared inspiration earlier. Update the design notes in `SITE.md` with anything they decide. Iterate on their feedback, then stop the dev server when they're happy or want to move on.

Never paste large code blocks at the user; describe what changed.

## Phase 6 — Pre-flight check

- `npm run build` passes with no errors.
- Check the built site locally (preview/dev server): home and every page load, images display, internal links work, 404 page works.
- Spot-check mobile width, metadata, favicon, spelling of the user's name/contact details.
- Ensure no secrets or private info are in the project; no leftover placeholder text, inspiration screenshots, or external tracking scripts.
- Ask the user to do a final look before publishing.

## Phase 7 — Publish to Cloudflare

Read `references/deploy.md` before running this. All commands below are yours to run — never show them to the user or ask the user to type them.

1. Ask for the go-ahead in plain words, e.g.:
   > "Glad you like it! Ready to put your site on the internet for free? I'll open a Cloudflare page in your browser for you to sign in — or create a free account (no credit card needed). You'll type your own password; I never see it."

   Then run:
   ```bash
   npx cf auth login
   npx cf auth whoami
   ```
   A browser window opens, or `cf` prints a link and one-time code. If you get a link/code instead of a browser, give the user the link clearly and tell them exactly what to type. They complete the sign-in themselves (new account: <https://dash.cloudflare.com/sign-up>).
2. Run the deploy yourself:
   - **Static site:** `npx cf deploy`
   - **EmDash site:** follow `references/cms-emdash.md` and `references/deploy.md` — `npm run build`, then `npx cf deploy --prebuilt` when the project uses `cloudflare.config.ts` (or the project's deploy script / `npx wrangler deploy` when it uses `wrangler.jsonc`). The first deploy provisions the D1 database and R2 bucket. If Cloudflare asks for a payment method to enable R2, stop and tell the user they need to add one in their Cloudflare dashboard themselves (still $0 within the free allowance); never enter card details.
   
   Either way, first deploy returns a `https://<worker>.<subdomain>.workers.dev` URL. Don't narrate command names. If prompted to pick an account, ask the user which one is theirs (or pick the one they just created).
3. Record the live URL in `SITE.md`. Verify it actually works (fetch it and open it). Then tell the user simply: "Your site is live! Here's the link: <link>. Open it and check it on your phone too." For EmDash, the public site is fine to verify now; finish the admin/setup wizard in Phase 9 (after any custom domain is connected in Phase 8, because passkeys are tied to the address).
4. Point the site at its real address:
   - **Static site:** set `site` in the Astro config to the live URL, then rebuild and redeploy. Say what you did simply, e.g. "I updated the site so link previews and search results point to the right address." If a custom domain will be added right away, wait and set it once in Phase 8 — just don't forget.
   - **EmDash site:** don't edit a static `site` field; its address comes from EmDash's site settings/`EMDASH_SITE_URL` (handled in Phase 8/9).
5. If anything fails, use the troubleshooting section in `references/deploy.md`. Fix it in your tool calls and summarize what happened in one plain sentence. Never "fix" it by suggesting a paid plan.

## Phase 8 — Custom domain (optional)

Read `references/domains.md` and `references/deploy.md`. Only proceed if the user explicitly says they want to buy one.

- State plainly: "This is the only paid step — usually about $10–12 a year for a `.com`. Your site is already live and free without it."
- Recommend **Cloudflare Registrar** (at cost, same account) or **Porkbun** (good prices, separate registrar). Give the user the link and the steps for them to complete the purchase themselves. Never ask for card details.
- After purchase, guide them through the dashboard to add the custom domain to the Worker (path and nameserver steps are in `references/deploy.md` / `references/domains.md`). Add both `example.com` and `www.example.com` (or ask which they prefer; serving both is simplest).
- Point the site at the domain:
  - **Static site:** update `site` in the Astro config to `https://<domain>`, rebuild and redeploy.
  - **EmDash site:** the domain must be an active Cloudflare zone in the same account; add it to the Worker (dashboard or the project's `cloudflare.config.ts` domains) and deploy. **Connect the domain before completing the EmDash setup wizard** in Phase 9 so the admin passkey is created on the final address (or set `EMDASH_SITE_URL` to the final domain before setup). If setup was already completed on the workers.dev address, use EmDash's Settings → General domain change and add a new passkey there.
- Verify `https://<domain>` loads with a valid certificate. Update `SITE.md` with domain, registrar, and renewal date.

## Phase 9 — EmDash CMS setup (only if the user chose EmDash)

Skip this phase for a static site. Read `references/cms-emdash.md` and follow it.

- The EmDash project was scaffolded in Phase 4 (Option A) and deployed in Phase 7; a custom domain, if bought, was connected in Phase 8.
- Open `https://<final-address>/_emdash/admin/` with the user and walk them through setup, one step at a time: site title/tagline, sample content or empty site, their email/name, and creating a **passkey** when their browser prompts. **The first person to finish setup becomes the administrator — the owner must do it right away.** Never type their email/name or passkey for them.
- Verify together: edit a page or post → **Save** → **Publish changes**, reload the public site; upload a test image; sign out and back in with the passkey on their device.
- EmDash starts new sites in **staging** (hidden from search engines). When the site is ready, use EmDash's go-live setting so search engines can find it.
- Write `EDITING.md` in the site folder for the user: admin URL, passkey sign-in, how to edit/publish, media upload, where their `.env` encryption key backup is kept (never in the repo), and the free-plan limits/where to check them.
- Never enable sandboxed/marketplace plugins on the free plan (they need Workers Paid) and never add a payment method.

## Phase 10 — Handoff

Write or update `README.md` in the user's **site** folder (if the user already has their own `README.md`, ask before replacing it):

- What the site is, live URL(s), domain renewal date (if any).
- How to preview (`npm run dev`) and deploy (static: `npx cf deploy`; EmDash: the project's deploy command — see `references/cms-emdash.md`/`deploy.md`).
- Accounts used (Cloudflare; GitHub if they set up a repo), and where the site lives on disk.
- What it costs (static hosting $0; EmDash $0 within free allowances with caps; AI $0; domain ~$X/yr if bought).
- If EmDash: a pointer to `EDITING.md` for editing in the browser.
- "Built with the Free Website Skill: <https://github.com/bensterne/free-website-skill>".

If EmDash CMS was set up, make sure `EDITING.md` exists. Update `SITE.md`.

Finish with a short, friendly summary for the user:

- Their live link (and for EmDash, the admin link + reminder that `EDITING.md` has the steps).
- How to ask for changes later: "Open this folder in OpenCode and tell me what to change."
- Optional next steps they skipped (domain, EmDash CMS).
- Where they're signed in (Cloudflare dashboard link).
- **Send them off:** this is a starting point. The same Astro + Cloudflare setup can grow into a much more open-ended personal site — animations, interactive visuals, a contact form backed by a small serverless function and email service, analytics, custom layouts, and more. Point them to an example: <https://bensterne.com> (source: <https://github.com/bensterne/ben-site>). Mention that extras like forms or analytics may need a little server code or third-party accounts (some free, some paid), and that the same agent in this folder can help add them whenever they're ready.

## Hard rules

- Free plan only; never enable billing or paid features. For EmDash, never enable sandboxed plugins / `LOADER` (Workers Paid), never add a payment method, and never upgrade to Workers Paid without an explicit user request.
- No purchases without an explicit yes; never handle credentials or card details.
- Don't invent facts about prices, limits, or commands — check references or official docs.
- Don't overwrite existing user files or folders; don't run destructive git commands.
- Design and code from scratch — don't copy another site's branding, images, text, or code without permission.
- **Strongly urge against generative-AI visuals.** Default to the user's own logo/photos, simple CSS/SVG shapes and typography, or clearly licensed photos. Don't add AI images, logos, or art on your own. If the user asks for AI-generated visuals, say plainly that AI art on a website can hurt trust and make the site look like generic slop — then ask if they're sure before using any. Only proceed if they confirm.
- Never say a site is live until you've actually verified the URL loads.
