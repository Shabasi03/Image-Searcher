# LensForge — Multi-Engine Deep Photo Search

A single-file, zero-backend web app for searching the web deeply for photos by **text description** or **attached/linked image**.

## Features

- **Describe Photo (Live + Multi-Engine)**
  - Searches **Wikimedia Commons**, **Openverse**, and **NASA Images** simultaneously in-app with per-source status badges, deduplication, resolution sorting, and a detail lightbox.
  - Compiles operator-tuned queries (`"exact phrase"`, `-exclude`, `site:`, `filetype:`, size, aspect ratio, license, and time range) for **10 external engines**: Google Images, Bing Images, Yandex Images, DuckDuckGo, Brave Images, Qwant Images, Wikimedia Commons, Openverse, Flickr, and Internet Archive.
  - One-click **Launch Selected** and **Copy URLs** batch controls.
- **Attach / Reverse Image Search**
  - Drag-and-drop, browse, paste (`Ctrl+V`), or enter a public image URL.
  - Extracts image dimensions, orientation, tone, and **dominant color palette** directly in the browser via HTML5 Canvas.
  - Generates instant direct reverse-search links (for public URLs) and quick upload workflows (for local files) across **Google Lens, Yandex Images, Bing Visual Search, TinEye, Google Classic, SauceNAO, IQDB, and ImgOps**.
- **Saved Shortlist & History**
  - Bookmark photos across searches, persist locally in `localStorage`, copy all URLs, or export as **CSV** / **JSON**.
  - Includes Light / Dark theme toggle and responsive layout for desktop, tablet, and mobile.

## Upload to GitHub & Host Live (GitHub Pages)

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `lensforge`).
2. Extract this zip file, then click **uploading an existing file** on your new repository page and drag in `index.html`, `README.md`, and `.nojekyll`.
3. Click **Commit changes**.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
6. Your live app will be available at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

### Optional: Push via Git CLI

```bash
git init
git add index.html README.md .nojekyll
git commit -m "Initial commit: LensForge web app"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Notes

- No build step, API keys, or backend server required.
- Tailwind CSS and Lucide icons load from public CDNs.
- For local reverse-image uploads, third-party engines do not accept private local file bytes via URL; use the built-in **Copy Image** button and press `Ctrl+V` inside the opened search engine.
