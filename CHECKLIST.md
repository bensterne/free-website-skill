# Make a Free Website — Checklist

A simple website that costs nothing to run. Only a domain (optional) costs money, about $10–12 a year.

## Build it

- [ ] Make a folder for your website somewhere easy to find — this is where the site's files will live (and the folder you'll reopen later to make changes). You can leave it empty, or drop in a logo, photos, or a screenshot of a design you like
- [ ] Open your coding agent — if you do not pay for one, install OpenCode Desktop (open-source, generous free tier) from <https://opencode.ai/desktop>; the skill works with skill-compatible AI coding agents (e.g. Claude Code)
- [ ] Open the website folder as your project — in OpenCode Desktop, click **Open project** and choose your folder; its name should show as the current project
- [ ] Pick a model — in OpenCode, open the model picker and choose; if available, we recommend **DeepSeek V4.1 Flash 1214**. If not listed, pick any model marked **Free** (free models rotate; no account needed). Prefer a US-made model? Choose **Muse Ember 1.1** (Meta)
- [ ] Add the skill — in OpenCode paste: `Install the Free Website Skill from https://github.com/bensterne/free-website-skill: get the repo, copy skills/free-website-skill to .opencode/skills/free-website-skill in this folder (or ~/.config/opencode/skills/free-website-skill), then reload.` If it isn't offered, start a new chat or run `/reload`. Other skill-compatible agents: copy that folder into their skills directory (e.g. `~/.claude/skills/` for Claude Code)
- [ ] Type: `Use the Free Website Skill to build me a website: [describe the site you really want]` — include details, or share a screenshot (in the folder or in chat) or a link to a site you love and say "make it feel like this" (or ask for a demo instead)
- [ ] Tell the skill what kind of site it is — personal homepage, portfolio, blog/writing, or small business/landing page — it designs your site from scratch around your request
- [ ] Share inspiration if you have it — a screenshot in the folder or chat, a link to a site you love, or your own current Squarespace/Wix site to rebuild for free — or just react to the first draft (seeing it often makes the direction obvious). The skill styles the site to match (close in style, not a copy; image understanding needs a model that accepts images) — colors, fonts, layout, images, and text can all be changed
- [ ] Answer the skill's questions (content, pages, whether you want a blog, whether you want the optional EmDash browser editor)
- [ ] If asked: install Node.js 22.23.4+ from <https://nodejs.org> (the skill helps)
- [ ] Look at the preview (`http://localhost:4321`) and tell the agent what you think of the design — request changes until you like it

## Publish it

- [ ] Create a free Cloudflare account at <https://dash.cloudflare.com/sign-up> (no card needed for a static site; EmDash may ask for a payment method to enable media storage — still $0 within the free allowance) when the agent asks
- [ ] Sign in to Cloudflare in your browser when the agent shows you a link and code (`npx cf auth login`)
- [ ] Let the agent publish (`npx cf deploy`)
- [ ] Open your live `https://your-site.workers.dev` link and check it on your phone

## Optional: your own domain (~$10–12/yr)

- [ ] Pick a name (short, easy to spell, no hyphens/numbers if possible)
- [ ] Buy from Cloudflare Registrar (at cost) or Porkbun — the only paid step
- [ ] Connect it: Cloudflare dashboard → Workers & Pages → your site → Settings → Domains & Routes → Add → Custom domain
- [ ] Verify `https://your-name.com` works (and `www` if you added it)
- [ ] Note the renewal date (auto-renews each year)

## Optional: edit in the browser with EmDash (free CMS)

- [ ] Tell the skill you want the EmDash CMS when it asks (or ask it to add EmDash)
- [ ] Let the agent build and deploy your EmDash site
- [ ] If you're buying a domain, connect it before the EmDash setup step
- [ ] Open `https://<your-site>/_emdash/admin/` and finish setup — the first person to finish becomes the admin, so do it right away
- [ ] Create your passkey when your browser/device prompts (this is your login)
- [ ] Edit a page or post → Save → **Publish changes**, and check it on the live site
- [ ] Upload a test image and confirm it appears
- [ ] When ready, use the go-live setting so search engines can find the site (new sites start hidden)
- [ ] Keep `.env` / `EMDASH_ENCRYPTION_KEY` backed up privately (never commit it)
- [ ] Keep the `EDITING.md` file the agent writes in your site folder

## Later

- [ ] To change the site: reopen its folder in OpenCode and describe the change
- [ ] Ask the agent to publish your changes again
- [ ] With EmDash: log into `/_emdash/admin/` to edit pages, posts, and images yourself
- [ ] Renew your domain each year (or keep using the free `workers.dev` address)
- [ ] Want to go further later (animations, interactive visuals, a contact form, analytics)? Ask the agent — an example of a more open-ended personal site: <https://bensterne.com> (source: <https://github.com/bensterne/ben-site>)

---

Prices and free-tier limits checked December 2026. Full details and official links: [README.md](README.md).
