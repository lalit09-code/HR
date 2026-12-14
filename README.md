# HRConnect – CA2 App, Backend & Dataset

This project supports the HRMM504 CA2 brief: login/registration, dashboard, employee profile,
performance review, communication section, user-flow concept, professional UI, and responsive
desktop/mobile layout. The backend stores demo actions (leave, tickets, messages, feedback,
profile updates and benefit declarations) in a JSON data file.

## Important data note
The dataset is synthetic demonstration data created for the classroom prototype. It is not
HDFC Bank data and must not be used for real employee records, payroll, identity documents,
or confidential information. The demo role selector is not production authentication.

## Project structure
- `frontend/index.html` – responsive HRConnect web app
- `frontend/config.js` – backend URL configuration
- `backend/server.js` – Express REST API
- `backend/package.json` – backend dependencies and start command
- `data/seed.json` – sample HR dataset and initial records
- `data/employees.csv` – employee table in CSV format

## Run on your computer
1. Install Node.js (LTS).
2. Open a terminal in the `backend` folder.
3. Run `npm install`
4. Run `npm start`
5. Open `frontend/index.html` in a browser.
6. For API syncing, edit `frontend/config.js` and set:
   `window.HRCONNECT_API_BASE = "http://localhost:3000";`
   Then refresh the page.

API checks:
- `GET http://localhost:3000/api/health`
- `GET http://localhost:3000/api/data`
- `GET http://localhost:3000/api/employees`

## Let classmates open it on their phones (public hosting)
The app must be hosted online; sending the HTML file alone only opens it on your device.

### A. Publish the frontend (GitHub Pages)
1. Create a GitHub repository named `hrconnect-demo`.
2. Upload the contents of the `frontend` folder to the repository root (`index.html` and `config.js`).
3. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. GitHub will provide a public address similar to `https://YOUR-USERNAME.github.io/hrconnect-demo/`.

### B. Publish the backend (Render)
1. Push the complete project folder to GitHub.
2. On Render, create **New → Web Service** and connect the repository.
3. Set **Root Directory** to `backend`.
4. Build command: `npm install`
5. Start command: `npm start`
6. Deploy and copy the service URL, e.g. `https://hrconnect-api.onrender.com`.
7. Put that URL into `frontend/config.js` as the value of `HRCONNECT_API_BASE`.
8. Commit/push the changed `config.js`; GitHub Pages will update automatically.

### C. Share with classmates
Send the GitHub Pages address. They can open it in Chrome/Safari on Android or iPhone.
They can use the browser menu → **Add to Home screen** (Android) or **Share → Add to Home Screen**
(iPhone) for an app-like shortcut.

## Persistence / limitations
The included backend writes to `data/seed.json`. This is suitable for a local class demo. Some free
hosting services use temporary filesystems, so data may reset after redeploy/restart. For durable
multi-user storage, connect a managed database (for example PostgreSQL/Supabase) or configure a
persistent disk on the hosting provider. Do not store real personal or banking data in this demo.

## Demo roles
- Employee: `rohit.verma@company.com`
- Manager: `anil.kapoor@company.com`
- HR Admin: `neha.sharma@company.com`
- Prototype password shown in the UI: `demo1234` (not secure; demo only)

## Main API routes
- `GET /api/health`, `GET /api/data`, `GET /api/employees`
- `GET/POST /api/leave-requests`, `PATCH /api/leave-requests/:id`
- `GET/POST /api/tickets`
- `GET/POST /api/messages`
- `GET/POST /api/feedback`
- `GET/POST /api/profile-updates`
- `GET/POST /api/benefit-declarations`

## Before a real launch
Add proper authentication, role-based authorization, validation, audit logging, HTTPS-only
deployment, rate limiting, database backups, privacy notices and security review. The current
prototype is for academic demonstration only.

