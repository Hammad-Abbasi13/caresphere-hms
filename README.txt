CARESPHERE HMS — RESPONSIVE PWA DEMO

Files to upload to the ROOT of your GitHub repository:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg

PUBLISH ON GITHUB PAGES
1. Create a public repository (e.g. caresphere-hms).
2. Upload all four files to the repository root.
3. Open Settings > Pages.
4. Select Deploy from a branch, branch main, folder /(root), then Save.
5. Wait for GitHub Pages to publish the site.

INSTALL ON WINDOWS
Open the published HTTPS link in Microsoft Edge or Chrome. Use the Install app icon/menu (Edge: Apps > Install this site as an app; Chrome: Install page as app).

INSTALL ON ANDROID
Open the HTTPS link in Chrome, tap the three-dot menu, then Install app or Add to Home screen.

NOTE
This is a demonstration frontend with sample data. Service worker caches the app shell only. It does NOT provide secure patient-data storage, multi-device synchronization, authentication, or a production database. Do not enter real patient information. Chart.js is loaded from a CDN and its charts require internet access.
