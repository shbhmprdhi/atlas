# ATLAS — Train with intent

A static, mobile-first installable personal workout PWA. No dependencies, build step, database, account, environment variables or analytics.

## Deploy to Vercel
1. Extract ZIP, put its contents in a Git repository root.
2. Import that repository as a new Vercel project. Framework preset **Other**. Leave build command and output directory unset (static root). Deploy.
3. Open HTTPS deployment. Android Chrome: Install app / Add to Home screen. iPhone Safari: Share → Add to Home Screen.

Alternative: `npx vercel` in project folder; then `npx vercel --prod`. Requires Vercel account and internet. This package is not already deployed.

## Local preview
Run `python -m http.server 8000` in project directory, visit http://localhost:8000. PWA service worker requires localhost or HTTPS.

## Training
Six-day revised split with abs, lateral delts, arms, forearms, and grip. 17 morning mobility drills, express mode, muscle-specific warm-ups, optional Sunday run. 81 base sets + 8 added arm/forearm sets = 89 full sets; optional dead hangs raise to 91. Unilateral pair counted once. Phased sets across 12 weeks; added exercises introduced week 3. Saturday remains light. No nutrition tracking.

Weights are trial estimates; adjust to technique and reps in reserve. Warm-ups do not guarantee injury prevention. Trim Saturday/extras if fatigue accumulates. Start date defaults to current week's Monday. Changing it or optional hang preference changes planned set counts including historical views; existing entries remain. After week 12 the final phase continues. Rest timer may not alert when phone is locked.

## Data
Local browser storage only. Export/import JSON backups via Settings, particularly before changing domains or devices. No sync. Clearing site storage can erase data. Exercise logs record weight, reps/time/distance, completion and notes. Progress includes history and body measurements. Service worker caches app after first successful visit.

Files: index.html, style.css, data.js, app.js, manifest.webmanifest, sw.js, icons/, vercel.json. Increment service worker cache version for updates.
