# For Sanandita — Birthday Website

A mobile-first birthday website ready to host on **GitHub Pages** (100% static HTML/CSS/JS — no backend or app install needed).

## Publish on GitHub Pages
1. **Unzip first** — do **not** upload the `.zip` file itself to GitHub. Extract `sanandita-birthday-website.zip` so `index.html`, `.nojekyll`, `config.js`, `css/`, `js/`, and `media/` sit at the top level.
2. Create a GitHub repository and upload or `git push` all extracted files (with `index.html` and `.nojekyll` directly at the repository root — every individual file is under 20 MB, so both GitHub's web uploader and `git push` work cleanly).
3. Go to **Repository → Settings → Pages**, set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, and click **Save**. Your website will go live at `https://<your-username>.github.io/<repo-name>/`.

> Privacy note: anyone who knows the URL of a public GitHub Pages site can open it. Keep the link private and only share it when ready.

## Preview locally
Run a local HTTP server in this folder (avoid double-clicking `index.html` over `file://`):
```bash
python -m http.server 8123
```
Then open `http://localhost:8123/`.

## Admin preview (`#admin`)
- Open `#admin` on the URL (or tap the small `✦` at the bottom-left of the countdown page 5 times).
- Enter `adminCode` from `config.js` (`sanandita30`) to open immediately, test a 20-second countdown, or jump to any of the 20 pages.
- Unlocks automatically on `unlockAt` (`2026-12-30T00:00:00+05:30`) using server HTTP time when online.

## Sound & Music
Browsers require one tap/click on a website before unmuted music can autoplay. Tapping anywhere (or tapping the top-right music button) immediately starts `media/music1.mp3` and unlocks continuous background music across all pages (including soft background music during `video1`).
