# Nuha Assistant

A personal planner — tasks, calendar, notes and ideas — as one self-contained web app (PWA).
No server: data is cached on each device and synced through a JSON file in Google Drive.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `sw.js` | Service worker — lets the app open offline |
| `manifest.webmanifest`, `icons/` | Home-screen install (name, icon, standalone mode) |
| `../DATA-FORMAT.md` | Data file format, for Claude and manual edits (kept outside `app/` so it is not published) |
| `tools/serve.js` | Local test server: `node tools/serve.js` → http://localhost:8080 |
| `tools/make-icons.js` | Regenerates the icons |

The app works straight away without Google: everything is saved on the device. Drive sync turns on once the Client ID is set.

## One-time Google Cloud setup (OAuth for Drive)

1. Go to <https://console.cloud.google.com/>, signed in with the personal Gmail account, and create a project (e.g. "Nuha Assistant").
2. **APIs & Services → Library →** enable **Google Drive API**.
3. **OAuth consent screen** (Google Auth Platform): User type **External**, app name "Nuha Assistant", your email as support/developer contact.
   - **Data access / Scopes:** add `https://www.googleapis.com/auth/drive`.
   - **Audience / Test users:** add your Gmail address. Leave the app in **Testing** — no Google review is needed for one user.
4. **Clients → Create client →** type **Web application**. Under **Authorized JavaScript origins** add:
   - `https://<your-github-username>.github.io`
   - `http://localhost:8080` (for local testing)
5. Copy the **Client ID** (`….apps.googleusercontent.com`). Either paste it in the app under **Settings → Google Drive sync**, or put it in `CONFIG.GOOGLE_CLIENT_ID` at the top of the script in `index.html` so every device picks it up automatically.

On first connect Google shows "Google hasn't verified this app" — that's expected for a private app in Testing; choose **Continue**.

### Why the full `drive` scope

Claude's Google Drive connector can usually only edit files it created itself. So the data file should be **created by Claude** (through the connector), and the page needs the `drive` scope to find and edit that file. With the narrower `drive.file` scope the page could only see files it made, and Claude and the page would end up with two separate files.

**Bootstrap order:** have Claude create the folder `Nuha Assistant` and an empty `nuha-assistant-data.json` (content `{}`) *before* the first sign-in in the page. The page fills it with the default categories on first sync. If the page finds no file, it creates one, but Claude may then be unable to edit it.

## Publish (GitHub Pages)

1. Create a repository (e.g. `nuha-assistant`) on the personal GitHub account and push these files to its root (`tools/` is optional).
2. **Settings → Pages →** Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The fixed link will be `https://<username>.github.io/nuha-assistant/`.
4. Add `https://<username>.github.io` to the OAuth client's JavaScript origins (step 4 above), if you haven't already.

## Install on phone / iPad

- **iPhone / iPad (Safari):** open the link → Share → **Add to Home Screen**.
- **Android (Chrome):** open the link → ⋮ → **Install app** / **Add to Home screen**.
- Then open it from the home screen and tap **Connect Drive** in the header once.

## Sign-in behaviour (good to know)

A page with no server can't keep a Google refresh token, so Drive access lasts about an hour at a time. When it runs out, the header shows **Reconnect** and the next tap anywhere silently gets a new token (Google remembers the consent, so it's normally just a quick flash). Nothing is lost meanwhile: every change is saved on the device first and uploaded once reconnected.

## Sync model

- Every change saves on the device immediately, then uploads to Drive about a second later ("Saving…" → "Saved").
- The page re-reads Drive on open, when it comes back to the foreground, and every minute while open.
- Copies are merged item by item (newest `updatedAt` wins), so changes from Claude and from other devices combine instead of overwriting each other. Deletions are kept as `deleted: true` markers.
