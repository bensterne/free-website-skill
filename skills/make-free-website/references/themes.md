# Free themes: defaults by site type, curated options, directories, and vetting

The skill asks one question — what kind of site is it? — then starts from the default theme for
that type. Alternatives are here if the user asks to see more, sends their own theme link, or
their inspiration points elsewhere. Everything in the curated list is MIT-licensed, free, and
maintained (checked December 2026). Always verify before adopting — themes age.

## Default theme by site type

| Site type | Default | Demo |
| --- | --- | --- |
| Personal homepage | **Custom minimal** — agent builds a clean simple page (no theme) | — |
| Portfolio | **AstroWind** | <https://astrowind.vercel.app/> |
| Blog / writing | **Astro Paper** | <https://astro-paper.pages.dev/> |
| Small business / landing page | **AstroWind** | <https://astrowind.vercel.app/> |

Tell the user in one sentence what you're starting from and that everything can be changed. Don't
make them pick a theme unless they ask.

## Curated options (if the user asks for alternatives)

Show 2–3 fitting alternatives with live demo links, plus the directories below for browsing.

| Theme | Best for | Demo | Repo | Posts folder | Key frontmatter |
| --- | --- | --- | --- | --- | --- |
| **Astro Paper** | Writing, blogs. Clean, fast, accessible; search, tags, dark mode, RSS, OG images. Astro 7. | <https://astro-paper.pages.dev/> | <https://github.com/satnaing/astro-paper> | `src/content/posts/` (`.md`/`.mdx`) | `title`, `description`, `pubDatetime` (ISO date), `draft` (optional), `tags` (optional) |
| **Astro Cactus** | Blogs and short notes. Simple, typography-first. Astro 7. | <https://astro-cactus.chriswilliams.dev/> | <https://github.com/chrismwilliams/astro-theme-cactus> | `content/posts/` and `content/notes/` | `title`, `description`, `publishDate`, `draft`, `tags` (optional); optional `coverImage: { alt, src }` |
| **AstroWind** | Landing pages, small business sites, portfolios with a blog. Tailwind. Astro 7. | <https://astrowind.vercel.app/> | <https://github.com/arthelokyo/astrowind> | `src/data/post/` (`.md`/`.mdx`) | `title`, `excerpt`, `publishDate`, `draft` (optional), `image` (optional) |
| **Custom minimal** | Simple personal pages where a theme is overkill. | — | — | add if requested | title, description, date, draft |

Also good but less beginner-friendly (optional mention if the user wants more):

