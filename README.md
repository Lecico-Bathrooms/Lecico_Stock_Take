# Lecico Stock Take — GitHub Pages app

This folder is everything needed to host the Stock Take dashboard as a web app on GitHub Pages.

## Files
- `index.html` — the dashboard (with app/PWA tags added)
- `manifest.webmanifest` — makes it installable with a name + icon
- `icon-192.png`, `icon-512.png` — the app icon

## Put it online (no coding, all in the browser)
1. Go to github.com and sign in (create a free account if you don't have one).
2. Click the **+** (top-right) → **New repository**.
   - Name: `lecico-stock-take`
   - Visibility: **Public** (required for free GitHub Pages)
   - Leave everything else, click **Create repository**.
3. On the new repo page click **uploading an existing file** (or **Add file → Upload files**).
   - Drag in all four files from this folder.
   - Click **Commit changes**.
4. Go to **Settings** (top of repo) → **Pages** (left menu).
   - Under *Build and deployment* → *Source* = **Deploy from a branch**.
   - Branch = **main**, folder = **/ (root)** → **Save**.
5. Wait ~1 minute, refresh. GitHub shows your link:
   `https://YOURNAME.github.io/lecico-stock-take/`

## Make it an app on a phone
- Open that link in the phone browser.
- iPhone (Safari): **Share** → **Add to Home Screen**.
- Android (Chrome): menu **⋮** → **Install app / Add to Home screen**.
- It now opens full-screen with the Stock Take icon.

## Updating it later
- Repo → `index.html` → pencil ✏️ (or delete + re-upload the new one) → **Commit changes**.
- Live within a minute. Reopen the app (pull to refresh) to get the new version.

## Two things to know
- **Public link:** anyone with the URL can open it, and the page currently has the stock data baked in. If that's a concern, ask for a *data-free* `index.html` (data then comes from importing your WMS export + live sync).
- **Live phone-to-phone sync** talks to your Google Apps Script. From a GitHub-hosted page that is a cross-site call and may be blocked by Google. If live counting doesn't sync from the GitHub link, keep using the Apps Script `/exec` link for the live count — the GitHub app is still perfect for the admin view and the paper-sheet (Option 2) workflow. Happy to test this with you.
