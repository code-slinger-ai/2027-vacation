# Vacation Planner

A small set of static HTML pages for trip research — no build tools, no server-side code, just files you open in a browser. This folder is ready to push straight to GitHub and turn into a free public site with GitHub Pages.

**Live site:** https://code-slinger-ai.github.io/2027-vacation/

## Files

- [index.html](index.html) — landing page linking to everything below
- [destination_overview.html](destination_overview.html) — 18-destination tracker (when to go, costs, favorites/visited)
- [trip_detail_planner.html](trip_detail_planner.html) — deep-dive Purdue trip plan
- [resort_trip_planner.html](resort_trip_planner.html) — all-inclusive resort comparison (CR / DR / Aruba / Turks & Caicos)
- [top_destinations_2026.html](top_destinations_2026.html) — compiled "best of 2026" destination ideas

> Note: clicking these links on GitHub.com will show you the raw HTML source, not a rendered page — GitHub doesn't execute HTML on the repo view. To see the actual pages rendered, use the live site link above, or open the files locally in a browser.

## Publish it with GitHub Pages

You said you already have a git account, so these are the exact steps.

**1. Create a new repository on GitHub**
Go to github.com → New repository. Name it something like `vacation-planner`. Leave it empty (no README/license) since you already have files locally. Public is required for free GitHub Pages, unless you're on a paid plan that supports private Pages.

**2. Push these files**
Open a terminal in this folder and run:

```bash
git init
git add .
git commit -m "Initial vacation planner site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/vacation-planner.git
git push -u origin main
```

(Replace `YOUR-USERNAME` and the repo name with your actual GitHub username/repo.)

**3. Turn on GitHub Pages**
In the repo on GitHub: Settings → Pages → under "Build and deployment," set Source to "Deploy from a branch," Branch to `main` and folder to `/ (root)`, then Save.

**4. Get your link**
After a minute or two, GitHub will show a live URL, typically:

```
https://YOUR-USERNAME.github.io/vacation-planner/
```

Share that link with anyone — it opens `index.html` automatically and links out to all four pages. No app, login, or install needed on their end.

## Updating later

Whenever you edit a page and want the live site to reflect it:

```bash
git add .
git commit -m "Update trip details"
git push
```

GitHub Pages redeploys automatically within a minute or two of each push.

## A note on privacy

A public GitHub repo means anyone with the link can view these pages, and the repo itself is discoverable if someone browses your GitHub profile. There's no personal financial info in these files, but if you'd rather keep it fully private, GitHub Pages on a private repo requires GitHub Pro/Team, or you can use the local-server option instead (running `python3 -m http.server` from this folder and sharing your machine's address on your home network).