- **Firefly** — pretty, feature-rich blog (<https://github.com/CuteLeaf/Firefly>, demo <https://firefly.cuteleaf.cn/>); posts in `src/content/posts/`, but it has many extra features and its docs are mostly in Chinese. Only suggest if the user wants that aesthetic. Note its frontmatter uses `published` and `draft`.

For every theme, the authoritative source of content paths and frontmatter is its
`src/content.config.ts` (or `content.config.ts`) and `README.md` — re-check them after cloning.

## Directories: let the user browse

Share these links when the user wants to browse:

- **Astro official themes directory — free only:** <https://astro.build/themes/1/?price%5B%5D=free>
  Add a category with `&categories%5B%5D=blog`, `&categories%5B%5D=portfolio`, `&categories%5B%5D=landing-page`, or `&categories%5B%5D=docs` (example: <https://astro.build/themes/1/?price%5B%5D=free&categories%5B%5D=blog>). The directory mixes paid and free listings, and "free" entries can still promote paid services — check each one.
- **GitHub topic `astro-theme`:** <https://github.com/topics/astro-theme> (look for MIT/OSS licenses, recent commits, and stars as a rough signal).
- **Awesome Astro:** <https://github.com/one-aalam/awesome-astro> (community-curated list of resources and templates).

If the user pastes a theme link or names one, vet it before building.

## Vetting a user-suggested theme

Run through this list; if it fails, explain the problem in one plain sentence and offer the closest free alternative.

1. **License:** there is a `LICENSE` file and it allows free use (MIT, Apache-2.0, BSD, GPL for a personal site, etc.). No "free demo, paid license" or "personal use only, no edits".
2. **Maintained:** the repository isn't archived and has commits within roughly the last 12 months.
3. **Current framework:** `package.json` targets a current Astro major (v7 as of December 2026). Install and build it before promising anything.
4. **No paid services required:** doesn't need a paid CMS, Netlify/Vercel-only features, a paid form service, or accounts/API keys to render.
5. **No tracking or sneaky links:** check the layout for remote analytics, ads, affiliate/referral links, or injected scripts. Remove any before previewing.
6. **Content suitable for a free CMS:** posts live as Markdown/MDX files with frontmatter (usually via a content collection `glob()` loader), not in a hosted database. If posts are stored in a proprietary CMS, Obsidian won't work — say so.
7. **Quality:** mobile layout works, text is readable, contrast is decent, images have alt text, keyboard navigation works.

Useful check:

```bash
npx degit <owner>/<repo> /tmp/theme-check
cd /tmp/theme-check
cat package.json LICENSE README.md
npm install && npm run build
grep -rniE "analytics|googletagmanager|plausible|formspree|netlify|vercel|affiliate" src/ public/ 2>/dev/null | head -20
```

(If a theme contains demo content that fails to build, look at the error — often a demo image or MDX import that's removable.)

## Adopting a theme

1. Get the files into `~/sites/<slug>`:
   - `npx degit <owner>/<repo> ~/sites/<slug>` (downloads the default branch without `.git`)
   - Fallback: download the repo's ZIP/archive, extract, or `git clone --depth 1` then delete `.git`.
2. Keep `LICENSE` (MIT requires keeping the copyright notice). Never copy in the theme author's `.git` folder.
3. Read `README.md` and the theme's config files, then make it the user's:
   - set `name` in `package.json` to the site slug;
   - site title, description, author/owner, site URL, navigation, footer, contact/social links;
   - logo, avatar, favicon, hero image, accent colors, fonts;
   - delete demo posts and images the user doesn't need;
   - remove the theme author's social links, sponsor buttons, or "built with" links unless appropriate, and any tracking.
4. Add Cloudflare config (`cf` dev dependency + `cloudflare.config.ts`, see `SKILL.md` Phase 4).
5. `npm install` and `npm run build`; make sure it passes before customizing content.
6. When posts/CMS are wanted, align the post template with the theme's actual frontmatter schema (`references/cms-obsidian.md`).

## Inspiration screenshots or reference sites

Users can share an image or link of a look they love — attached in chat, placed in their website folder before starting (e.g. `inspiration.png`), or as a link to a site. Treat it as style guidance, not a design to clone:

- **If the model can't read images**, say so and ask for a short description (colors, mood, layout); offer a vision-capable model if they want you to look at the screenshot. Never claim to have seen it.
- **For a link**, try fetching the page (and its CSS) to read colors, fonts, and layout. Many modern sites render with JavaScript and may look empty to a fetch — if so, ask for a screenshot or a plain description instead of guessing. Don't bypass logins, paywalls, or bot protection.
- **For a file in the folder**, check whether it's a design reference or content to use (logo, photo); ask if unclear.
- **Extract the transferable parts:** color palette (pick actual hex values), fonts/typography feel, spacing/density, imagery style, and layout structure (hero, navbar, cards, footer, section order).
- **Match to a free starting point:** pick the vetted theme whose structure is closest, or go custom minimal if the reference is simple or doesn't fit any theme. Trying to force a complex custom layout into an unsuitable theme causes brittle overrides — prefer a theme that's already close.
- **Adapt, don't clone:** change the theme's color tokens, fonts, spacing, and section order in Phase 5. Don't copy the reference's logo, brand name, photos, copy, or code. The user's own content and license-free images stay.
- **Set expectations once:** "close match in style, not an exact pixel copy" — and re-check mobile and accessibility after restyling (contrast especially, since borrowed palettes can be low-contrast).

## Custom minimal design (no theme)

When the user wants something simple or no theme fits:

- Plain Astro with a shared layout (`BaseLayout.astro`), CSS custom properties for color/type, one webfont or system fonts.
- Pages from the brief; nav and footer in the layout; `404.astro`.
- Content collection `blog` (glob loader) only if the user wants posts.
- Prioritize readable typography, spacing, contrast, and mobile behavior over decoration.
