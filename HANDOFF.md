# Pack 300 Website: How-To & Handoff Guide

For whoever maintains mustangpack300.org next. **No coding or installs are needed for routine updates.**

---

## The 30-second version

- **What:** A static website built with [Hugo](https://gohugo.io). Pages are plain Markdown text files.
- **Where it lives:** GitHub repo `jcarter345/MustangPack300`, published free by **GitHub Pages**.
- **How it updates:** Any change saved to the `main` branch is rebuilt and live in about 1–2 minutes. No upload step.
- **Cost:** $0 hosting. Only the domain name (Namecheap) renews yearly.

---

## Accounts to hand over

These are what a new maintainer actually needs. Transfer them, or add the new person, **before** the old maintainer steps away.

| Account | What it controls | How to hand off |
| --- | --- | --- |
| **GitHub** repo `jcarter345/MustangPack300` | Site content and hosting | Settings → Collaborators → add the new person. Long term: transfer the repo to a pack-owned GitHub account or organization (Settings → Transfer). |
| **Namecheap** | Domain `mustangpack300.org`, DNS, and the `cubmaster@` email forward | Namecheap → Domain → *Push domain* to a pack-owned Namecheap account. Note the renewal date and turn on auto-renew. |
| **Google Calendar** | The events calendar shown on the Events page | Share the calendar with the new maintainer ("Make changes and manage sharing"). |
| **BeAScout / my.Scouting.org** | Registration link and pack listing | Managed by the Key 3 through Scouting America, not by the website. |

> Tip: keep these on a **pack-owned email account** (e.g. a shared Gmail), not someone's personal email, so the next handoff is just a password change.

---

## Common tasks (all from the GitHub website)

### Edit a page
1. Go to the repo on github.com and open the file (table below).
2. Click the **pencil icon** (Edit).
3. Make your change. It's Markdown: `**bold**`, `- bullet`, `[link text](https://...)`.
4. Click **Commit changes** → commit directly to `main`.
5. Wait ~2 minutes and refresh the site. Check progress under the **Actions** tab (green check = live).

| To change... | Edit this file |
| --- | --- |
| About page, leadership table, meeting info | `content/about/_index.md` |
| Costs & dues | `content/costs/_index.md` |
| FAQ | `content/faq/_index.md` |
| Events page intro | `content/events/_index.md` |
| Reference links | `data/references.yaml` |
| Address, meeting time, contact email, BeAScout link, entrance directions, map | `hugo.toml` (the `[params]` section) |

### Post a news item
1. Open `content/posts/` → **Add file** → **Create new file**.
2. Name it like `pinewood-derby-2027.md` and paste:
   ```
   ---
   title: "Pinewood Derby 2027"
   date: 2027-01-15
   draft: false
   ---
   Short summary shown on the home page.
   <!--more-->
   The rest of the post.
   ```
3. Commit to `main`.

### Add or swap a photo
1. Open `static/images/` → **Add file** → **Upload files**. Keep photos under ~500 KB (resize phone photos first).
2. Reference it in a page as `![Description of the photo](/images/your-file.jpg)`.
3. Only post photos of Scouts with parent permission and **no full names** attached.

### Change the Cubmaster / contact email
- The site shows `cubmaster@mustangpack300.org`. That is a Namecheap forward. Change **where it forwards** in Namecheap (Domain List → Manage → Redirect Email). No website change needed.
- Update the name in the leadership table in `content/about/_index.md`.

### Update the entrance directions or map
- Text: `entrance_note` in `hugo.toml`.
- Map: `map_embed_url` in `hugo.toml`. To change it, open Google Maps → find the spot → **Share** → **Embed a map** → copy the `src="..."` URL.

---

## If something breaks

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Change isn't showing | Build still running, or failed | **Actions** tab. Red X → click it to read the error (usually a typo in the `---` header of a page). Fix the file and commit again. |
| Whole site down / "domain not found" | Domain expired, or DNS changed | Check Namecheap renewal and DNS records. Repo **Settings → Pages** should show the custom domain `mustangpack300.org`. |
| Undo a bad change | — | Open the file → **History** → pick the good version → copy its text back in, or ask a GitHub-savvy parent to revert the commit. Nothing is ever truly lost. |

---

## Working on your computer (optional)

Only needed for big layout or style changes.

1. Install Hugo **extended** (Windows: `winget install Hugo.Hugo.Extended`) and Git.
2. Clone the repo, then run `serve.bat` and open http://localhost:1313 for a live preview.
3. Commit and push to `main` to publish. See `README.md` for site structure.

---

## Hosting & scalability

The site is plain HTML files served from GitHub's global CDN. There is no server or database to maintain, patch, or get hacked.

GitHub Pages limits (free):
- **1 GB** total site size (we use a few MB; photos are the only thing that grows)
- **~100 GB/month** bandwidth soft limit: roughly 50,000–100,000 page views a month. A pack site sees a tiny fraction of that, even during recruiting season.
- **~10 builds/hour** soft limit. Only matters if someone commits dozens of edits in a row.

If the pack ever outgrows it or wants to leave GitHub, the same files deploy unchanged to GitLab Pages, Netlify, or Cloudflare Pages (all free tiers). Only the DNS records in Namecheap would change.
