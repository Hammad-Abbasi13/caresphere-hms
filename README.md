# CareSphere HMS — v7 sidebar + shared database foundation

## What this update fixes
- Sidebar keeps the CareSphere logo at the top, navigation in its own scrollable middle area, and database status + signed-in profile at the bottom.
- The navigation no longer shares its scroll container with the status/profile area.
- The app no longer claims a local server is connected when it is only running in browser demo mode.

## Shared database: what is connected now
The Node.js API + PostgreSQL database currently provide shared staff login, central patient registration/search, bed availability and transactional bed admissions. Reception and other computers see the same patient and bed/admission records when they use this same API/database. The browser-only mode is not shared.

Appointments, clinical notes/vitals, pharmacy inventory/dispensing, billing/payments, surgery scheduling, staff administration, reporting and the patient portal are still demo modules and are NOT yet connected to PostgreSQL. Do not treat this starter as a finished hospital system.

## Local setup (Windows)
1. Install Docker Desktop and start it.
2. Open the `backend` folder in VS Code.
3. Copy `.env.example` to `.env`.
4. In `.env`, set a unique database password, a manager password of at least 14 characters, and a random JWT secret of at least 32 characters. Keep `.env` private; never upload it to GitHub.
5. Run in the backend terminal: `docker compose up --build -d`
6. Create the first manager account: `docker compose exec api npm run create-manager`
7. Confirm `http://localhost:4000/api/health` returns `{\"status\":\"ok\",\"database\":\"connected\"}`.

## Connect the frontend
Edit `api-config.js` and set `window.CARESPHERE_API_BASE` to the backend API base URL, ending in `/api`. For a same-LAN setup, use the Manager PC's private LAN IP, for example `http://192.168.1.10:4000/api`, and serve the frontend from a trusted local HTTP server on that LAN. Replace the example IP with the Manager PC's actual LAN IP.

If the frontend is opened from GitHub Pages (HTTPS), the API must also be available over HTTPS; an HTTP LAN API will be blocked by the browser. Do not expose port 4000 directly to the public internet. Configure the firewall to allow only the hospital LAN and configure `CORS_ORIGIN` for the exact frontend origin.

After setting the API URL, refresh the frontend and sign in with the manager account. Patient registrations and bed admissions will then save to PostgreSQL. If the API is configured but not signed in, patient registration and bed assignment are blocked rather than silently saved to local browser storage.

## Important safety boundary
This is a development foundation, not production-ready clinical software. Do not enter real patient information into the public GitHub Pages demo. Before hospital use, implement and test the remaining modules, role permissions, encryption at rest, HTTPS, audit review, encrypted automatic backups, restore drills, monitoring, concurrency handling, privacy procedures and clinical validation. Use synthetic demo data until the hospital formally approves deployment.
