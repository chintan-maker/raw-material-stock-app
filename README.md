# Raw Material Stock App (Vercel-ready)

Mobile-first inventory tracker for raw materials. Features:
- Add/Edit/Delete materials
- Record Stock IN/OUT with batch & remarks
- Low-stock alerts
- Search & filter
- CSV import/export
- Simple passcode lock (device-only)
- LocalStorage persistence (offline-ready)

## Deploy on Vercel (no GitHub CLI needed)
1) Create a new GitHub repository (public).
2) Upload these project files (package.json, index.html, vite.config.js, manifest, src/ folder).
3) Go to https://vercel.com → New Project → Import GitHub repo → Framework: **Vite** (auto-detected).
4) Build command: `vite build` (auto) | Output directory: `dist` (auto).
5) Deploy → You get a link like `https://yourapp.vercel.app`

## Run locally
```bash
npm install
npm run dev
```
