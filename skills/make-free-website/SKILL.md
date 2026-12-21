---
name: Make a Free Website
description: Build and publish a small personal website (portfolio, blog, or small business site) with Astro and Cloudflare Workers for $0 plus an optional ~$11/year domain, guiding people step by step even if they have never coded or used AI. Covers picking a free theme, previewing, deploying, connecting a cheap domain, and optional auto-publish with an Obsidian-based CMS; can also generate a demo site from a short prompt to customize later. Use when someone wants a free or cheap personal site or demo site, asks about free website hosting, Astro themes, Cloudflare Workers static sites, cheap domains, or editing a site with Obsidian.
---

# Make a Free Website

## Outcome

By the end, the user has:

- A real website built with **Astro**, previewed locally, that they're happy with.
- The site **live on Cloudflare Workers** at a free `https://<name>.<subdomain>.workers.dev` address.
- (Optional) Their own **domain** connected with HTTPS.
- (Optional) **Auto-publishing** via GitHub + Cloudflare Workers Builds and a free **Obsidian** writing workflow, with a `WRITING.md` cheat sheet.
- A `SITE.md` brief and a site `README.md` so anyone (including future you) can edit or redeploy it.

Everything is **$0** except an optional domain (~$10–12/year).

## Supporting files

Read the relevant reference *before* its phase. Paths are relative to this file:

- `references/themes.md` — curated free themes, directories to browse, and how to vet a theme.
- `references/domains.md` — registrars, prices, renewals, connecting a domain.
- `references/deploy.md` — Cloudflare account, first deploy, custom domain, Workers Builds auto-deploy, troubleshooting.
- `references/limits.md` — what's free, limits, what isn't included.
- `references/cms-obsidian.md` — GitHub + Workers Builds + Obsidian CMS walkthrough.

## Who you're helping

Assume the user is **not** a developer and may never have used AI or a terminal. Many will use OpenCode Desktop.

- Explain in plain language. If you must use a term, define it once ("domain — your site's address, like `example.com`").
- Do all technical work yourself: run commands, edit files, install packages, read build errors. The human only makes choices, looks at previews, and completes browser sign-ins or purchases.
- One decision at a time. Before a big step, summarize what you're about to do in 2–4 plain bullets, then do it.
- Never ask for passwords, one-time codes, API tokens, or card numbers in chat. Tell the user what to type into their browser or a login prompt, and wait for them to finish.
- **Confirm before spending money.** The only paid step is the optional domain. The site works without it. Never upgrade to a paid Cloudflare plan, never add billing, never buy anything without an explicit yes.
- Never invent prices, limits, or commands. Use the references; when a fact could have changed, check the linked official page before quoting it. Say "checked December 2026" when using stored figures.
- Don't dump code or raw logs on the user. Summarize errors in one sentence and say what you're doing about them.

## Phase 1 — Get oriented

