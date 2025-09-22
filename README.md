# Haiplay Builder — PWA (iPhone/iPad)

This folder contains everything you need to run your single-file web app as an **installable Progressive Web App** on iOS (Add to Home Screen, offline after first load).

## What's included
- `index.html` — your app with PWA tags + service worker registration injected
- `manifest.json` — web app manifest
- `sw.js` — service worker for offline caching
- `icon-192.png`, `icon-512.png` — app icons used by iOS/Android/desktop

## How to deploy
1) **Host with HTTPS** (required for service workers on iOS). Any static host works (e.g., GitHub Pages, Netlify, Cloudflare Pages, S3+CloudFront, etc.).
2) Upload these files as-is to your host root (or any path), ensuring they're served with the correct content types.
3) On your iPhone/iPad, open the hosted URL in **Safari**.
4) Tap **Share** → **Add to Home Screen**.
5) Launch the installed app from your home screen. After the first load, it works **offline** via the service worker.

### Local quick test
- You can preview on desktop by running a local HTTP server, but iOS requires HTTPS (or a proper local dev certificate) for service workers. For a true iPhone/iPad test, deploy to an HTTPS host.

## Notes
- If you change files later, bump the `CACHE` name in `sw.js` (e.g., `haiplay-offline-v2`) so clients pick up the new version immediately.
- If your export relies on download links, iOS PWAs generally support it. For a smoother UX, consider using the Web Share API as a progressive enhancement.
- App name/icon/colors can be customized in `manifest.json` and the icon PNGs.

— Generated on 2025-09-22 21:20:09