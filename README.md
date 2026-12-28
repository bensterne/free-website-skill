# Make a website that costs $0 to run

[![skills.sh](https://skills.sh/b/bensterne/free-website-skill)](https://skills.sh/bensterne/free-website-skill)
[![Cisco Skill Scanner CI](https://github.com/bensterne/free-website-skill/actions/workflows/skill-security.yml/badge.svg?branch=main&event=push)](https://github.com/bensterne/free-website-skill/actions/workflows/skill-security.yml)
[![NVIDIA Static Scan](https://github.com/bensterne/free-website-skill/actions/workflows/nvidia-static-scan.yml/badge.svg?branch=main&event=push)](https://github.com/bensterne/free-website-skill/actions/workflows/nvidia-static-scan.yml)
[![Skill Validation](https://github.com/bensterne/free-website-skill/actions/workflows/skill-validation.yml/badge.svg?branch=main&event=push)](https://github.com/bensterne/free-website-skill/actions/workflows/skill-validation.yml)

You can build a personal website, portfolio, blog, or small business site without paying
for hosting, software, or AI. The only thing that might cost money is a web address
(a domain name, usually about $10–12 a year). You can even start without one, using a
free Cloudflare web address.

No coding experience needed. You don't need to have used AI before. This page walks you through every step, asks you for your content and preferences, and does the technical work.

## This is for **all** skill levels

**No technical ability** is needed to build a website with this skill! I promise. All you need to be able to do is follow instructions and ask questions (to an AI tool) when you get stuck. This skill is designed to be fun (and maybe save you some money).

## Tools used to build your website

- [OpenCode](https://opencode.ai) free models — the AI that builds it with you (or another AI coding agent if you already use one)
- [Astro](https://astro.build) — website builder
- [Node.js](https://nodejs.org) — the engine that runs Astro and builds your site (v22.23.4 or newer; the skill checks it, and helps you install it if needed)
- [Cloudflare Workers free plan](https://workers.cloudflare.com/) — hosting
- [EmDash](https://docs.emdashcms.com/) — optional: Cloudflare's open-source browser CMS for editing pages and posts on the site

Everything is free inside Cloudflare's free limits: static hosting, HTTPS, the AI, and the base editing setup cost $0. The optional EmDash CMS also runs on Cloudflare's free allowances (with daily/monthly caps — and media storage may ask for a payment method on file; still $0 within the free allowance). Details on free limits and what isn't included: [skills/free-website-skill/references/limits.md](skills/free-website-skill/references/limits.md). Prices and free limits last checked **December 2026**.

## Your to-do list

A condensed copy is in [CHECKLIST.md](CHECKLIST.md) if you want to print it or paste it into your notes.

1. **Make a folder for your website.** Create an empty folder on your computer somewhere easy to find (for example `Documents/my-website`). This is where your site's files will live, and the folder you'll reopen later to make changes.
2. **Open your coding agent.** If you don't pay for an AI coding agent, install [OpenCode Desktop](https://opencode.ai/desktop) (open-source, generous free tier). If you are not using OpenCode, follow the equivalent steps for its interface (should be similar).
3. **Choose your folder in your coding agent.** In OpenCode Desktop, click **Open project** on the home screen (or in the sidebar) and choose that folder; its name should show as the current project.
4. **Pick a model.** If you're using OpenCode, open the model picker, and choose the model you want to use. If available, the free model we recommend is **DeepSeek V4.1 Flash 1214**. If it's not listed, pick any model marked **Free** — free models rotate, and no account is needed. Prefer a US-made model? Choose **Muse Ember 1.1** (Meta) instead.
5. **Add the skill.** In OpenCode, paste this message:
   > Install the Free Website Skill from https://github.com/bensterne/free-website-skill: get the repo, copy `skills/free-website-skill` to `.opencode/skills/free-website-skill` in this folder (or `~/.config/opencode/skills/free-website-skill` to use it in every folder), then reload.

   If OpenCode doesn't offer the skill right away, start a new chat or run `/reload`.
6. **Start the skill. Request the site you really want.** In the chat, paste this prompt:
   > Use the Free Website Skill to build me a website: [describe the site you want with as much or as little detail as you want.]

   The skill takes it from there: it checks your computer has what it needs (and helps you install Node.js if not), asks what kind of site it is, designs it from scratch around your request and any inspiration you shared, asks a few quick questions, and builds your site. You'll preview it in your browser at `localhost` and tell the agent what you think of the look (colors, fonts, layout), then it walks you through a free Cloudflare account and publishing — and optionally a custom domain and the EmDash browser CMS.
7. **Making changes later.** Reopen the site folder in your coding agent and say what you want ("change the background to cream", "add a contact page"). If you set up the optional EmDash CMS, you can also log into your admin link to edit pages/posts in the browser. Otherwise ask the agent to publish your changes again.

## Where to buy a domain

You don't need one to start. When you want a custom address, this is the only thing you'll pay for. Prices below are USD, checked December 2026 — always confirm the price shown at checkout.

| Option | Typical cost | Good to know |
| --- | --- | --- |
| **Free `your-site.workers.dev`** | $0 | Works immediately. Fine for testing or a personal project. Can add a real domain later without rebuilding. |
| **[Cloudflare Registrar](https://www.cloudflare.com/products/registrar/)** (recommended) | At cost, no markup — a `.com` is roughly $10–12/yr | Same account as your hosting, so connecting takes a couple of clicks. Renews at cost. Free WHOIS privacy (your contact details stay hidden). Domains must use Cloudflare's nameservers (perfect here). Needs a verified email; ICANN emails you to confirm your contact details. |
| **[Porkbun](https://porkbun.com/products/domains)** | `.com` from $11.81/yr, `.org` from $7.98/yr | Great alternative if you'd rather keep registrar and hosting separate. Free WHOIS privacy, email forwarding, and URL forwarding. Point it at Cloudflare by changing nameservers (the skill walks you through it). |
| First-year bargains (`.xyz`, `.online`, etc.) | $2–4 first year, then higher | The renewal price is what matters if you'll keep the site. Example: `.xyz` is about $2.04 the first year but renews around $14.21; `.online` is about $1.96 first year but renews around $28.84. Fine for a short-lived project; check renewal before buying. |

Tips for picking a name: short, easy to spell out loud, no hyphens or numbers if you can help it, and match the site's purpose. Avoid "premium" domains (often hundreds or thousands) and never pay extra for hosting, SSL, or privacy — all three are free here.

Full domain guide, including how to connect one to Cloudflare: [skills/free-website-skill/references/domains.md](skills/free-website-skill/references/domains.md).

## Editing your site in the browser with EmDash (optional CMS)

A CMS lets you change your site's text, images, and posts in a browser dashboard instead of asking the AI each time. This skill supports **EmDash**, Cloudflare's open-source CMS built for Astro.

- **What you get:** a private admin page at `/_emdash/admin/` where you log in with a passkey (no password to remember), edit pages and posts, upload images, and click **Publish changes**.
- **How it works:** the site becomes a small app on Cloudflare — content lives in Cloudflare D1 (database), media in Cloudflare R2 (storage), plus Workers KV, Images, and a scheduled task. For a personal site that fits inside Cloudflare's free allowances.
- **What it costs:** $0 inside those allowances. Because it's a real app + database, the free plan has caps: 100,000 requests/visitors per day, daily D1 database reads/writes, media storage, and image transforms — and Cloudflare may ask for a payment method on file to enable media storage (still $0 within the allowance). A plain static site stays free with unlimited page views and no card. Details: [limits.md](skills/free-website-skill/references/limits.md).
- **What's not on the free plan:** sandboxed/marketplace plugins (Workers Paid, $5/month) — the skill keeps them off.
- **How the skill sets it up:** it scaffolds the official EmDash Cloudflare template, customizes the look/content to match your site, deploys it, walks you through creating the admin account (the first person to finish setup becomes the admin), and leaves an `EDITING.md` file in your site folder with the login link and editing steps.

Full walkthrough and free-tier details: [skills/free-website-skill/references/cms-emdash.md](skills/free-website-skill/references/cms-emdash.md).

## What the skill does for you

1. Checks your computer has Node.js (and helps install it if not).
2. Asks what kind of site it is and designs a clean site from scratch, styled to any inspiration you share (screenshot, link, or words — including your own current Squarespace/Wix site, rebuilt for free).
3. Asks a few plain questions and writes down a one-page brief.
4. Creates the Astro project, builds your pages and content, and gets it looking right.
5. Checks the build, links, mobile layout, accessibility, and page metadata.
6. Signs you in to Cloudflare (in your browser) and publishes the site for free.
7. Optionally helps you buy and connect a domain.
8. Optionally sets up EmDash, a browser CMS on Cloudflare, so you can edit pages and posts yourself.

Safety notes: the agent never needs your passwords, login codes, or card details — you type those into your own browser. It won't buy anything or change to a paid plan without asking you first. Your files stay on your computer.

## FAQ

**Do I need to know how to code?** No. The agent runs the commands and edits the files; you describe what you want and review the result.

**Do I need a terminal?** No. OpenCode Desktop and its built-in browser flow are enough.

**Do I need GitHub?** No. It's not needed for the site, publishing, or EmDash — only an optional extra for backing up code or auto-deploying a static site.

**What if I run out of free AI requests?** Free models have daily limits. Switch to another free model in the model picker, or try again later. Hosting is unaffected. OpenCode also has an optional $10/month plan; it's not required.

**Can I sell things, have logins, or run a big database on this?** Not by default — this setup is for mostly-static sites (pages, portfolios, blogs). Static file requests are unmetered and free, which is why it stays $0. If you need server-side features later, the skill explains the limits and options.

**Do I need a paid CMS?** No. EmDash is open source and runs on Cloudflare's free allowances for a personal site. Paid Cloudflare features (like sandboxed EmDash plugins) aren't needed and the skill leaves them off.

**Do I need a new CMS if I want to edit later?** No — you can always edit by asking the agent. EmDash is only if you'd like a browser dashboard for pages, posts, and images.

**What if I want to change the design later?** Ask the agent — colors, fonts, layout, images, and page structure can all be changed. Bigger redesigns just take a bit more work.

**I already have a site on Squarespace or Wix — can I rebuild it for free?** Yes. Paste the link (plus screenshots and your photos/text if it's hard for the agent to read) and the skill will use your current site as the design and content reference, then recreate it as a clean custom site on Cloudflare for $0. Expect a close style match, not a pixel-perfect copy — some builder features (stores, forms, member logins, booking) may need alternatives. Don't cancel your current plan until you've checked the new site and moved your domain.

**Can I go beyond a simple static site later?** Yes — this is a starting point. The same Astro + Cloudflare setup can grow into a more open-ended personal site with animations, interactive visuals, a contact form (a small serverless function + email service), analytics, and more. See an example at <https://bensterne.com> (source: <https://github.com/bensterne/ben-site>). Some extras need a little server code or third-party accounts — ask the agent when you're ready.

**Will this stay free forever?** Cloudflare's free plan, OpenCode's free models, and registrar prices can change. The repo links to the official pages so you can check before relying on anything.

## Repository layout

```
README.md                  You are here
CHECKLIST.md               One-page printable to-do list
opencode.json              Registers the skill when you open this repo in OpenCode
LICENSE                    MIT
skills/free-website-skill/
  SKILL.md                 The guided workflow the AI follows
  references/
    domains.md             Registrars, prices, renewals, connecting a domain
    deploy.md              Cloudflare login, deploy, custom domain, auto-deploy, troubleshooting
    limits.md              What's free, the limits, and when to re-check
    cms-emdash.md          EmDash browser CMS setup, editing, and limits
```

Contributions welcome — especially re-verifying prices and free-tier limits, testing the workflow on a clean machine, and improving the site-building and design guidance. Please update the "checked" dates when you verify numbers.

## License

[MIT](LICENSE)
