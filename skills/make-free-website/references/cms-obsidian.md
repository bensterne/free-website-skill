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

Find the theme's real posts setup — don't assume paths. Read the theme's `src/content.config.ts`
(or `content.config.ts`), its config files, and its README.

| Theme | Posts folder | Typical frontmatter | Draft filtering |
| --- | --- | --- | --- |
| Astro Paper | `src/content/posts/` | `title`, `description`, `pubDatetime`, optional `tags`, optional `draft` | Built in (`draft` hidden in production) |
| Astro Cactus | `content/posts/` (notes in `content/notes/`) | `title`, `description`, `publishDate`, optional `tags`, optional `draft`, optional `coverImage` | Built in (`draft` filtered in production) |
| AstroWind | `src/data/post/` (MDX) | `title`, `excerpt`, `publishDate`, optional `draft`, optional `image` | Built in |
| Custom minimal blog | create `src/content/blog/` if missing | `title`, `description`, `pubDate`, `draft` | Add if missing |

Tasks:

1. Confirm the collection uses Astro's `glob()` loader over local Markdown/MDX files. If the theme fetches content from a hosted CMS or stores posts in code files, either adapt it to a local Markdown collection or explain that Obsidian won't fit this theme and offer the closest theme that supports it.
2. Make sure a **draft** field exists and is filtered out in production, e.g.:
   ```ts
   getCollection('blog', ({ data }) => (import.meta.env.PROD ? data.draft !== true : true));
   ```
3. Add a sample post so the user sees how it looks, and confirm a post with `draft: true` doesn't appear in `npm run build` output.
4. **Images:** test that a relative Markdown image inside a post works in a production build. Standard pattern:
   ```md
   ![Alt text describing the image](./images/my-photo.jpg)
   ```
   with the file at `posts-folder/images/my-photo.jpg`. If the theme/schema can't handle relative images in Markdown bodies, either fix the rendering or document a different working path (e.g. `public/images/`) in the template. Keep the attachment folder inside the posts folder so Obsidian's "subfolder under current folder" setting puts new images next to posts.
5. **Create the post template at `templates/blog-post.md`** (repo root, *outside* the content folder so Astro doesn't treat it as a post). Match the theme's exact schema, e.g. for Astro Paper:

   ```md
   ---
   title: "Your post title"
   description: "One sentence shown in previews and search results."
   pubDatetime: 2026-12-21T10:00:00Z
   tags:
     - notes
   draft: true
   ---

   Write your post here. Drag an image in to embed it.
   ```

   For Cactus use `publishDate` instead of `pubDatetime`; for AstroWind use `publishDate` + `excerpt` and save as `.mdx` if needed (if the theme only loads `.mdx`, name the template `blog-post.mdx` and tell the user). Keep default `draft: true` so a new post isn't published by accident, and tell the user to flip it to `false` when ready.

6. If the user's chosen theme has no posts section at all and they want a CMS, add a minimal blog collection (`src/content/blog/` + `src/content.config.ts` schema + `/blog` index + `/blog/[id]` page) before continuing — only if the user wants it.

### 2. Put the site on GitHub

The user needs a free GitHub account (<https://github.com>). You can guide them through the browser; they create the account and enter credentials themselves.

- Check `git --version`. If git isn't installed, use the **GitHub Desktop** route: have the user install GitHub Desktop (<https://desktop.github.com>), sign in, choose **Add local repository** → pick the site folder → create the initial commit → **Publish repository** (untick "Keep this code private" if they want it public; private works fine with Cloudflare too). GitHub Desktop bundles git and handles auth.
- If git is available:
  1. Confirm `.gitignore` includes `node_modules/`, `dist/`, `.astro/`, `.cloudflare/`, `.DS_Store`, `.env*`, `.obsidian/workspace*.json`, `.obsidian/plugins/obsidian-git/data.json`.
  2. `git init -b main` (if not already a repo), set `user.name`/`user.email` if missing (ask the user what name/email to use), `git add -A`, `git commit -m "Initial website"`.
  3. Create the GitHub repo (`gh repo create` if the GitHub CLI is authenticated, or have the user create an empty repo on github.com) and push (`git remote add origin … && git push -u origin main`).
- Before committing, double-check no tokens, `.env` files, or private notes are staged.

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
- How to create a post: Obsidian → New note in the posts folder → Command palette (`Ctrl/Cmd+P`) → "Templates: Insert template" → pick `blog-post` → write → set `draft: false` → save.
- How images are embedded (drag/drop; folder used).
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
- **Default location for new attachments:** "In subfolder under current folder" → name it `images`. (So an image dropped into a post lands in `<posts>/images/` next to the post.)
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
4. Open the live site and find the post (URL usually `/posts/<file-name>` or `/blog/<file-name>` — check the theme). Check it on a phone too.
5. If it doesn't appear: confirm `draft: false`, confirm the push arrived on GitHub (fresh commit), wait for the build to finish, check build logs.

### 5. Troubleshooting writes/builds

| Symptom | Fix |
| --- | --- |
| Build fails after adding a post | Most often frontmatter: wrap titles/descriptions containing `:` in quotes; use a valid date (`2026-12-21` or full ISO); keep every required field; check the exact field names in the template. Ask the agent to run `npm run build` locally and read the first error. |
| Image doesn't show | Make sure the image was saved inside the posts' `images` folder and referenced as `./images/<file>.jpg` (lowercase, no spaces). Re-check the path produced by Obsidian. |
| Post shows as draft / not live | Set `draft: false`. |
| Push rejected | Pull latest changes first (Obsidian Git: **Git: Pull**; GitHub Desktop: **Fetch origin → Pull**), then commit and push again. |
| Obsidian Git can't authenticate | Re-enter the token (repo-scoped, Contents read/write, not expired), or switch to GitHub Desktop (Option B). |
| Nothing deploys after push | Check Workers Builds is connected to the right repo/branch and the build log shows a new run; confirm Worker name matches `cloudflare.config.ts`. |
| Accidentally deleted a post | GitHub keeps history; restore the file from the repo (or ask the agent to recover it with git). |

### 6. Where the CMS fits with everything else

- Other pages (About, Home, portfolio entries) that aren't part of the posts collection still get edited via OpenCode: "change my About page to say…".
- Posts written in Obsidian are normal Markdown files, so the agent can also edit them later if asked.
- Optional: if the user ever wants to write from their phone without a laptop, GitHub's web editor or a web CMS can edit the same files — not required for this setup.
