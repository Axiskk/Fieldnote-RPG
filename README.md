# FIELDNOTE / RPG (PWA)

Personal development tracker with RPG-inspired progression — packaged as a lightweight, zero-dependency **Progressive Web App (PWA)** that installs on Android and works offline.

## Files

- `index.html` — The main app (HTML, CSS, and vanilla JavaScript in one file).
- `manifest.webmanifest` — Tells Android Chrome the app name, icon, colors, and full-screen mode.
- `sw.js` — Enables offline access by saving the app files on your phone.
- `icon.svg`, `icon-192.png`, `icon-512.png` — App icon for your home screen.

## How to Install on Android (Free, No Coding Required)

Android requires the app to be loaded over `https://` once before it allows installing it to your home screen. The easiest free option is **GitHub Pages**:

1. Create a free account at [github.com](https://github.com) (if you don't have one).
2. Create a new repository with these settings:
   - **Repository name:** `fieldnote-rpg` (no spaces; letters, numbers, and hyphens only).
   - **Description:** Leave blank (optional).
   - **Visibility:** **Public** *(required for free GitHub Pages — only the app files are public; your personal data stays privately on your phone)*.
   - **Add a README file:** Leave **off / unchecked**.
   - **Add .gitignore:** **None**.
   - **Choose a license:** **No license**.
   - Click **Create repository**.
3. On the next page, click **uploading an existing file**, drag these files into the box (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`), and click **Commit changes**. *(You can include `README.md` too — either way works.)*
4. Open **Settings → Pages** in that repository.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
6. Wait ~1 minute. GitHub will show your link (like `https://yourname.github.io/fieldnote-rpg/`).
7. Open that link in **Chrome on Android**.
8. Tap the **⋮ menu → Add to Home screen / Install app** (or go to **Settings → Install app** inside Fieldnote).

After installing:
- It launches full-screen like a regular app with the Fieldnote icon.
- It works **offline** after the first visit.
- Your data stays **privately on your device** in local browser storage (nothing is sent to GitHub).
- Remember to use **Settings → Export backup** occasionally before clearing browser data or switching phones.

> **Tip on privacy:** If you want even fewer people to find the URL, you can name the repository something random — though remember GitHub Pages free sites are technically public URLs (only the *app code* is there; your personal data stays on your phone).
