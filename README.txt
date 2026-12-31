# Marginalia PWA package

## Included
- `index.html` — Marginalia app with the supplied Supabase Project URL and browser-safe Publishable Key.
- `manifest.webmanifest` — install metadata, updated to the pure-black app identity.
- `sw.js` — service worker for app-shell caching and offline launch.
- `icons/` — refreshed geometric M app icon in SVG, 192px, 512px and 1024px master sizes.
- `LOGO-PROMPT.txt` — source prompt for the icon direction.

## Deploy / install
1. Upload the contents of this folder to the root of an HTTPS website (for example, Netlify, Vercel, or GitHub Pages).
2. Open the deployed URL in Chrome on Android.
3. Use the browser menu and choose **Install app** or **Add to Home screen**.
4. Launch Marginalia from the installed app icon.

Service workers do not work reliably when opening `index.html` directly as a local file. HTTPS hosting (or localhost during development) is required.

## Supabase
The HTML contains the supplied project URL and browser-safe Publishable Key. The SQL schema and RLS policies must already be applied in the Supabase project. The service worker deliberately does not cache Supabase API/auth requests, so online data continues to use the live backend.

The app-shell can open offline after its first successful visit, but Supabase login, cloud sync, posts, replies and votes require an internet connection.
