# GameScout
Responsive vanilla HTML/CSS/JS game discovery website with a dependency-free Node 22 HTTP backend. Based on the supplied Figma desktop page structure and palette. No embedded games or checkout.

## Start
1. Install Node.js 22 or newer.
2. Copy `.env.example` to `.env` (Windows: `copy .env.example .env`; macOS/Linux: `cp .env.example .env`).
3. Obtain a RAWG key at https://rawg.io/apidocs and replace the placeholder in `.env`. Never commit `.env`.
4. Run `npm start` from this folder. Open http://localhost:3000. Do not open index.html directly.

No npm dependencies are required. Deploy to a Node-capable host with RAWG_API_KEY and PORT environment variables. Set HTTPS at the hosting layer. Configure provider quotas and shared rate limits before high-traffic use. The in-memory cache (500 entries, 5-minute TTL) and per-IP limit are suitable for a small single-instance deployment; behind a proxy adjust rate limiting to trusted proxy configuration.

## Data and limitations
RAWG catalogue, store URLs, screenshots and requirements are fetched on demand; CheapShark exact normalized title matching returns US-dollar PC offers only and uses provider redirects; it can miss editions or games. No console/mobile live prices are invented. Exchange rates are fetched from open.er-api.com and converted values are estimates, not regional store prices. Check provider terms, attribution, commercial licensing, quotas and store link rules before monetization. Ads are reserved layout spaces only; no ad network is configured. Replace contact information and privacy notice before going live. PC check parses only some RAM/storage formats and never claims CPU/GPU compatibility. Recommendations filter catalogue by genre/platform and check prices on a limited subset if a budget is selected. No account database. Favourites/history/preferences are stored locally. Game details and catalogue require a valid key; the home page can display four starter titles without one. 

Figma asset downloads were blocked by the build environment's DNS. The included local SVG is a temporary decorative fallback, and game imagery loads dynamically from RAWG. To restore original static artwork, export the hero artwork from Figma as PNG and replace the hero image references in app.js; fonts use system fallbacks unless Orbitron/Poppins are locally installed. This is an adapted implementation, not a pixel-perfect reproduction. External API behavior could not be verified live in this environment; run the site with a valid key and internet access. 
