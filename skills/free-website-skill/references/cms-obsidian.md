# Free CMS: write posts in Obsidian, publish with GitHub + Cloudflare

**How it works**

```
Obsidian (edit Markdown posts on your computer)
   → Git commit + push
GitHub (free private or public repo)
   → push triggers a build
Cloudflare Workers Builds (npx cf build → npx cf deploy --prebuilt)
   → live site updates in ~1–3 minutes
```

No database, no server, no subscription. Cost: **$0** (Obsidian, the Obsidian Git plugin,
GitHub, and Workers Builds' 3,000 free minutes/month). Optional paid Obsidian Sync is not needed.

Use this guide when the user wants to write/edit posts themselves. It has two parts: what **you**
(the agent) set up, and what the **user** clicks through with your guidance.

---

## Part A — Agent setup

### 1. Prepare the content folder

The site is built from scratch by the skill, so define a simple, standard posts collection and every site works the same way.

- **Posts folder:** `src/content/posts/` with Markdown files (`.md`).
- **Collection config** in `src/content.config.ts` using Astro's `glob()` loader:

  ```ts
  import { defineCollection } from 'astro:content';
  import { glob } from 'astro/loaders';
  import { z } from 'astro/zod';

  const posts = defineCollection({
    loader: glob({ base: './src/content/posts', pattern: '**/*.{md,mdx}' }),
    schema: z.object({
      title: z.string(),
      description: z.string(),
      pubDate: z.coerce.date(),
      tags: z.array(z.string()).default([]),
      draft: z.boolean().default(false),
    }),
  });

  export const collections = { posts };
  ```

- **Pages:** a `/posts` listing page (cards or a simple list of all published posts, newest first) and a `/posts/[id].astro` page using `getStaticPaths()` + `render(post)`. Newest-first sort by `pubDate`. URLs are `/posts/<file-name>`.
- **Drafts:** filter them out in production — in **both** the `/posts` listing page and `getStaticPaths()` in `/posts/[id].astro` (otherwise draft pages are still built and reachable by URL):
  ```ts
  getCollection('posts', ({ data }) => (import.meta.env.PROD ? data.draft !== true : true));
  ```
- Add a sample post (e.g. `hello-world.md`, with `draft: false`) so the user sees how it looks, and confirm a post with `draft: true` doesn't appear in `npm run build` output.
- **Images:** first test a relative Markdown image inside a post with a production build:
  ```md
  ![Alt text describing the image](./images/my-photo.jpg)
  ```
  with the file at `src/content/posts/images/my-photo.jpg`. If Astro resolves it in your setup (preferred), keep this standard and use the Part B attachment settings as written. If it doesn't, use the fallback consistently: images in `public/images/` referenced as `![Alt text](/images/my-photo.jpg)`, and in Part B set Obsidian's attachments to "In the folder specified below" → `public/images` (and note this in `WRITING.md`).
- **Post template** at `templates/blog-post.md` (project root, *outside* the content folder so Astro doesn't treat it as a post):

  ```md
  ---
  title: "{{title}}"
  description: "One sentence shown in previews and search results."
  pubDate: {{date:YYYY-MM-DD}}
  tags:
    - notes
  draft: true
  ---

  Write your post here. Drag an image in to embed it.
  ```

  Obsidian's Templates plugin fills in `{{title}}` and `{{date:YYYY-MM-DD}}` when the template is inserted, so each post gets its own date. If the Templates plugin isn't available, tell the user to update the title and date by hand. Keep `draft: true` by default so a new post isn't published by accident, and tell the user to flip it to `false` when ready. `z.coerce.date()` accepts a date (`2026-12-21`) or full ISO timestamp.

### 2. Put the site on GitHub

The user needs a free GitHub account (<https://github.com>). You can guide them through the browser; they create the account and enter credentials themselves.

- Check `git --version`. If git isn't installed, use the **GitHub Desktop** route: have the user install GitHub Desktop (<https://desktop.github.com>), sign in, choose **Add local repository** → pick the site folder → create the initial commit → **Publish repository** (untick "Keep this code private" if they want it public; private works fine with Cloudflare too). GitHub Desktop bundles git and handles auth.
- If git is available:
  1. Confirm `.gitignore` includes `node_modules/`, `dist/`, `.astro/`, `.cloudflare/`, `.DS_Store`, `.env*`, `!.env.example`, `.obsidian/workspace*.json`, `.obsidian/plugins/obsidian-git/data.json`.
  2. If the user dropped inspiration screenshots, reference images, or private notes in the site folder, move them out (or add them to `.gitignore`) **before** the first commit — don't push them to GitHub.
  3. `git init -b main` (if not already a repo), set `user.name`/`user.email` if missing (ask the user what name/email to use), `git add -A`, `git commit -m "Initial website"`.
  4. Create the GitHub repo (`gh repo create` if the GitHub CLI is authenticated, or have the user create an empty repo on github.com) and push (`git remote add origin … && git push -u origin main`).
- Before committing, double-check no tokens, `.env` files, inspiration screenshots, or private notes are staged.

### 3. Connect Workers Builds for auto-deploy

Follow the "auto-deploy" section of `deploy.md`:

- Cloudflare dashboard → **Workers & Pages** → the site's Worker → **Settings** → **Builds** → **Connect** → GitHub (grant access to this repo) → production branch `main`.
- Build command: `npx cf build`
- Deploy command: `npx cf deploy --prebuilt`
- Root directory: `/` (or the subfolder if the repo is a monorepo).
- Save, then make a trivial commit and push. Confirm a build starts (Deployments/build history) and the live site updates. If the Worker name in `cloudflare.config.ts` doesn't match the dashboard Worker name, the build fails — fix and push again.
- This requires no GitHub Actions and no extra secrets.

### 4. Write `WRITING.md` for the user

After setup, put a short `WRITING.md` in the site folder covering:

- Which folder posts live in (exact path), and the filename rule (e.g. `my-post-title.md`).
- How to create a post: Obsidian → New note in the posts folder → Command palette (`Ctrl/Cmd+P`) → "Templates: Insert template" → pick `blog-post` (it fills in the post title and today's date) → write → set `draft: false` → save.
- How images are embedded (drag/drop; which folder they go to and whether links use `./images/...` or `/images/...`).
- Which publishing method they chose (Obsidian Git plugin or GitHub Desktop) and the exact clicks/command.
- How to check the result: Cloudflare dashboard → Workers & Pages → project → Deployments, live URL, ~1–3 minutes.
- Common fixes: quote titles/descriptions containing `:`; use valid dates; don't delete required frontmatter fields (title, description, date); keep image filenames simple (lowercase, no spaces); run `npm run build` or ask the agent in OpenCode if a build fails.

---

## Part B — User setup checklist (walk them through, one step at a time)

### 1. Install Obsidian

1. Download from <https://obsidian.md> and install (Windows, macOS, Linux).
2. Open Obsidian → **Open folder as vault** → select the website folder (the one with `package.json` inside). If asked to trust the vault's plugins, allow it.

### 2. Obsidian settings

**Settings → Files & links**

- **Default location for new notes:** "In the folder specified below" → set to the posts folder (e.g. `src/content/posts`).
- **Default location for new attachments:** "In subfolder under current folder" → name it `images`. (So an image dropped into a post lands in `<posts>/images/` next to the post.) *Only if the agent used the `public/images` fallback instead:* choose "In the folder specified below" → `public/images`.
- **Excluded files:** add `node_modules`, `dist`, `.astro`, `.cloudflare` (keeps Obsidian fast and search-free of build/dependency files; hidden folders are skipped, but `node_modules` and `dist` are not hidden).
- **Turn OFF "Use [[Wikilinks]]"** — Astro needs standard Markdown links, not `[[Note Name]]`.
- **New link format:** "Relative path to file".

**Settings → Core plugins → Templates**

- Enable **Templates**; set **Template folder location** to `templates`.
- To use it in a new post: create a new note in the posts folder, open the command palette (`Ctrl/Cmd+P` on Windows/Linux, `Cmd+P` on macOS), run **Templates: Insert template**, pick `blog-post`.

**Settings → Editor** (optional): turn on spell check and readable line length.

### 3. Choose how to publish

**Option A — Obsidian Git plugin (automatic)**

1. Settings → **Community plugins** → **Turn off Restricted mode** → **Browse** → search for **Git** (by Vinzent03 / Obsidian Git) → **Install** → **Enable**. Only install this one plugin.
2. Authentication: Obsidian will need to push to GitHub.
   - Easiest: follow the plugin's prompt for HTTPS. When asked for a password, a GitHub password won't work — create a **fine-grained personal access token** at GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens: limit it to **this one repository**, give **Contents: Read and write**, set a short expiry (e.g. 90 days). The user pastes it into Obsidian's prompt, never into chat. On macOS the plugin can use the system keychain; don't commit tokens anywhere.
   - Alternative: SSH key setup — offer only if the user knows SSH.
3. Plugin settings: enable **auto pull on startup**; set **auto commit-and-sync** on an interval (e.g. every 10 minutes) or use the command palette action **Git: Commit-and-sync** when they finish writing.
4. Make sure `.obsidian/plugins/obsidian-git/data.json` is in `.gitignore` (it can contain the token/local auth settings) — add it before the first commit if the plugin is installed later.

**Option B — GitHub Desktop (manual, no token)**

1. Install GitHub Desktop from <https://desktop.github.com>, sign in with the GitHub account.
2. **Add local repository** → choose the website folder → **Add repository**.
3. When the user finishes writing in Obsidian: GitHub Desktop shows the changed files → type a short summary → **Commit to main** → **Push origin**.
4. Works on Windows/macOS, no tokens, and doubles as their GitHub backup tool. Slightly more clicks per post.

Pick whichever the user is more comfortable with. Both are free.

### 4. Test the whole loop

1. In Obsidian: create a new note in the posts folder, insert the `blog-post` template, set a real title and a one-line description, write a sentence, set `draft: false`, and save.
2. Publish with the chosen method (commit-and-sync, or Commit → Push in GitHub Desktop).
3. Open the Cloudflare dashboard → **Workers & Pages** → the site → **Deployments** and watch the new build (usually 1–3 minutes).
4. Open the live site and find the post (at `/posts/<file-name>`). Check it on a phone too.
5. If it doesn't appear: confirm `draft: false`, confirm the push arrived on GitHub (fresh commit), wait for the build to finish, check build logs.

### 5. Troubleshooting writes/builds

| Symptom | Fix |
| --- | --- |
| Build fails after adding a post | Most often frontmatter: wrap titles/descriptions containing `:` in quotes; use a valid date (`2026-12-21` or full ISO); keep every required field; check the exact field names in the template. Ask the agent to run `npm run build` locally and read the first error. |
| Image doesn't show | If images live next to posts, make sure the file is in `src/content/posts/images/` and referenced as `./images/<file>.jpg` (lowercase, no spaces). If the `public/images` fallback is in use, the file goes in `public/images/` and the link must be `/images/<file>.jpg`. Re-check the path Obsidian wrote. |
| Post shows as draft / not live | Set `draft: false`. |
| Push rejected | Pull latest changes first (Obsidian Git: **Git: Pull**; GitHub Desktop: **Fetch origin → Pull**), then commit and push again. |
| Obsidian Git can't authenticate | Re-enter the token (repo-scoped, Contents read/write, not expired), or switch to GitHub Desktop (Option B). |
| Nothing deploys after push | Check Workers Builds is connected to the right repo/branch and the build log shows a new run; confirm Worker name matches `cloudflare.config.ts`. |
| Accidentally deleted a post | GitHub keeps history; restore the file from the repo (or ask the agent to recover it with git). |

### 6. Where the CMS fits with everything else

- Other pages (About, Home, portfolio entries) that aren't part of the posts collection still get edited via OpenCode: "change my About page to say…".
- Posts written in Obsidian are normal Markdown files, so the agent can also edit them later if asked.
- Optional: if the user ever wants to write from their phone without a laptop, GitHub's web editor or a web CMS can edit the same files — not required for this setup.