Ask one quick question (if it isn't already clear from their message):

- **What kind of site is it?** Personal homepage · Portfolio · Blog / writing · Small business / landing page. If they're not sure, suggest a personal homepage and say it can change later.

Check the environment silently with the shell:

```bash
node -v   # need v22.18 or newer (current Node.js LTS)
npm -v
git --version   # optional; needed only for GitHub steps later
```

- If Node is missing or too old, walk the user through installing the current LTS from <https://nodejs.org> (macOS Homebrew `brew install node` only if Homebrew is already present; Windows: official installer; Linux: official or distro packages). After install, have them fully quit and reopen OpenCode if the terminal can't see the new version.
- Don't fix things the user didn't ask about. Git can wait until Phase 9.
- Project folder: run `pwd` and `ls -A`, and note any files the user placed there (logo, photos, text, or a design screenshot). Ask only if it's unclear from the name whether an image is site content or a design reference. If you're in an empty folder the user created for the site (or one with only files they added for it), that's the project folder — build in it directly. If you're in their home directory, Downloads, Desktop, or an unrelated project, create `~/sites/<site-slug>` in Phase 4 and tell the user the path. Never overwrite a non-empty folder or build inside this skill's repo.

## Phase 2 — Default theme and inspiration

Read `references/themes.md` (defaults table at the top).

**Start from the default theme for their site type — don't make them pick a theme:**

| Site type | Default starting point |
| --- | --- |
| Personal homepage | Custom minimal — a clean, simple page built for them (no theme) |
| Portfolio | AstroWind (<https://astrowind.vercel.app/>) |
| Blog / writing | Astro Paper (<https://astro-paper.pages.dev/>) |
| Small business / landing page | AstroWind (<https://astrowind.vercel.app/>) |

- Tell them in one sentence what you're starting from, e.g. "I'll start from Astro Paper, a clean free blog theme — you can change anything." Include its live demo link once so they can see it.
- Reassure them: a theme is only a starting point — **colors, fonts, layout, images, and text can all be changed.** Picking one doesn't lock them in.

**Then invite inspiration — one light question:**

"Have a site or look you love? Drop a screenshot in your folder, paste a link, or describe the vibe — I'll style the site to match." If they don't have one, just carry on.

**The site the user asked for is the goal; the theme is just the starting point.** Honor their description and any reference (screenshot, image in the folder, or link) first.

- Inspiration image or reference site (attached in chat, in the project folder, or a link) → treat it as **style guidance, not a template to clone**:
  1. Images: if the current model can't read images, say so and ask for a short description of the look (or suggest switching to a vision-capable model) — never pretend to have seen an image. A link: try fetching the page (and its CSS) to read colors, fonts, and layout; if it can't be fetched or is mostly JavaScript, ask for a screenshot or a plain description.
  2. Pull out what matters: color palette, fonts/type feel, spacing and density, photo style, and the layout structure (hero, nav, cards, sections). Use the reference only as guidance — never ship the screenshot or the other site's assets.
  3. Keep the default theme — or switch to another curated free theme or custom minimal if the reference clearly needs a different structure — then adapt CSS tokens, fonts, spacing, and section order toward the reference during Phase 5.
  4. Don't copy another site's branding, logo, photos, text, or code. Say plainly: "I'll get you a close match in style, not an exact pixel copy." Record the choice in `SITE.md` (e.g. "Astro Paper, styled after user's reference image").

**Only if they ask to see options or want a different theme:** show 2–3 fitting alternatives from the curated list in `references/themes.md` (Astro Cactus, Astro Paper, AstroWind, Firefly, custom minimal) with live demo links and "free & open source (MIT)". Mention they can also browse more free themes at <https://astro.build/themes/1/?price%5B%5D=free> (or the other directories in `references/themes.md`) and paste a link. If they paste an external theme link/name, vet it with the checklist in `references/themes.md` **before** building: free license, maintained, supports current Astro (v7 as of Dec 2026), builds locally, Markdown posts with frontmatter, no paid services or accounts required, no tracking. If it fails or is paid, say so plainly and offer the closest free alternative.

**Demo request:** use the default for the site type they name (or personal homepage if they have no preference), say which one you picked, and skip to Phase 4.

Record the choice in `SITE.md` when the folder exists (Phase 4).

## Phase 3 — Interview and site brief

### Demo mode

Skip the interview. Use the Phase 2 default for their site type, fill it with tasteful sample content that is clearly placeholder (no lorem ipsum, no real person's contact details), and mark sample copy so it's easy to replace. Mention in one sentence that the theme, text, and images can all be swapped later. Go straight to Phase 4.

### Full interview

With the theme picked, ask only what you still need — 4–5 quick questions, suggesting sensible defaults. Don't interrogate.

1. Site name/title and a one-sentence description.
2. What pages they want. Default: **Home** + **About/Contact**; include the theme's posts/blog section if it has one, or add **Posts** if they want a blog/CMS.
3. Existing content: paste text, file paths for photos/logo, links to include. Ask in a few words if they want different colors/fonts from the theme's.
4. Do they want to write/edit posts themselves later with Obsidian? (optional CMS — explain in one sentence: "You write in a free app called Obsidian, and your site updates automatically.")
5. Domain: use the free Cloudflare address for now, or buy your own (~$10–12/yr) now or later? If yes, any name ideas.

If the user doesn't care about something, pick a sensible default and say so.

Confirm the summary in chat, then create the project (Phase 4) and save the brief as `SITE.md` in the project root: title, purpose, pages, content notes, theme/look, domain status, CMS decision (yes/no/undecided), and whether this is a **demo** site. In demo mode, just state what you're building in one sentence and proceed.

## Phase 4 — Create the project

Pick the location: if the session is open in a folder the user made for the site (checked in Phase 1) — even if they dropped a logo, photos, text, or a screenshot in it — use that folder. Otherwise use `~/sites/<site-slug>` where `<site-slug>` is lowercase words with hyphens, and tell the user the path. Don't put the project inside this skill's repo. Never delete or overwrite the user's own files; if a file name would collide, ask. Below, `$SITE` means the chosen folder.

**With a theme** (from `references/themes.md`):

```bash
mkdir -p "$SITE"
# If $SITE already holds the user's own files, scaffold in a temp folder and copy the theme in
TMP="$(mktemp -d)"
npx degit <owner>/<repo> "$TMP/site"
cp -a "$TMP/site/." "$SITE/"
rm -rf "$TMP"
```

- For an empty `$SITE` you can simply run `npx degit <owner>/<repo> "$SITE"` instead.
- Fall back to downloading the repo archive (or `git clone --depth 1 <url>`, then delete `.git`) if `degit` fails.
- Keep the theme's `LICENSE` file. Read its `README.md` and config file before changing anything.

**Custom minimal**:

```bash
mkdir -p "$SITE" && cd "$SITE"
npm create astro@latest . -- --template minimal --no-install --no-git --yes
```

(If the flags differ, check `npm create astro@latest -- --help`. If Astro refuses because the folder already has the user's files, scaffold with `npm create astro@latest "$TMP/site" ...` and copy it in the same way as above.)

Then for either path:

1. `npm install` in the project folder (use the theme's package manager if it clearly requires one; otherwise npm).
2. Set `"name"` in `package.json` to the slug, and make sure `"type": "module"` is present (needed for `cloudflare.config.ts`).
3. `npm install -D cf` (Cloudflare's CLI).
4. Create `cloudflare.config.ts` in the project root (omit `assets` if the theme doesn't have a 404 page yet):

```ts
import { defineConfig } from 'cf/config';

export default defineConfig({
  worker: {
    name: '<worker-name>', // lowercase letters, digits, hyphens; must match the Worker name in Cloudflare
    compatibilityDate: '<YYYY-MM-DD>', // today's date
    assets: {
      notFoundHandling: '404-page',
    },
  },
});
```

5. Ensure `.gitignore` contains: `node_modules/`, `dist/`, `.astro/`, `.cloudflare/`, `.DS_Store`, `.env*` (keep `.env.example` if present), `.obsidian/workspace*.json`, `.obsidian/plugins/obsidian-git/data.json`.
6. Run `npm run build`. Fix any baseline problems before customizing.

Write `SITE.md` now from the Phase 3 brief (in demo mode: what you built, the theme chosen, and that it's a demo to customize).

## Phase 5 — Build content and customize

Work in small iterations and show progress.

1. Replace all demo content: site title/tagline, author/owner name, navigation, contact/social links (real ones from the user, or remove them — never leave the theme author's demo links), footer, favicon, logo, colors/fonts. Remove demo posts and images the user doesn't want. Use the files the user placed in the project folder (copy photos/logo into the right asset folders; keep design-reference images out of the published site).
2. Add the pages from the brief. Default to Home + About/Contact; add Posts if the theme has a blog or the user wants a CMS.
3. Quality basics:
   - Unique page `<title>` and meta description; Open Graph defaults; canonical URL driven by `site` in the Astro config.
   - Semantic HTML, skip link, visible focus styles, good color contrast, `alt` text for meaningful images.
   - Responsive on narrow screens; test around 375px wide.
   - A `404.astro` page (matches `notFoundHandling: '404-page'`).
   - Optimize large photos (`astro:assets` `<Image>` where practical); don't ship 5 MB hero images.
4. If the user wants posts/CMS (or the theme is a blog): read `references/cms-obsidian.md` section "Prepare the content folder". Align the theme's posts collection and frontmatter, include one sample post, make sure drafts are hidden in production, and add `templates/blog-post.md` outside the content folder. If the theme has no posts, add a small blog collection + listing page only if the user wants one.
5. Start the dev server in the background (`npm run dev`, usually <http://localhost:4321>). Ask the user to open it in their browser and tell you what they think in plain words. Iterate on their feedback. Stop the dev server when done.

Never paste large code blocks at the user; describe what changed.

## Phase 6 — Pre-flight check

- `npm run build` passes with no errors.
- Check the built site locally (preview/dev server): home and every page load, images display, internal links work, 404 page works.
- Spot-check mobile width, metadata, favicon, spelling of the user's name/contact details.
- Ensure no secrets or private info are in the project; no leftover theme demo content or external tracking scripts.
- Theme license file still present.
- Ask the user to do a final look before publishing.

## Phase 7 — Publish to Cloudflare

Read `references/deploy.md` before running this.

1. Tell the user you're signing them in to Cloudflare, and that a browser window will open (or a link and code will be printed). If they don't have an account, they can create a free one at <https://dash.cloudflare.com/sign-up> — no credit card. They complete the sign-in themselves.
   ```bash
   npx cf auth login
   npx cf auth whoami
   ```
2. Deploy from the project root:
   ```bash
   npx cf deploy
   ```
   First deploy creates the Worker and returns a `https://<worker>.<subdomain>.workers.dev` URL. If prompted to pick an account, ask the user which one is theirs (or pick the one they just created).
3. Record the live URL in `SITE.md`. Verify it actually works (fetch it and open it in the browser); ask the user to check on their phone too.
4. Set `site` in the Astro config to the live URL, then rebuild + redeploy so canonical links and social previews are correct. If a custom domain will be added right away, you can wait and set it once (Phase 8) — just don't forget.
5. If anything fails, use the troubleshooting section in `references/deploy.md`. Never "fix" it by suggesting a paid plan.

## Phase 8 — Custom domain (optional)

Read `references/domains.md` and `references/deploy.md`. Only proceed if the user explicitly says they want to buy one.

- State plainly: "This is the only paid step — usually about $10–12 a year for a `.com`. Your site is already live and free without it."
- Recommend **Cloudflare Registrar** (at cost, same account) or **Porkbun** (good prices, separate registrar). Give the user the link and the steps for them to complete the purchase themselves. Never ask for card details.
- After purchase, guide them through the dashboard to add the custom domain to the Worker (path and nameserver steps are in `references/deploy.md` / `references/domains.md`). Add both `example.com` and `www.example.com` (or ask which they prefer; serving both is simplest).
- Update `site` in the Astro config to `https://<domain>`, rebuild and redeploy.
- Verify `https://<domain>` loads with a valid certificate. Update `SITE.md` with domain, registrar, and renewal date.

## Phase 9 — Optional: auto-publish + Obsidian CMS

If the user said yes in Phase 3 (or asks now), read `references/cms-obsidian.md` and follow it end to end. Outcomes:

- Site is in a GitHub repository (free).
- Cloudflare Workers Builds is connected and a test push deploys automatically (`npx cf build` + `npx cf deploy --prebuilt`).
- Obsidian is installed by the user, the site folder is opened as a vault, new-post and attachment settings are set, the post template works.
- Publishing path chosen and tested: Obsidian Git community plugin (hands-free; token entered by the user, never in chat, excluded from git) **or** GitHub Desktop (no token, manual commit/push).
- A real test post goes live; `WRITING.md` is written in the site folder for the user.

If the user doesn't want GitHub, skip this phase — they can edit by asking you and redeploying with `npx cf deploy`.

## Phase 10 — Handoff

Write or update `README.md` in the user's **site** folder:

- What the site is, live URL(s), domain renewal date (if any).
- How to preview (`npm run dev`) and deploy (`npx cf deploy`, or automatic via GitHub if set up).
- Accounts used (Cloudflare; GitHub if set up), and where the site lives on disk.
- What it costs (hosting $0, AI $0, domain ~$X/yr if bought).
- "Built with the make-free-website skill: <https://github.com/bensterne/make-free-website-skill>".

If CMS was set up, make sure `WRITING.md` exists. Update `SITE.md`.

Finish with a short, friendly summary for the user:

- Their live link.
- How to ask for changes later: "Open this folder in OpenCode and tell me what to change."
- Optional next steps they skipped (domain, Obsidian).
- Where they're signed in (Cloudflare dashboard link).

## Hard rules

- Free plan only; never enable billing or paid features.
- No purchases without an explicit yes; never handle credentials or card details.
- Don't invent facts about prices, limits, or commands — check references or official docs.
- Don't overwrite existing user files or folders; don't run destructive git commands.
- Keep theme licenses intact and replace demo content.
- Never say a site is live until you've actually verified the URL loads.
