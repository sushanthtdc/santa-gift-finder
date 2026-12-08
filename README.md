# Santa Gift Finder

A mobile-first Christmas, Secret Santa and New Year gift finder. Swipe right for the dark filter screen, pick words that describe your friend (vibe, colours, field, hobbies, budget), press **Show gifts** and swipe left through 30 matching Amazon.in picks. Each gift opens an animated popup with a wishlist heart and an **Open on Amazon** button; the cart menu keeps the wishlist and recently opened gifts (saved in the visitor's browser).

- Single file `index.html`, no build step. Motion by GSAP 3.12.5 (cdnjs).
- Artwork in `assets/` made with Magnific: one green-and-white gift-box illustration per product (`assets/g/<ASIN>.jpg`), the banner and the background. These are illustrations, not product photos.
- Affiliate links use the Amazon Associates tag `thegifts03-21` (`TAG` near the top of the script).
- Prices are the offer prices seen on Amazon.in on 8 Dec 2026 and are not live.

As an Amazon Associate I earn from qualifying purchases.

## Run locally
Serve the folder with any static server, e.g. `python3 -m http.server`, then open http://localhost:8000.

## Deploy
Turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root), or drag the folder onto Netlify Drop.
