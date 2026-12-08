# Santa Gift Finder

A mobile-first Christmas, Secret Santa and New Year gift finder. Swipe right for the dark filter screen, pick words that describe your friend (vibe, colours, field, hobbies, budget), press **Show gifts** and swipe left through 101 Amazon.in picks. Gifts are grouped into 24 categories (Hot Wheels specials, RC & drones, viral & trending, crazy & fun, toys big & mini, big gifts, skin care & beauty, for her, for him, EDC & pocket kit, audio & tech, fancy & luxe, creative & DIY, cozy & home); tap a category tile on the home card or pick several on the filter screen. Each gift opens an animated popup with a wishlist heart and an **Open on Amazon** button; the cart menu keeps the wishlist and recently opened gifts (saved in the visitor's browser).

- Single file `index.html`, no build step. Motion by GSAP 3.12.5 (cdnjs).
- Artwork in `assets/` made with Magnific: green-and-white gift-box sticker illustrations: one per product for the original 30 (`assets/g/<ASIN>.jpg`), one per category for the rest (`assets/c/<category>.jpg`), plus the banner and the background. These are illustrations, not product photos.
- Affiliate links use the Amazon Associates tag `thegifts03-21` (`TAG` near the top of the script).
- Prices are the offer prices seen on Amazon.in on 8–9 Dec 2026 and are not live.

As an Amazon Associate I earn from qualifying purchases.

## Run locally
Serve the folder with any static server, e.g. `python3 -m http.server`, then open http://localhost:8000.

## Deploy
Turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root), or drag the folder onto Netlify Drop.
