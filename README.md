# Pautang — Debt Tracker

A simple, installable, offline-friendly debt tracker. **Mga Utang Mo.**

## Features
- Add debts with an exact amount and optional due date
- Record payments and track remaining balances
- Edit and delete debts
- View total remaining debt and active debt count
- Export debt records to CSV
- Save records locally in the browser
- Install as a Progressive Web App (PWA)

## Deploy with GitHub Pages
1. Create a GitHub repository and upload all files in this folder.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)`, then save.
5. Open the published HTTPS URL on your phone.

## Install on Android
1. Open the published site in Chrome.
2. Open the browser menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Follow the prompts.

The app must be served over HTTPS (GitHub Pages provides HTTPS) for service workers and PWA installation.

## Offline use
Open the app online once so the service worker can cache its files. After that, the app shell can load offline.

## Privacy and storage
Pautang does not use a server or database. Debt data is saved in the browser's `localStorage` on the current device/browser profile. Data is not shared or synchronized across users or devices. Clearing browser/site data can erase records, so export CSV backups regularly.

## Files
- `index.html` — app interface and functionality
- `manifest.json` — PWA name, colors, and install settings
- `service-worker.js` — offline asset caching
- `icon-192.png`, `icon-512.png` — install icons

## Note
This is a standalone PWA-ready project. If you already have a customized Pautang `index.html`, replace this starter `index.html` with your existing version while keeping the manifest, service worker, and icon files.
