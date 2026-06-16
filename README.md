# D365 CRM Developer Roadmap

A single-page, self-contained learning roadmap for the Dynamics 365 Customer Engagement / Dataverse / Power Platform developer track. Six stages, 24 modules, each with a tutorial link and a downloadable practice sheet. Progress saves per-visitor in their own browser.

**Everything lives in one file: `index.html`.** No build step, no backend, no dependencies. You just need to put it somewhere with a public URL.

---

## Quickest way to publish (pick one)

### Option A — Netlify Drop (fastest, no account-Git needed)
1. Go to <https://app.netlify.com/drop>
2. Drag the **entire `d365-roadmap-site` folder** onto the page.
3. You get a live URL instantly (e.g. `https://random-name.netlify.app`).
4. (Optional) Create a free account to rename the site or add a custom domain.

The included `netlify.toml` tells Netlify to serve `index.html` as the homepage — nothing else to configure.

### Option B — GitHub Pages (best if you already use Git / Azure DevOps)
1. Create a new **public** GitHub repository.
2. Upload the contents of this folder (`index.html`, `README.md`, etc.) to the repo root.
   - Web UI: repo → **Add file → Upload files** → drag them in → **Commit**.
   - Or with Git:
     ```bash
     git init
     git add .
     git commit -m "Publish D365 CRM roadmap"
     git branch -M main
     git remote add origin https://github.com/<you>/<repo>.git
     git push -u origin main
     ```
3. In the repo: **Settings → Pages → Build and deployment**.
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/ (root)** → **Save**
4. Wait ~1 minute. Your site appears at `https://<you>.github.io/<repo>/`.

The included `.nojekyll` file stops GitHub from trying to process the page through Jekyll, so it serves exactly as-is.

### Option C — Cloudflare Pages / Vercel (also free)
- **Cloudflare Pages:** dashboard → Create a project → connect your repo (or direct upload) → no build command, output dir = `/` → Deploy.
- **Vercel:** `vercel` CLI or dashboard import → Framework preset: **Other** → no build command → Deploy.

### Option D — Azure (stays in the Microsoft ecosystem)
**Azure Static Web Apps (free tier):**
- Connect the GitHub repo, set **App location** = `/` and leave **Api location** blank and **Output location** blank. Deploy.

**Azure Blob static website:**
- Storage account → **Static website** → Enable → set **Index document name** = `index.html` → upload `index.html` to the `$web` container → use the primary endpoint URL.

---

## What a public visitor gets

- **Tutorial links** open Microsoft Learn / official PL-400 GitHub labs in a new tab (needs internet, as expected).
- **Practice sheets** download as Markdown, generated in the browser — works offline, no server.
- **Progress checkboxes** save in each visitor's own browser (`localStorage`). Every person tracks their own progress; nobody sees anyone else's. Clearing site data resets it.
- **Print / Save as PDF** button for an offline copy.

Because it's 100% client-side, there is no database, no cost per visitor, and nothing to maintain.

---

## Custom domain (optional)
All hosts above let you attach a custom domain for free (you supply the domain). Look for "Custom domains" in the host's dashboard and follow their DNS instructions. A `CNAME` file is included as a placeholder for GitHub Pages — edit it to your domain (e.g. `roadmap.example.com`) or delete it if you're not using one.

---

## Updating later
Re-deploy by replacing `index.html`:
- **Netlify Drop / Cloudflare / Azure Blob:** re-upload the file.
- **GitHub Pages / Static Web Apps / Vercel:** commit the new `index.html`; it redeploys automatically.

---

_Not affiliated with Microsoft. Tutorial links point to Microsoft Learn and the official MicrosoftLearning PL-400 lab repository._
