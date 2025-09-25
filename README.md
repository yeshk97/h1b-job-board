
# Yeswanth’s H-1B Job Board + Tracker (GitHub Pages, auto-updating)

**What this repo does**
- Serves your job board at a public URL via **GitHub Pages**.
- Reads **`jobs.json`** on every load (source of truth for the live site).
- Supports **local tracking** (Status, Applied, Follow-up, Priority, Notes).
- Optionally **auto-updates daily** from a feed URL via GitHub Actions.

## 1) Create the repo & deploy
1. Create a new repo (e.g., `h1b-job-board`).  
2. Upload these files to the repo root:  
   - `index.html`  
   - `jobs.json`  
   - `.github/workflows/pages.yml`  
   - `.github/workflows/daily-update.yml`
3. Go to **Settings → Pages → Build and deployment**  
   - Source: **GitHub Actions** (uses `.github/workflows/pages.yml`)  
4. Push to `main` → Pages deploys → your live URL appears in the Pages section.

## 2) Zero manual updates (optional)
Let GitHub automatically refresh `jobs.json` daily from a **feed URL**.

- Go to **Settings → Secrets and variables → Actions → New repository secret**  
  - Name: **`FEED_URL`**  
  - Value: a **public JSON URL** returning:
    ```json
    [{"company":"","title":"","roleTag":"","location":"","postedISO":"","applyUrl":""}]
    ```
- The workflow `.github/workflows/daily-update.yml` runs **daily (~9:15am CT)** and if `FEED_URL` is set:
  - Downloads JSON → overwrites **`jobs.json`** → commits → Pages redeploys.

> If `FEED_URL` isn’t set, it skips. You can always push a new `jobs.json` manually if needed.

## 3) Using the site
- Filter by **role** and **Posted ≤ 24h/72h/7d**.  
- Click **Apply**.  
- Update **Status / Applied / Follow-up / Priority / Notes** — saved in your browser.

— Generated 2025-09-25 05:39 
