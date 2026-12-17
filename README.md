# James Baker Automotive: demo site

Demo website concept for **James Baker Automotive**, 7260 FM 3405, Liberty Hill, TX 78642 · (512) 515-0525 · 4.7★ (51) · Mon–Fri 8 AM–5:30 PM.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Motion:** staggered scroll reveals and count-up numbers, all off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled forms with inline errors, AA contrast. axe-core scan: 0 violations.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks and send nothing (demo). Wire to a real endpoint and validate on the server before launch.

## Pain points it answers
- No website after 25+ years, and the shop changed hands (LLC run by the Zimmermans): an **Our story** section, 'Same name. Same handshake.'
- Reviews say they solve what dealerships couldn't: that's the headline.
- Booking is phone-only: **appointment request form** with service picker.
- A couple of recent 1-star reviews (A/C, camber bolts): the site puts the many 5-star stories up front.

## Look
Alfa Slab One + Public Sans. White, navy and signal red with a pinstripe band, repair-order 'ticket' service cards.

## To confirm (marked * on the site)
- '25+ years' and 'early years' timeline (from the lead list, not verified).
- Vanessa runs the shop now (from reviews).
- Tires and brakes/suspension services are assumed.
- Owners Jeffrey & Vanessa Zimmerman are from the Texas Comptroller record; not named on the page.
