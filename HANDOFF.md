# Pack 300 Website: How-To & Handoff Guide

For whoever maintains mustangpack300.org next. **No coding or installs are needed for routine updates.**

---

## The 30-second version

- **What:** A static website built with [Hugo](https://gohugo.io). Pages are plain Markdown text files.
- **Where it lives:** GitHub repo `jcarter345/MustangPack300`, published free by **GitHub Pages**.
- **How it updates:** Any change saved to the `main` branch is rebuilt and live in about 1–2 minutes. No upload step.
- **Cost:** $0 hosting. Only the domain name (Namecheap) renews yearly.

---

## How it all fits together

### How a change goes live

```mermaid
flowchart TD
  A["Edit a file on github.com"] --> B{"Small fix or<br/>bigger change?"}
  B -- "small fix" --> M["Commit to main"]
  B -- "bigger change" --> BR["Commit to a new branch"]
  BR --> D["Run 'Deploy demo site'<br/>in MustangPack300-demo"]
  D --> DS["demo.mustangpack300.org<br/>(red DEMO banner)"]
  DS --> R{"Looks right?"}
  R -- "needs changes" --> BR
  R -- "approved" --> PR["Pull request, then Merge into main"]
  PR --> M
  M --> GA["GitHub Actions builds the site<br/>(about 2 minutes)"]
  GA --> LIVE["mustangpack300.org is updated"]
```

### What connects to what

```mermaid
flowchart LR
  V(["Parents and visitors"])
  subgraph NC["Namecheap"]
    DNS["Domain and DNS<br/>mustangpack300.org"]
    EM["Email forward<br/>cubmaster@"]
  end
  subgraph GH["GitHub"]
    REPO["MustangPack300 repo<br/>(site content)"]
    LIVE["Live site<br/>(GitHub Pages)"]
    DEMO["MustangPack300-demo repo<br/>(demo site)"]
  end
  V --> DNS
  DNS -- "mustangpack300.org" --> LIVE
  DNS -- "demo.mustangpack300.org" --> DEMO
  REPO -- "push to main" --> LIVE
  REPO -- "Run workflow" --> DEMO
  EM -- "forwards to" --> CM["Cubmaster's inbox"]
  LIVE -. "links to" .-> BS["BeAScout<br/>(registration)"]
  LIVE -. "shows" .-> GM["Google Maps<br/>(no account)"]
```

| Piece | Who holds the login today | If it lapses or the person leaves |
| --- | --- | --- |
| GitHub repos (`MustangPack300`, `MustangPack300-demo`) | jcarter345 | Nobody can edit the site. The live site stays up as-is. |
| Namecheap domain and DNS | jcarter345 | **Site disappears** from mustangpack300.org and `cubmaster@` email stops. Keep auto-renew on. |
| Namecheap email forward | jcarter345 | `cubmaster@` mail stops arriving or goes to the old Cubmaster. |
| BeAScout listing | Pack Key 3, via Scouting America | Registration button points to stale info. Not a website fix. |
| Google Maps | No account | Nothing to hand off. |

---

## Accounts to hand over

These are what a new maintainer actually needs. Transfer them, or add the new person, **before** the old maintainer steps away.

| Account | What it controls | How to hand off |
| --- | --- | --- |
| **GitHub** repo `jcarter345/MustangPack300` | Site content and hosting | Settings → Collaborators → add the new person. Long term: transfer the repo to a pack-owned GitHub account or organization (Settings → Transfer). |
| **GitHub** repo `jcarter345/MustangPack300-demo` | The demo/preview site | Same as above. Transfer it together with the main repo. |
| **Namecheap** | Domain `mustangpack300.org`, DNS, and the `cubmaster@` email forward | Namecheap → Domain → *Push domain* to a pack-owned Namecheap account. Note the renewal date and turn on auto-renew. |
| **GoatCounter** (`mustangpack300.goatcounter.com`) | Site traffic stats | Settings → Users → add the new person, or change the account's email to a pack-owned one. |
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
| When We Meet (meeting schedule) | `content/events/_index.md` |
| Reference links | `data/references.yaml` |
| Contact email, BeAScout link, entrance directions, map pin, stats | `hugo.toml` (the `[params]` section) |
| Meeting time or address | `hugo.toml`, **and** the page text. They're written out in several places: search the repo for `6–7 PM` or `10928` and update every match (home page, About, FAQ, Costs, When We Meet, `layouts/shortcodes/visit.html`, and the search-engine block in `layouts/_default/baseof.html`). |

### Preview a change on the demo site (before it goes live)

Use this for anything bigger than a typo, or when the committee should see it first.

1. Open the file and click the **pencil icon**, as usual.
2. When you click **Commit changes**, choose **Create a new branch** and give it a short name, like `spring-recruiting`. Click **Propose changes**. (You can skip the pull request form for now.)
3. Go to the **MustangPack300-demo** repo → **Actions** → **Deploy demo site** → **Run workflow**. Type your branch name and click **Run workflow**.
4. In about 2 minutes, open **https://demo.mustangpack300.org**. It has a red **DEMO SITE** banner and is hidden from Google.
5. Share the link for review. Need more changes? Edit the same branch and run the workflow again.
6. When it's approved, open a **Pull request** for the branch in MustangPack300 and click **Merge**. The live site updates in about 2 minutes.

> The demo shows **one branch at a time**: whichever was deployed last.

### Post a news item
> The News page is turned off until there's a first post. When you publish one, also delete the `build:` lines in `content/posts/_index.md` (see the note in that file).

1. Open `content/posts/` → **Add file** → **Create new file**.
2. Name it like `pinewood-derby-2027.md` and paste:
   ```
   ---
   title: "Pinewood Derby 2027"
   date: 2027-01-15
   draft: false
   ---
   Short summary shown on the News page.
   <!--more-->
   The rest of the post.
   ```
3. Commit to `main`.

### Make an event page with a QR code (hidden from the site)

For one-off events. The page only opens from its link or QR code. It isn't on the home page, menu, or News page, and search engines are told to skip it.

1. Open `content/summer/` → **Add file** → **Create new file**.
2. Name it like `pinewood-derby.md` (lowercase, dashes, no spaces) and paste:
   ```
   ---
   title: "Pinewood Derby"
   description: "Short summary shown on the summer page and when the link is shared."
   event_date: 2027-07-05
   ---
   What we're doing.

   - **When:** Monday, July 5 · 6:30–7:30 PM
   - **Where:** Good Shepherd UMC, 10928 SW 15th St, Yukon, OK 73099
   ```
3. Commit to `main`. In about 2 minutes the page is at `mustangpack300.org/summer/pinewood-derby/`.
4. Get the QR code: open `mustangpack300.org/summer/pinewood-derby/qr.png`, save the image, and put it on your flyer. Scan it before you print.

- **All summer events:** `mustangpack300.org/summer/` lists every page in the folder automatically, soonest `event_date` first. It is hidden the same way. To take an event off the list, delete its file or set `draft: true` (its link and QR code stop working too).
- **Don't rename the file after printing.** The QR code points to the file name. Editing the page is fine.
- **Demo site QR codes point to the demo site.** Get the one for your flyer from the live site.
- **Hidden is not private.** Anyone with the link can open it, so leave out phone numbers and Scouts' names.

### Add or swap a photo
1. Open `static/images/` → **Add file** → **Upload files**. Keep photos under ~500 KB (resize phone photos first).
2. Reference it in a page as `![Description of the photo](/images/your-file.jpg)`.
3. Only post photos of Scouts with parent permission and **no full names** attached.

### Share a PDF or flyer

Best way: put the file on an event page (see above) and share that page's link or QR code. You can swap the file later without reprinting anything.

**PDF**
1. Open `static/files/` → **Add file** → **Upload files**. Use a simple name: lowercase, dashes, no spaces.
2. Link to it from a page: `[Download the permission form (PDF)](/files/permission-form.pdf)`
3. Or share it directly: `mustangpack300.org/files/permission-form.pdf`. Direct links don't get an automatic QR code.

**Flyer image**
1. Upload it to `static/images/` (under ~500 KB).
2. Show it in a page with `![Description of the flyer](/images/flyer.jpg)`. Or make it the event's main image by adding `image: /images/flyer.jpg` under `title:` at the top of the file. It then also shows on the `/summer/` card and in link previews.

- **Type the when, where, and what to bring on the page too.** Flyers are hard to read on phones and don't work with screen readers.
- **To replace a file, upload the new one with the same name.** Existing links keep working.
- **Never upload anything private:** no rosters, completed forms, medical info, or phone numbers. The repo is public, and deleted files stay in its history. Use a restricted Google Drive link instead.

### Change the Cubmaster / contact email
- The site shows `cubmaster@mustangpack300.org`. That is a Namecheap forward. Change **where it forwards** in Namecheap (Domain List → Manage → Redirect Email). No website change needed.
- Update the name in the leadership table in `content/about/_index.md`.

### Update the entrance directions or map
- Text: `entrance_note` in `hugo.toml`.
- Map pin and **Get Directions** button: `entrance_coords` in `hugo.toml` (latitude,longitude of the door). To change it, right-click the spot in Google Maps and click the coordinates at the top of the menu to copy them.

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
