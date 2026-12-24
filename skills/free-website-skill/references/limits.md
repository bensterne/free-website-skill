# What's free, what the limits are, and what isn't included

Snapshot checked **December 2026**. Free tiers and prices change — when a number matters to
the user, open the official link and confirm before quoting it.

## Hosting — Cloudflare Workers free plan

| Item | Free allowance | Why it matters here |
| --- | --- | --- |
| Static asset requests | **Free and unlimited** | Every page, image, CSS, and JS file is a static asset. Your site does not hit the request cap. |
| Storing static assets | **No additional charge** | Your built site lives on Cloudflare's network at no cost. |
| Worker script requests | 100,000 per day (then 429 errors) | Only applies if you add server-side code. An assets-only site never invokes the Worker script unless you add `run_worker_first`. |
| Workers Builds (GitHub auto-deploy) | 3,000 build minutes/month, 1 concurrent build, 20-min timeout | Enough for a personal site rebuilding many times a day. |
| Custom domains + HTTPS | Included on the free plan | Add your own domain at no hosting cost. |
| Credit card | Not required for the free plan | Sign-up needs only an email. |

Sources: <https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/> · <https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/> · <https://developers.cloudflare.com/workers/platform/pricing/>

## AI builder — OpenCode

| Item | Details |
| --- | --- |
| Free models | OpenCode offers models that are free to use, **no account needed**. Pick one in the model picker (click the model name in the chat box in OpenCode Desktop, or type `/models` in the terminal app). |
| Limits | Free models have daily request limits and the lineup changes over time; most are "limited time" previews. If one is exhausted or removed, switch to another free model or try later. |
| Paid options (optional) | OpenCode Go ($10/month) or bringing your own provider key/subscription; never required for this workflow. |
| Privacy | Don't paste secrets, passwords, or card details into chat. Free models differ in retention/training terms and some log requests — see below and the models page. |

**Free models as of December 2026 — examples; the list rotates, so check the picker:**

| Model | Maker | Notes for this workflow |
| --- | --- | --- |
| **DeepSeek V4.1 Flash 1214** | DeepSeek (CN) | **Recommended default.** Strongest coding scores among the free models; zero retention, not used for training. |
| **Muse Ember 1.1** | Meta (US) | **US-made alternative.** Strong coding/agent scores; only offered in some regions; data retained 30 days, not used for training. |
| **Nemotron 3.5 Lightning** | NVIDIA (US) | **Fallback if neither is listed.** Fast small model; fine for simple sites, less reliable on long multi-step coding; NVIDIA trial endpoint logs requests (don't send confidential data). |
| SubQ Savant 1.4 | Subquadratic (US) | Capable coder; slow; has its own daily request limit; requests retained and may be reviewed for misuse. |
| Nemotron 3.5 Super VL | NVIDIA (US) | Vision-focused model; weak on agentic coding tests; trial endpoint logs requests. |
| MiMo-V2.6-Flash | Xiaomi (CN) | Mid-tier coding; not listed in OpenCode's retention exceptions (standard zero-retention applies). |
| Hy4 flash | Tencent (CN) | Small/fast; weak on coding-agent benchmarks. |
| Big Pickle, Iceman, Flint 1.1 | Undisclosed (stealth) | Unknown origin. Data may be used to improve the model during the free period. |
| Tidepool Alpha Free | Undisclosed (stealth) | Unknown origin. Data is retained and used to improve the model during the free period. |
| Jev 1.13 Free | Unknown | Decision model (typed answers), not a chat/coding model — skip for building sites. |

Sources: <https://opencode.ai/> · <https://opencode.ai/docs/models/> · <https://opencode.ai/docs/console/models/>

## Writing/editing — Obsidian + GitHub + Obsidian Git

| Item | Details |
| --- | --- |
| Obsidian | Free to use (including personal and commercial use). Optional paid Sync/Publish services exist but are **not needed** — GitHub is your sync. |
| Obsidian Git community plugin | Free and open source (MIT). Lets Obsidian commit and push your vault to GitHub on a schedule or on demand. |
| GitHub | Free accounts include unlimited public and private repositories. Workers Builds can connect either. |
| Workers Builds | See the 3,000 free minutes/month above. |

Sources: <https://obsidian.md> · <https://github.com/Vinzent03/obsidian-git> · <https://github.com/pricing>

## Domains — the only possible cost

| Registrar | Typical `.com` | Notes |
| --- | --- | --- |
| Cloudflare Registrar | At cost, roughly $10–12/year | No markup, renews at cost, free WHOIS redaction, integrates directly with Workers. |
| Porkbun | From $11.81/year | Free WHOIS privacy, email forwarding, URL forwarding. |
| Free option | `your-site.workers.dev` | $0, works immediately, no renewal. |

See `domains.md` for renewals and first-year-bargain warnings. Always confirm prices at checkout.

## Other free things this setup uses

- **Astro** — open source (MIT).
- **HTTPS certificates** — automatic and free through Cloudflare.
- **DNSSEC / DNS / CDN protection** — included with Cloudflare's free DNS.
- **Cloudflare Web Analytics** — free, privacy-first page analytics can be added with a small script if the user asks (verify current setup steps before adding).

## Not included (be honest about scope)

- **Hosting a full email inbox** at your domain usually costs money. Cloudflare Email Routing can forward mail to an existing inbox for free; a real mailbox is a separate paid service.
- **Online shops, logins, payments, comment systems, or large databases** need server-side code or third-party services. Static hosting stays free, but those add-ons may have their own free tiers or costs — research current terms before recommending one.
- **Contact forms** on a static site need a third-party form service (some have free tiers) or a simple `mailto:` link. Don't add one without checking its current free limits and privacy policy.
- **Large video/media libraries** — keep images compressed; for heavy media use a service designed for it (limits vary).
- **Editing tools inside the browser** — the free CMS here is local (Obsidian + Git). There are free web-based git CMS options, but they're out of scope unless the user asks.

## Maintenance note for contributors

Prices, free-model lineups, and Cloudflare plan limits change often. When updating, re-check the
official links above and change the "checked" date in this file, `README.md`, and `domains.md`
as appropriate.
