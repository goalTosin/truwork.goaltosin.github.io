# TruWork PWA

TruWork has been packaged as an installable Progressive Web App (PWA).

## What changed
- Added a web app manifest and app icons.
- Added a service worker that caches the app shell for offline launches.
- Added an install button where the browser supports the install prompt.
- Added a small online/offline status indicator.
- Existing task data continues to use the app's existing browser `localStorage`; it is not uploaded to a server.

## Run locally
A PWA must be served from `localhost` or a secure HTTPS origin. Opening `index.html` directly with `file://` will not enable installation or service workers.

For example, with Python installed:

```bash
cd truwork
python3 -m http.server 8080
```

Then open `http://localhost:8080` in Chrome/Chromium or another supported browser.

## Install
1. Open the hosted app while online.
2. Wait for the offline-ready status.
3. Use the browser's Install option, or the **Install TruWork** button if shown.
4. Launch the installed app once while online so the service worker can cache the app shell.
5. Disconnect from the internet and reopen TruWork to verify offline use.

For deployment, upload the contents of this folder to a static host that serves HTTPS. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder at the same relative paths.

## Offline notes
- The application interface and its built-in functionality are cached for offline use.
- Task data remains local to the browser profile/device. Installing on another device does not automatically transfer data.
- Clearing browser/site data can delete locally stored tasks.
- Export/backup your data regularly if the app's existing export feature is available.
