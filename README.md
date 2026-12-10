# CareSphere HMS — Central Patient Directory Update

## Front-end demo update
- One shared patient directory for the demo, saved in the current browser.
- Register a patient once; Patient ID is generated and the record becomes selectable in bed assignment, OPD appointment, pharmacy billing and surgery scheduling.
- Typing a registered patient's full name auto-fills Patient ID, phone, age, gender and father/husband name where available.
- Similar/duplicate name matches require choosing the correct Patient ID.
- Bed assignment requires selecting a registered patient to avoid creating an orphan admission.
- Sidebar navigation is restored to a genuinely scrollable flex region; cache version is bumped to v5.

## Publish the front end
Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the ROOT of the existing GitHub Pages repository, replacing old files. Commit changes. Open the live page and hard refresh (`Ctrl+Shift+R`); if the PWA still shows an old version, close it and clear site data once.

## Backend foundation
See `backend/README.md`. The new Node.js + PostgreSQL API includes staff login, patient search/registration, bed listing and transaction-safe bed assignment. It is not yet connected to the static GitHub Pages UI and is not deployed online.

## Demo and patient privacy
The public front end is still a demonstration. Browser local storage is device-specific; it does not synchronize data between laptop and phone. Use fictional records only. Do not enter real patient data until the backend is integrated, secured, deployed privately over HTTPS, and tested.
