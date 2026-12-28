# Domains: buying, pricing, and connecting

A domain is the only thing that can cost money. Everything else stays free. Prices below are
USD and were checked **December 2026** — confirm the price at checkout before telling the user
a number.

## Start free

Every Cloudflare Worker gets a free address like `https://your-site.your-subdomain.workers.dev`.
Use it to launch first. A custom domain can be added later without rebuilding the site.

## Where to buy

### Cloudflare Registrar (recommended for simplicity)

- Sells at cost: no markup on registration, transfer, or renewal; auto-renew at cost.
- Same account as the hosting, so adding the custom domain is mostly clicking through the dashboard. The domain is automatically a Cloudflare zone using Cloudflare DNS.
- Includes free WHOIS redaction, free DNS, free SSL, one-click DNSSEC.
- Limitations to know:
  - Domains must use Cloudflare nameservers (you can't switch to another DNS provider while at Cloudflare Registrar) — fine for this setup.
  - Needs a verified account email and a billing profile; a `.com` runs roughly $10–12/year at cost (what the registry + ICANN charge).
  - After purchase, ICANN emails a registrant verification link. If it isn't confirmed, the domain can be put on hold — tell the user to click it.
  - No internationalized (Unicode) domain names.
- Register: <https://cloudflare.com/products/registrar/> or the dashboard link <https://dash.cloudflare.com/?to=/:account/registrar/register>
- Docs: <https://developers.cloudflare.com/registrar/get-started/register-domain/>

### Porkbun (good alternative)

- Prices checked Dec 2026: `.com` from **$11.81/year**, `.org` from **$7.98/year** (all prices include ICANN fees).
- Free WHOIS privacy, free email forwarding (up to 20), free URL forwarding, free SSL; easy management.
- Because hosting is on Cloudflare Workers, use Cloudflare's free DNS: add the domain to Cloudflare (see below) and change the nameservers at Porkbun to the ones Cloudflare gives you.

### First-year bargains (be careful)

Some extensions are very cheap the first year and expensive to renew:

- `.xyz`: ~$2.04 first year → renews around **$14.21/year**
- `.online`: ~$1.96 first year → renews around **$28.84/year**

Look at the renewal price before recommending one. Only recommend if the user wants a cheap short-term address or doesn't mind the renewal. Also avoid "premium" domains (priced in the hundreds/thousands) and never pay for WHOIS privacy, SSL, or hosting add-ons.

## Picking a name

- Short, easy to say and spell over the phone; all lowercase; avoid hyphens and numbers if possible.
- Match the site: personal name (`janedoe.com`), project name, or what they do (`joesplumbing.com`).
- Check availability at Cloudflare Registrar or Porkbun search. Suggestions: try `.com` first; `.org`, `.me`, `.dev`, `.studio`, `.blog` are reasonable alternatives depending on purpose.
- Don't promise a name is available — check live with the user or have them search.

## Connecting a domain to Cloudflare Workers (agent guidance)

The user must be signed in to Cloudflare in their own browser. Don't ask for their password.

### If bought at Cloudflare Registrar

1. The domain is already a zone in their Cloudflare account.
2. In the Cloudflare dashboard: **Workers & Pages** → select the site's Worker → **Settings** → **Domains & Routes** → **Add** → **Custom domain**.
3. Enter the domain (e.g. `example.com`), confirm, and wait for the certificate/DNS to show as active (usually a minute or two).
4. Repeat for `www.example.com` so both work (simplest for beginners). Alternatively set up a redirect from one to the other with a Redirect Rule.
5. Point the site at the domain: for a static site, update `site` in the Astro config to `https://example.com`, rebuild, and redeploy (`npx cf deploy`). For an EmDash site, the domain connection is enough — deploy if the template puts domains in config — and complete (or finish) the EmDash admin setup on the new domain; passkeys only work on the hostname where they were created. Verify with `curl -I https://example.com` and by opening it in a browser.

### If bought elsewhere (e.g. Porkbun)

Option A — move DNS to Cloudflare (needed for Workers custom domains):

1. In Cloudflare dashboard, choose **Add a site / Add a domain**, enter the domain, pick the **Free** plan. Cloudflare shows two nameservers (like `anna.ns.cloudflare.com`).
2. At the registrar (e.g. Porkbun → domain → **Authoritative Nameservers**), replace the existing nameservers with Cloudflare's. Save.
3. Wait for Cloudflare to mark the zone **Active** (minutes to a few hours, occasionally up to 24 hours).
4. Then follow the **Domains & Routes → Add → Custom domain** steps above for `example.com` and `www.example.com`.
5. Point the site at the domain as above (static: update `site` in the Astro config; EmDash: set `EMDASH_SITE_URL` to the final domain before setup or run the EmDash setup on it), rebuild/redeploy if needed, verify HTTPS.

Notes:

- Custom domains on Workers require the domain's DNS to be managed by Cloudflare, so pointing a CNAME at `workers.dev` from another DNS provider is not the path to recommend.
- EmDash sites: connect the custom domain before completing the EmDash setup wizard so the admin passkey is tied to the final address (or set `EMDASH_SITE_URL` to it before setup). Changing domains later means signing in on the old address and adding a new passkey.
- If Cloudflare shows "pending" for a long time, check: nameservers actually changed at the registrar, the zone is Active in Cloudflare, the domain hasn't expired, and the ICANN verification email was confirmed.
- HTTPS certificates are issued automatically and free.

## After it works

- Record in `SITE.md`: domain, registrar, purchase date, auto-renew on/off, renewal price, and renewal date.
- Remind the user: keep auto-renew on (or set a calendar reminder a month before expiry); domains can be lost quickly if they lapse.
- If the user wants email at their domain: Cloudflare Email Routing can forward mail to an existing inbox for free; a full mailbox is a separate (usually paid) service.
