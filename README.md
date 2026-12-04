# PillPulse — Smart Tablet & Medication Reminder (PWA)

A modern, installable Progressive Web App (PWA) for tracking daily tablets, receiving looping alarm pop-ups, monitoring medicine stock, and viewing 7-day adherence trends.

## Features
- **Tablet Autocomplete**: Type a tablet name to pick from common medications with pre-filled dosage, form, and meal instructions.
- **Looping Alarm & Pop-Up**: Plays a continuous Web Audio alarm and opens an interactive modal until you click **Stop Alarm**, **Mark Taken**, or **Snooze 15m**.
- **Stock & Refill Alerts**: Automatically decrements stock on taken doses and highlights low inventory.
- **7-Day Adherence & CSV Export**: Interactive Chart.js adherence chart and downloadable CSV activity log.
- **Installable PWA**: Works on desktop and mobile with offline app-shell caching via `manifest.json` and `service-worker.js`.

## Deploy on GitHub Pages
1. Upload all files in this folder (`index.html`, `manifest.json`, `service-worker.js`, `icon.svg`, `README.md`) to your GitHub repository.
2. Go to **Settings > Pages**, select `main` branch and `/ (root)`, and click **Save**.
3. Open your live GitHub Pages URL and click **Install** in your browser address bar (or **Add to Home Screen** on mobile).
