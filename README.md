# Maeen (HCI 2011 - Final Project)

Maeen is an adaptive web app that guides older adults step by step through medical apps (Sehhaty / Tawakkalna).

- Live app: https://jwagrh.github.io/Maeena/
- Live monitoring dashboard (bonus): https://jwagrh.github.io/Maeena/Maeen_Live_Dashboard.html

## Files
- `index.html` - the single-file adaptive app.
- `Maeen_Live_Dashboard.html` - live dashboard that reads the Firestore collection `friction_logs` (refreshes every 5 s).

## Deploy
Push this folder to GitHub and enable GitHub Pages (Settings > Pages > Deploy from branch > main / root).

## Firebase (monitoring)
Fill `CFG.firebase` (`projectId`, `apiKey`) in `index.html` and `CFG` in `Maeen_Live_Dashboard.html`.
Firestore rules must allow `read, create` on `friction_logs`.
The app writes one document per friction event: `t`, `screen`, `type`, `detail`.
