# Chilli’s Winter Escape
Static, mobile-first GitHub Pages site. No build required.

## Deploy on GitHub Pages
1. Create a new GitHub repository. Be aware that standard GitHub Pages hosted sites are public; only proceed if sharing this nickname and itinerary is appropriate. Don't add private bookings or passport details.
2. Upload all files from this folder at the repository root, including `index.html`, `hero.webp`, `mascot.webp`, `icon-192.png`, `icon-512.png`, `sw.js`, `manifest.webmanifest`, `emergency.txt` and `.nojekyll`.
3. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, Save. Wait for the Pages URL.
4. Open the HTTPS page on the traveller’s phone before leaving, wait for the offline status, and save `emergency.txt` independently. Test offline access in airplane mode. On Samsung Galaxy, download the text card in My Files and test offline mode. Offline caching depends on browser, storage and device settings.

The trip countdown assumes 19 Dec 2026 19:15 SGT and switches to day count after departure. Return date and per-city dates are unknown. Flight status is linked rather than fetched. Weather uses the Open-Meteo public noncommercial API, with saved 19 Dec forecast and last successful cache as fallback. Official warning links are not live warning feeds. Access to GitHub Pages and external services in China is not guaranteed. The site stores checklists and forecast cache only in the visitor’s browser.
