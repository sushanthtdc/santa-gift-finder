# Santa Gift Finder

A mobile-first Christmas, Secret Santa and New Year gift finder. Swipe right for a black search screen, pick words that describe your friend (vibe, colours, field, hobbies, budget), press **OK** and swipe left through 30 matching Amazon.in picks. Each gift opens a popup with a wishlist heart and an **Open on Amazon** button; the cart menu keeps the wishlist and recently opened gifts (saved in the visitor's browser).

- Single file: `index.html` (no build step). Artwork in `assets/` made with Magnific.
- Affiliate links use the Amazon Associates tag `thegifts03-21` (`TAG` near the top of the script).
- Product photos load from Amazon's SiteStripe image links; to override one, add it to `IMGS` keyed by ASIN.
- Prices are the offer prices seen on Amazon.in on 8 Dec 2026 and are not live.

As an Amazon Associate I earn from qualifying purchases.

## Run locally
Open `index.html` through any static server, e.g. `python3 -m http.server`, then visit http://localhost:8000.

## Deploy
Drag the folder onto Netlify Drop, or turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root).
