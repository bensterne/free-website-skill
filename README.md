# Make a website that costs $0 to run

You can build a personal website, portfolio, blog, or small business site without paying
for hosting, software, or AI. The only thing that might cost money is a web address
(a domain name, usually about $10–12 a year). You can even start without one, using a
free Cloudflare web address.

No coding experience needed. You don't need to have used AI before. You'll open a
coding agent — any AI coding agent that supports skills works, such as Claude Code, Cursor,
or [OpenCode](https://opencode.ai) — add the **make-free-website** skill from this repo,
and ask it to build your site. It walks you through every step, asks you for your content and
preferences, and does the technical work. If you don't already pay for a coding agent, we
recommend OpenCode because of its generous free tier (free models, no account needed). The
steps below use OpenCode Desktop since it's free and easy to start with.

**The stack:** [Astro](https://astro.build) (website builder) · [Cloudflare Workers free plan](https://workers.cloudflare.com/) (hosting) · [OpenCode free models](https://opencode.ai) (the AI that builds it with you) · optional [Obsidian](https://obsidian.md) (free writing app, used as your simple CMS).

Everything is free except the optional domain: hosting, HTTPS, the AI, and the editing setup cost $0. Details on free limits and what isn't included: [skills/make-free-website/references/limits.md](skills/make-free-website/references/limits.md). Prices and free limits last checked **December 2026**.

## Your to-do list

A condensed copy is in [CHECKLIST.md](CHECKLIST.md) if you want to print it or paste it into your notes.

1. **Open your coding agent.** If you do not pay for an AI coding agent, install [OpenCode Desktop](https://opencode.ai/desktop) — it's open-source and has a generous free tier. Otherwise, this skill works with all AI coding agents (Claude Code, Cursor, etc.).
2. **Pick a model.** If you're using OpenCode, open the model picker (in the terminal app, type `/models`) and choose the model you want to use. If available, we recommend **Muse Ember 1.1** (free, made by Meta (US), and the best free option for coding). If it's not offered in your region, **Nemotron 3.5 Lightning** (NVIDIA, US) is a good fallback — or pick any model marked **Free**; no account or API key is needed. If you're using another agent, just use your usual model.

   Other free options, if you're curious: **DeepSeek V4.1 Flash 1214** is the strongest coder but is made in China. **SubQ Savant 1.4** (US) is capable but slow. **Big Pickle**, **Iceman**, and **Flint 1.1** are stealth models whose maker isn't disclosed. **MiMo-V2.6-Flash** (Xiaomi) and **Hy4 flash** (Tencent) are Chinese. **Nemotron 3.5 Super VL** is NVIDIA's vision model — weaker at coding agents. Free models rotate, so names can change.
3. **Add the skill.** In OpenCode, just paste this message:
   > Add this skill to OpenCode: https://github.com/bensterne/make-free-website-skill
   
   Prefer a manual install? See [Install the skill for all projects](#install-the-skill-for-all-projects).
4. **Start the skill.** In the chat, paste the prompt with a sentence (or two) about the site you want:
   > Use the make-free-website skill to build me a website: [describe your site here]
   
   Not sure what you want yet? Ask for a demo instead — the skill picks a sensible style, fills it with sample content, and skips the questions:
   > Use the make-free-website skill to make me a demo website — I'll customize it later.
   
   The skill takes it from there: it checks your computer has what it needs (and helps you install Node.js if not), suggests free themes with live demos, and builds your site. You'll preview it in your browser at `localhost`.
5. **Create a free Cloudflare account when prompted.** The agent runs `npx cf auth login`, which opens your browser. Sign up at <https://dash.cloudflare.com/sign-up> if you don't have an account — the free plan needs no credit card. You sign in yourself; never share passwords or codes in chat.
6. **Publish.** The agent runs `npx cf deploy` and gives you a live link like `https://your-site.workers.dev`. Open it, check it on your phone, and tell the agent anything you want changed.
7. **Optional — get your own web address (domain).** Buy one from [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) (at cost) or [Porkbun](https://porkbun.com), then have the skill connect it. This is the only paid step. See [Where to buy a domain](#where-to-buy-a-domain).
8. **Optional — write posts yourself later with Obsidian.** The skill can put your site on GitHub, turn on automatic publishing, and walk you through setting up Obsidian as a free CMS. See [Editing your site with Obsidian](#editing-your-site-with-obsidian-free-cms).
9. **Making changes later.** Reopen the site folder in your coding agent and say what you want ("change the background to cream", "add a contact page"). If you set up GitHub, edits publish automatically; otherwise ask the agent to run `npx cf deploy` again.
10. **Keep your domain.** Domains renew automatically each year (about $10–12/yr for a `.com`). Put a reminder in your calendar. If you only use the free `workers.dev` address, there's nothing to renew.

### Terminal users

```bash
# Install OpenCode (macOS/Linux)
curl -fsSL https://opencode.ai/v2/install | bash
# or: brew install anomalyco/tap/opencode-v2

# Get this repo and start OpenCode inside it
git clone https://github.com/bensterne/make-free-website-skill.git
cd make-free-website-skill
opencode
```

Then pick a free model with `/models` and type a prompt from step 4.

### Install the skill for all projects

So the skill works no matter which folder you open in OpenCode, copy it to your OpenCode skills folder:

```bash
git clone https://github.com/bensterne/make-free-website-skill.git ~/make-free-website-skill
mkdir -p ~/.config/opencode/skills
cp -R ~/make-free-website-skill/skills/make-free-website ~/.config/opencode/skills/
```

Other AI coding agents that read `SKILL.md` files (for example Claude Code) can use the same folder copied into `~/.claude/skills/` or `.agents/skills/`.

## Free themes you can start from

The skill shows you options with live demos and applies the one you pick. Here are the free, open-source themes it recommends (all MIT licensed — free to use and modify, just keep the license file):

| Theme | Best for | Live demo | Where posts live |
| --- | --- | --- | --- |
| [Astro Paper](https://github.com/satnaing/astro-paper) | Writing and blogs — clean, fast, accessible, search and dark mode built in | <https://astro-paper.pages.dev/> | `src/content/posts/` |
| [Astro Cactus](https://github.com/chrismwilliams/astro-theme-cactus) | Blogs and short notes — simple, typography-first | <https://astro-cactus.chriswilliams.dev/> | `content/posts/` and `content/notes/` |
| [AstroWind](https://github.com/arthelokyo/astrowind) | Small business, landing pages, portfolios with a blog | <https://astrowind.vercel.app/> | `src/data/post/` |
| **Custom minimal** (built by the agent) | Simple personal pages where a theme would be overkill | — | Added on request |

Prefer to browse yourself? These directories list lots of free Astro themes:

- **Astro's official theme directory, filtered to free:** <https://astro.build/themes/1/?price%5B%5D=free> — add a category to narrow it down, e.g. `&categories%5B%5D=blog` or `&categories%5B%5D=portfolio`.
- **GitHub topic `astro-theme`:** <https://github.com/topics/astro-theme>
- **Awesome Astro (community list):** <https://github.com/one-aalam/awesome-astro>

Found one you like? Paste the link into OpenCode. The skill checks it first: free license, still maintained, works with the current Astro version, and has Markdown posts (so Obsidian works later). Some listings in directories are paid or only free in name — the skill will tell you if your pick won't work and suggest a free alternative. More detail: [skills/make-free-website/references/themes.md](skills/make-free-website/references/themes.md).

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
2. Asks a few plain questions and writes down a one-page brief.
3. Helps you pick a free theme — or builds a clean custom design.
4. Creates the Astro project, replaces demo content with yours, and gets it looking right.
5. Checks the build, links, mobile layout, accessibility, and page metadata.
6. Signs you in to Cloudflare (in your browser) and publishes the site for free.
7. Optionally helps you buy and connect a domain.
8. Optionally sets up GitHub auto-publishing and the Obsidian writing workflow.

Safety notes: the agent never needs your passwords, login codes, or card details — you type those into your own browser. It won't buy anything or change to a paid plan without asking you first. Your files stay on your computer.

## FAQ

**Do I need to know how to code?** No. The agent runs the commands and edits the files; you describe what you want and review the result.

**Do I need a terminal?** No. OpenCode Desktop and its built-in browser flow are enough. Terminal instructions are here for people who prefer them.

**Do I need GitHub?** Only for automatic publishing and the Obsidian CMS. Without GitHub you can still edit by asking OpenCode and running the deploy command.

**What if I run out of free AI requests?** Free models have daily limits. Switch to another free model in the model picker, or try again later. Hosting is unaffected. OpenCode also has an optional $10/month plan; it's not required.

**Can I sell things, have logins, or run a big database on this?** Not by default — this setup is for mostly-static sites (pages, portfolios, blogs). Static file requests are unmetered and free, which is why it stays $0. If you need server-side features later, the skill explains the limits and options.

**Do I need paid Obsidian Sync?** No. GitHub is the sync; Obsidian itself is free, including for business use.

**What if I want to change themes later?** Ask the agent. Simple tweaks (colors, fonts, layout) are quick; switching themes means moving your content, which the agent can help with.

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
    themes.md              Curated free themes, directories, and how to vet a theme
    domains.md             Registrars, prices, renewals, connecting a domain
    deploy.md              Cloudflare login, deploy, custom domain, auto-deploy, troubleshooting
    limits.md              What's free, the limits, and when to re-check
    cms-obsidian.md        GitHub + Workers Builds + Obsidian CMS walkthrough
```

Contributions welcome — especially re-verifying prices and free-tier limits, testing the workflow on a clean machine, and adding more vetted free themes. Please update the "checked" dates when you verify numbers.

## License

[MIT](LICENSE)
