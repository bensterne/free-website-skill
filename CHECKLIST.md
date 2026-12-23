# Make a Free Website — Checklist

A simple website that costs nothing to run. Only a domain (optional) costs money, about $10–12 a year.

## Build it

- [ ] Make a folder for your website somewhere easy to find — this is where the site's files will live (and the folder you'll reopen later to make changes). You can leave it empty, or drop in a logo, photos, or a screenshot of a design you like
- [ ] Open your coding agent — if you do not pay for one, install OpenCode Desktop (open-source, generous free tier) from <https://opencode.ai/desktop>; the skill works with skill-compatible AI coding agents (e.g. Claude Code)
- [ ] Open the website folder as a project in your agent — in OpenCode Desktop click **Open project** on the home screen (or open the sidebar and click **Open project**), then choose your folder. Confirm its name shows as the current project
- [ ] Pick a model — in OpenCode, click the model name in the chat box (or type `/models` in the terminal) and choose; if available, we recommend **DeepSeek V4.1 Flash 1214** (free, strongest free coder; made in China, zero retention per OpenCode). Prefer a US-made model? **Muse Ember 1.1** (Meta). If neither is listed, pick any model marked **Free** (free models rotate; no account needed)
- [ ] Add the skill — in OpenCode paste: `Install the make-free-website skill from https://github.com/bensterne/make-free-website-skill: get the repo, copy skills/make-free-website to .opencode/skills/make-free-website in this folder (or ~/.config/opencode/skills/make-free-website), then reload.` If it isn't offered, start a new chat or run `/reload`. Other skill-compatible agents: copy that folder into their skills directory (e.g. `~/.claude/skills/` for Claude Code)
- [ ] Type: `Use the make-free-website skill to build me a website: [describe the site you really want]` — include details, or share a screenshot (in the folder or in chat) or a link to a site you love and say "make it feel like this" (or ask for a demo instead)
- [ ] Tell the skill what kind of site it is — personal homepage, portfolio, blog/writing, or small business/landing page — it designs your site from scratch around your request
- [ ] Share inspiration if you have it — a screenshot in the folder or chat, or a link to a site you love. The skill styles the site to match (close in style, not a copy; image understanding needs a model that accepts images) — colors, fonts, layout, images, and text can all be changed
- [ ] Answer the skill's questions (content, pages, whether you want a blog/CMS)
- [ ] If asked: install Node.js 22.23.4+ from <https://nodejs.org> (the skill helps)
- [ ] Look at the preview (`http://localhost:4321`) and request changes until you like it

## Publish it

- [ ] Create a free Cloudflare account at <https://dash.cloudflare.com/sign-up> (no credit card) when the agent asks
- [ ] Sign in to Cloudflare in your browser when the agent shows you a link and code (`npx cf auth login`)
- [ ] Let the agent publish (`npx cf deploy`)
- [ ] Open your live `https://your-site.workers.dev` link and check it on your phone

## Optional: your own domain (~$10–12/yr)

- [ ] Pick a name (short, easy to spell, no hyphens/numbers if possible)
- [ ] Buy from Cloudflare Registrar (at cost) or Porkbun — the only paid step
- [ ] Connect it: Cloudflare dashboard → Workers & Pages → your site → Settings → Domains & Routes → Add → Custom domain
- [ ] Verify `https://your-name.com` works (and `www` if you added it)
- [ ] Note the renewal date (auto-renews each year)

## Optional: write posts yourself with Obsidian (free CMS)

- [ ] Create a free GitHub account at <https://github.com>
- [ ] Agent puts your site on GitHub and connects Workers Builds (auto-publish on push)
- [ ] Install Obsidian from <https://obsidian.md> and open your website folder as a vault
- [ ] Obsidian settings: new notes go to the posts folder, attachments to an `images` subfolder, turn off Wikilinks
- [ ] Enable the **Templates** core plugin and point it at `templates/`
- [ ] Install the **Git** community plugin (obsidian-git) — or use GitHub Desktop instead
- [ ] Write a test post from the template and publish it
- [ ] Watch Cloudflare rebuild and see the post live (usually 1–3 minutes)
- [ ] Keep the `WRITING.md` file the agent writes in your site folder

## Later

- [ ] To change the site: reopen its folder in OpenCode and describe the change
- [ ] Without GitHub: ask the agent to run `npx cf deploy` again
- [ ] With GitHub: push the change (Obsidian Git or GitHub Desktop) and wait for the automatic deploy
- [ ] Renew your domain each year (or keep using the free `workers.dev` address)
- [ ] Want to go further later (animations, interactive visuals, a contact form, analytics)? Ask the agent — an example of a more open-ended personal site: <https://bensterne.com> (source: <https://github.com/bensterne/ben-site>)

---

Prices and free-tier limits checked December 2026. Full details and official links: [README.md](README.md).
