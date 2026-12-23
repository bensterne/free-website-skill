# Make a website that costs $0 to run

You can build a personal website, portfolio, blog, or small business site without paying
for hosting, software, or AI. The only thing that might cost money is a web address
(a domain name, usually about $10–12 a year). You can even start without one, using a
free Cloudflare web address.

No coding experience needed. You don't need to have used AI before. This page walks you through every step, asks you for your content and preferences, and does the technical work.

## The process: You direct the visuals, AI handles the technical stuff

This skill works best when you have an idea of the website you would like.
**If you have a vision for a website, follow the steps below and this skill will help bring it to life.**

You'll share a screenshot, a link, or an example site you like as the jumping-off point for how your site should look. The skill does a great job on the technical side. Getting the visuals right takes a little more back-and-forth — it follows your direction well, and the more clearly you show or describe the look you want, the closer it gets to what you pictured.

## Tools used to build your website

- [OpenCode](https://opencode.ai) free models — the AI that builds it with you (or another AI coding agent if you already use one)
- [Astro](https://astro.build) — website builder
- [Node.js](https://nodejs.org) — the engine that runs Astro and builds your site (v22.23.4 or newer; the skill checks it, and helps you install it if needed)
- [Cloudflare Workers free plan](https://workers.cloudflare.com/) — hosting
- [Obsidian](https://obsidian.md) — optional: free writing app, used as your simple CMS

Everything is free except the optional domain: hosting, HTTPS, the AI, and the editing setup cost $0. Details on free limits and what isn't included: [skills/make-free-website/references/limits.md](skills/make-free-website/references/limits.md). Prices and free limits last checked **December 2026**.

## Your to-do list (you'll set the visual direction in step 5)

A condensed copy is in [CHECKLIST.md](CHECKLIST.md) if you want to print it or paste it into your notes.

1. **Make a folder for your website.** Create an empty folder somewhere easy to find — for example `Documents/my-website`. This is where your site's files will live, and the folder you'll reopen later to make changes. You can leave it empty (the skill fills it in) — or drop in your logo, photos, text, or a screenshot of a site design you like; the skill will look at what's in the folder.
2. **Open your coding agent.** If you do not pay for an AI coding agent, install [OpenCode Desktop](https://opencode.ai/desktop) — it's open-source and has a generous free tier. Otherwise, this skill works with other AI coding agents that support `SKILL.md` skills (e.g. Claude Code). Open the website folder from step 1 as your project — in OpenCode Desktop, click **Open project** on the home screen and choose that folder (if you're already inside the app, open the sidebar from the top-left and click **Open project**; labels may say "Open Folder" in some versions). Confirm your folder's name shows as the current project.
3. **Pick a model.** If you're using OpenCode, open the model picker — click the model name in the chat box in OpenCode Desktop (or type `/models` in the terminal app) — and choose the model you want to use. If available, we recommend **DeepSeek V4.1 Flash 1214** (free, the strongest coder among the free models; made by DeepSeek in China, with zero retention and not used for training per OpenCode). If it's not listed, pick any model marked **Free** — free models rotate, and no account is needed. Prefer a US-made model? Choose **Muse Ember 1.1** (Meta) instead.
4. **Add the skill.** In OpenCode, paste this message:
   > Install the make-free-website skill from https://github.com/bensterne/make-free-website-skill: get the repo, copy `skills/make-free-website` to `.opencode/skills/make-free-website` in this folder (or `~/.config/opencode/skills/make-free-website` to use it in every folder), then reload.
   
   If the skill isn't offered right away, start a new chat or run `/reload`. Using another skill-compatible agent (e.g. Claude Code)? Copy the same folder into its skills directory (`~/.claude/skills/make-free-website` for Claude Code).
5. **Start the skill. Request the site you really want.** In the chat, describe it — a sentence or two is plenty, and more detail helps. Have a screenshot or a link to a site whose look you love? Put the screenshot in your folder from step 1, attach it in chat, or paste the link, and say "make it feel like this" (image understanding needs a model that accepts images; otherwise describe the look in words). Then paste the prompt:
   > Use the make-free-website skill to build me a website: [describe the site you want]
   
   Not sure what you want yet? Ask for a demo instead.
   
   The skill takes it from there: it checks your computer has what it needs (and helps you install Node.js if not), asks what kind of site it is, designs it from scratch around your request and any inspiration you shared, asks a few quick questions, and builds your site. You'll preview it in your browser at `localhost`, then it walks you through a free Cloudflare account and publishing — and optionally a custom domain and Obsidian.
6. **Making changes later.** Reopen the site folder in your coding agent and say what you want ("change the background to cream", "add a contact page"). If you set up GitHub, edits publish automatically; otherwise ask the agent to run `npx cf deploy` again.

## Where to buy a domain

You don't need one to start. When you want a custom address, this is the only thing you'll pay for. Prices below are USD, checked December 2026 — always confirm the price shown at checkout.

| Option | Typical cost | Good to know |
| --- | --- | --- |
| **Free `your-site.workers.dev`** | $0 | Works immediately. Fine for testing or a personal project. Can add a real domain later without rebuilding. |
| **[Cloudflare Registrar](https://www.cloudflare.com/products/registrar/)** (recommended) | At cost, no markup — a `.com` is roughly $10–12/yr | Same account as your hosting, so connecting takes a couple of clicks. Renews at cost. Free WHOIS privacy (your contact details stay hidden). Domains must use Cloudflare's nameservers (perfect here). Needs a verified email; ICANN emails you to confirm your contact details. |
| **[Porkbun](https://porkbun.com/products/domains)** | `.com` from $11.81/yr, `.org` from $7.98/yr | Great alternative if you'd rather keep registrar and hosting separate. Free WHOIS privacy, email forwarding, and URL forwarding. Point it at Cloudflare by changing nameservers (the skill walks you through it). |
| First-year bargains (`.xyz`, `.online`, etc.) | $2–4 first year, then higher | The renewal price is what matters if you'll keep the site. Example: `.xyz` is about $2.04 the first year but renews around $14.21; `.online` is about $1.96 first year but renews around $28.84. Fine for a short-lived project; check renewal before buying. |

Tips for picking a name: short, easy to spell out loud, no hyphens or numbers if you can help it, and match the site's purpose. Avoid "premium" domains (often hundreds or thousands) and never pay extra for hosting, SSL, or privacy — all three are free here.

Full domain guide, including how to connect one to Cloudflare: [skills/make-free-website/references/domains.md](skills/make-free-website/references/domains.md).

## Editing your site with Obsidian (free CMS)

A CMS is just a way to edit your site's content without touching code. The free version here is:

**Obsidian (write a Markdown file) → GitHub (free backup) → Cloudflare Workers Builds (rebuilds and publishes automatically)**

- Posts are plain Markdown files inside your website folder. No database, no server, no subscription.
- You write in Obsidian on your computer, with a ready-made post template (title, date, description, tags).
- When you save and sync, GitHub receives the change and Cloudflare rebuilds the site — usually live in a minute or two.
- It's all $0: Obsidian is free, the Obsidian Git plugin is free, GitHub is free, and Workers Builds includes 3,000 free build minutes every month.
- The skill sets everything up with you: it prepares the posts folder + template, puts the site on GitHub, switches on automatic deploys, helps you install Obsidian and the Git plugin (or uses GitHub Desktop if you'd rather avoid tokens), and tests a real post. It leaves a `WRITING.md` file in your site folder with your personal steps.

The full step-by-step walkthrough is in [skills/make-free-website/references/cms-obsidian.md](skills/make-free-website/references/cms-obsidian.md).

## What the skill does for you

1. Checks your computer has Node.js (and helps install it if not).
2. Asks what kind of site it is and designs a clean site from scratch, styled to any inspiration you share (screenshot, link, or words).
3. Asks a few plain questions and writes down a one-page brief.
4. Creates the Astro project, builds your pages and content, and gets it looking right.
5. Checks the build, links, mobile layout, accessibility, and page metadata.
6. Signs you in to Cloudflare (in your browser) and publishes the site for free.
7. Optionally helps you buy and connect a domain.
8. Optionally sets up GitHub auto-publishing and the Obsidian writing workflow.

Safety notes: the agent never needs your passwords, login codes, or card details — you type those into your own browser. It won't buy anything or change to a paid plan without asking you first. Your files stay on your computer.

## FAQ

**Do I need to know how to code?** No. The agent runs the commands and edits the files; you describe what you want and review the result.

**Do I need a terminal?** No. OpenCode Desktop and its built-in browser flow are enough.

**Do I need GitHub?** Only for automatic publishing and the Obsidian CMS. Without GitHub you can still edit by asking OpenCode and running the deploy command.

**What if I run out of free AI requests?** Free models have daily limits. Switch to another free model in the model picker, or try again later. Hosting is unaffected. OpenCode also has an optional $10/month plan; it's not required.

**Can I sell things, have logins, or run a big database on this?** Not by default — this setup is for mostly-static sites (pages, portfolios, blogs). Static file requests are unmetered and free, which is why it stays $0. If you need server-side features later, the skill explains the limits and options.

**Do I need paid Obsidian Sync?** No. GitHub is the sync; Obsidian itself is free, including for business use.

**What if I want to change the design later?** Ask the agent — colors, fonts, layout, images, and page structure can all be changed. Bigger redesigns just take a bit more work.

**Can I go beyond a simple static site later?** Yes — this is a starting point. The same Astro + Cloudflare setup can grow into a more open-ended personal site with animations, interactive visuals, a contact form (a small serverless function + email service), analytics, and more. See an example at <https://bensterne.com> (source: <https://github.com/bensterne/ben-site>). Some extras need a little server code or third-party accounts — ask the agent when you're ready.

**Will this stay free forever?** Cloudflare's free plan, OpenCode's free models, and registrar prices can change. The repo links to the official pages so you can check before relying on anything.

## Repository layout

```
README.md                  You are here
CHECKLIST.md               One-page printable to-do list
opencode.json              Registers the skill when you open this repo in OpenCode
LICENSE                    MIT
skills/make-free-website/
  SKILL.md                 The guided workflow the AI follows
  references/
    domains.md             Registrars, prices, renewals, connecting a domain
    deploy.md              Cloudflare login, deploy, custom domain, auto-deploy, troubleshooting
    limits.md              What's free, the limits, and when to re-check
    cms-obsidian.md        GitHub + Workers Builds + Obsidian CMS walkthrough
```

Contributions welcome — especially re-verifying prices and free-tier limits, testing the workflow on a clean machine, and improving the site-building and design guidance. Please update the "checked" dates when you verify numbers.

## License

[MIT](LICENSE)
