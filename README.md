# LedgerBook PH

Mobile-first **Small Business Management & Financial Accounting System** packaged as an offline-capable Progressive Web App (PWA).

## Included Files
- `index.html` — standalone app with built-in light/dark theme tokens
- `manifest.json` — web app manifest for Home Screen installation
- `sw.js` — offline caching service worker
- `tailwindcss.min.js` — locally bundled styling library (no external CDN needed)
- `icon-192.png` / `icon-512.png` — app icons

## Privacy & Data Storage
This repository contains **only the app code** — zero financial records or personal data. All businesses, products, and transactions are saved locally on your device (`localStorage`). Use **Settings → Download JSON Backup** regularly to keep backups.

## Deploy on Netlify
1. In Netlify, choose **Add new site → Import an existing project → GitHub**.
2. Select `ledgerbook-ph`.
3. Leave Build command empty and Publish directory as `.` (root), then click **Deploy site**.

## Install on Your Phone
Open your deployed `https://...` URL on your phone:
- **Android (Chrome):** Menu (`⋮`) → **Install app** / **Add to Home screen**
- **iPhone (Safari):** Share → **Add to Home Screen**
