# TRADE//30 — US30 Challenge

A mobile-first, local-first trading challenge journal. No account, backend, paid API, or subscription required.

## Files
- `index.html` — app interface and logic
- `manifest.webmanifest` — installable PWA metadata
- `sw.js` — basic offline shell cache

## Free hosting
### GitHub Pages
1. Create a free GitHub account and a new public repository (e.g. `trade30`).
2. Upload all three files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the published URL shown on the Pages settings screen.

You can also deploy the folder to Cloudflare Pages or Netlify using their free static-site tiers.

## Install on Android
Open the published site in Chrome → menu (⋮) → **Add to Home screen** or **Install app** (wording varies).

## Data and backups
All journal data is saved in this browser's `localStorage` on this device. It is not synced to another phone or browser. Use **Export** to download a JSON backup; use Settings → Import backup to restore it. Export regularly before clearing browser data or changing devices.

## Important trading note
The dashboard's 3% risk is a planning setting only. This app does not calculate US30 position size because contract size, tick value, tick size, minimum volume, spread, and commission vary by broker/account. Verify the exact MT5 symbol specification and calculate risk before entering. A $20 account may not support a position that risks exactly 3%; skip rather than force a lot size.
