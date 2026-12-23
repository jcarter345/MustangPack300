# Cub Scout Pack 300 Website

Hugo-based static site for Pack 300.

> **New maintainer?** Start with [HANDOFF.md](HANDOFF.md).

## Quick Start

```
# Preview locally (live-reload)
serve.bat            # → open http://localhost:1313

# Build for production
build.bat            # → output goes to /public/
```

> **First time?** Hugo must be in your PATH. If `serve.bat` fails, re-open the terminal after the winget install, or run hugo via the full path.

---

## Adding a News Post

> The News page (`/posts/`) is turned off until the first post. When you publish one, delete the `build:` lines in `content/posts/_index.md`.

```
# From the site root:
hugo new posts/my-post-title.md
```

Edit the new file in `content/posts/my-post-title.md`:

- Change `draft: false` when it's ready to publish.
- Everything before `<!--more-->` is the excerpt on the News page.
- Use standard Markdown.

---

## Adding an Unlisted Event Page (link or QR code only)

```
hugo new summer/my-event.md
```

- Index of all summer pages (automatic, sorted by `event_date`): `mustangpack300.org/summer/`
- Page: `mustangpack300.org/summer/my-event/`
- QR code (made automatically): `mustangpack300.org/summer/my-event/qr.png`

Everything in `content/summer/` uses the news post template but stays out of the News page, RSS feed, sitemap, and search engines. The settings are in `content/summer/_index.md`. Unlisted is not private: anyone with the link can open the page.

---

## Updating the Meeting Schedule

Edit `content/events/_index.md` (the "When We Meet" page).

---

## Updating References

Edit `data/references.yaml`.
Each category has a `name`, `icon` (emoji), and a list of `links`:

```yaml
- title: "Link Title"
  url: "https://example.com"
  description: "One-sentence description."
```

Rebuild/reload and the References page updates automatically.

---

## Updating About Page

Edit `content/about/_index.md` — standard Markdown.

---

## Site Structure

```
MustangPack300/
├── hugo.toml              ← site config, address, contact email, stats
├── content/
│   ├── posts/             ← NEWS POSTS go here (News page off until the first post)
│   ├── summer/            ← unlisted event pages (link/QR only)
│   ├── about/_index.md    ← About page
│   ├── costs/_index.md    ← Costs & Dues (the one place for cost details)
│   ├── events/_index.md   ← "When We Meet" page
│   ├── faq/_index.md      ← FAQ
│   └── references/        ← Family Resources (links come from data/)
├── data/
│   └── references.yaml    ← reference links
├── layouts/               ← HTML templates
│   ├── shortcodes/        ← {{< visit >}} box, {{< beascout >}} link
│   └── _default/_markup/  ← link and image render hooks
├── static/
│   ├── css/style.css      ← all styles
│   ├── files/             ← put PDFs here
│   └── images/            ← put photos here
├── serve.bat              ← local dev server
└── build.bat              ← production build
```

---

## Contact Email

`cubmaster@mustangpack300.org` is a **Namecheap email forward** (Domain List → Manage → Redirect Email), set up Dec 2026. It forwards to the current Cubmaster's personal inbox, which keeps that personal address off the public site.

When the Cubmaster changes, update the forward in Namecheap. No website change is needed. The address shown on the site is `contact_email` in `hugo.toml`.

---

## Deploying

Automatic. Every push to `main` runs `.github/workflows/hugo.yml`, which builds the site and publishes it to GitHub Pages (custom domain from `static/CNAME`). Watch progress in the repo's **Actions** tab.

See **[HANDOFF.md](HANDOFF.md)** for the non-technical how-to, account handoff checklist, and hosting limits.

---

## TODO

- **Fix `www.` subdomain:** `www.mustangpack300.org` is currently an HTTP-only Namecheap URL forward, so `https://www.` fails. In Namecheap DNS, replace it with a CNAME record `www` → `jcarter345.github.io`.
- **Make `yukonpack300.org` work over HTTPS:** it's currently an HTTP-only Namecheap URL forward, so `https://yukonpack300.org` fails. GitHub Pages allows one custom domain per repo, so the suggested fix is a tiny second repo (e.g. `jcarter345/yukonpack300-redirect`) whose only page redirects to `https://mustangpack300.org` (keeping the path), with its custom domain set to `yukonpack300.org`. Then in Namecheap DNS for yukonpack300.org, delete the URL Redirect records and add four `A` records for `@` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) plus a CNAME `www` → `jcarter345.github.io`. Once GitHub issues the certificate, tick **Enforce HTTPS** on that repo. (Alternative: move the domain's DNS to Cloudflare and use a redirect rule, at the cost of another account to hand off.)
- **Resident camp details (pinned for review):** the When We Meet page (`content/events/_index.md`) mentions the three-day summer resident camp in general terms. Decide whether to add the camp's name, a Last Frontier Council link, and when sign-ups usually open.
- **GoatCounter (site traffic):** connected as `mustangpack300` (stats at https://mustangpack300.goatcounter.com). Remaining: move the login to a pack-owned email if it isn't already (it's already in the HANDOFF accounts table). Optional: add `?ref=qr` to QR code addresses so scans show up separately from shared links.
