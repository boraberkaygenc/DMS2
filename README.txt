# GLED DMS — PWA Desktop App

## Files in this folder
- index.html      — Main application
- manifest.json   — PWA configuration  
- sw.js           — Service worker (offline support)
- icon-*.svg      — App icons
- favicon.svg     — Browser tab icon

## How to deploy to GitHub Pages

1. Go to https://github.com and sign in (or create account)
2. Click + → New repository
3. Name it: dms (or any name)
4. Set to Public
5. Click Create repository
6. Click uploading an existing file
7. Drag ALL files from this folder into the upload area
8. Click Commit changes

Your DMS will be live at:
https://YOUR-USERNAME.github.io/dms

## How to install as desktop app

1. Open the GitHub Pages URL in Chrome
2. Look for the install icon in the address bar (screen with download arrow)
   OR the install banner at the bottom of the page
3. Click Install
4. DMS opens as a standalone desktop app
5. Find it in your Start menu and taskbar

## Storage
- Files stored in Chrome IndexedDB (60% of your free disk space)
- On a 500GB drive = ~300GB available
- Backup regularly: Developer tab → Data → Export Backup (JSON)

## Offline
After first load, the app works fully offline.
External libraries (PDF preview, Word preview) are cached automatically.

## Updates
When you receive an updated index.html:
1. Upload it to GitHub (replace the old one)
2. GitHub Pages updates within ~2 minutes
3. Refresh the app once to get the update
