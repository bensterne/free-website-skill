# What's free, what the limits are, and what isn't included

Snapshot checked **December 2026**. Free tiers and prices change — when a number matters to
the user, open the official link and confirm before quoting it.

## Hosting — Cloudflare Workers free plan

| Item | Free allowance | Why it matters here |
| --- | --- | --- |
| Static asset requests (static site) | **Free and unlimited** | Every page, image, CSS, and JS file is a static asset. A static site does not hit the request cap. |
| Storing static assets | **No additional charge** | Your built site lives on Cloudflare's network at no cost. |
| Worker script requests | 100,000 per day (then error 1027) | Applies to server-side code — including **EmDash sites**, where every page view and admin action counts. An assets-only static site never invokes the Worker script. |
| Workers Builds (GitHub auto-deploy) | 3,000 build minutes/month, 1 concurrent build, 20-min timeout | Enough for a personal site rebuilding many times a day. |
| Custom domains + HTTPS | Included on the free plan | Add your own domain at no hosting cost. |
| Credit card | Not required for a static site | EmDash uses R2 for media; Cloudflare may ask for a payment method on file to enable R2 (still $0 within the free allowance). |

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

## Editing your site — EmDash CMS (optional, built for Astro on Cloudflare)

| Item | Details |
| --- | --- |
| EmDash | Open-source CMS for Astro (stable core). Admin panel at `/_emdash/admin/`: edit pages/posts, upload media, publish, schedule posts. Runs as a Cloudflare Worker with D1 (content), R2 (media), KV (sessions), Images, and a Cron Trigger. $0 inside Cloudflare's free allowances. |
| Workers Free cap | 100,000 requests/day and 10 ms CPU per request. Every page view and admin action counts. Over the cap returns error 1027 until the UTC daily reset. |
| D1 Free | 5 million rows read/day, 100,000 rows written/day, 5 GB storage total (10 databases). |
| R2 Free | 10 GB-month storage, 1 million Class A (writes) and 10 million Class B (reads) per month. R2 may require a payment method on file to enable (still $0 within the allowance). |
| KV Free | 100,000 reads/day, 1,000 writes/day, 1 GB. |
| Images Free | 5,000 unique transformations/month; cached transforms continue, new ones fail after that. |
| Cron | Template schedule `* * * * *` = 1,440 invocations/day. |
| Not on the free plan | Sandboxed/marketplace plugins (Dynamic Workers — Workers Paid $5/month only), site import/export (needs Workers Paid CPU), bigger D1/limits, more co-editing headroom. Keep plugins off and never add billing. |
| Setup security | First person to finish the admin setup wizard becomes the administrator — do it right after deploying. Admin login uses a passkey tied to the site address; set up on the final custom domain (or set `EMDASH_SITE_URL` before setup). Keep `.env` (`EMDASH_ENCRYPTION_KEY`) private and backed up. |
| Trade-off | A static site is simpler and has no request/CPU caps. EmDash adds a browser dashboard at the cost of a small database/media store and daily/monthly free limits. |

Sources: <https://docs.emdashcms.com/> · <https://docs.emdashcms.com/deployment/cloudflare/> · <https://developers.cloudflare.com/workers/framework-guides/web-apps/emdash/> · <https://developers.cloudflare.com/workers/platform/pricing/> · <https://developers.cloudflare.com/d1/platform/pricing/> · <https://developers.cloudflare.com/r2/pricing/> · <https://developers.cloudflare.com/kv/platform/pricing/>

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
- **Editing tools inside the browser** — covered for basic editing by the optional EmDash CMS above (within its free-tier limits). Advanced features like sandboxed plugins or site import/export need Workers Paid ($5/month).

## Maintenance note for contributors

Prices, free-model lineups, and Cloudflare plan limits change often. When updating, re-check the
official links above and change the "checked" date in this file, `README.md`, and `domains.md`
as appropriate.
