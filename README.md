# Mohamed Gouda — personal site

Single-page portfolio: about, experience, projects, skills and contact.
Plain HTML and CSS, no JavaScript, no build step, no third-party requests.
The only font is a self-hosted Inter subset; everything else is local.

Deployed with GitHub Pages from the repository root.

## Project screenshots

Each project card is one carousel: one screenshot at a time inside the card, swipeable, with arrows and dots so a visitor can see there is more than one image. To add a screenshot:

1. Drop the file in `assets/img/` named `<project>-<n>.jpg`, e.g. `sahabat-masjid-2.jpg`.
2. In `index.html`, add one `<figure class="shot" id="<project>-<n>">` line inside that card's `.gallery`, copying the one above it and changing the `src`, `width`, `height` and `alt`.
3. Add one `<li><a href="#<project>-<n>">` line to that card's `.thumbs` list (create the list if the card has none). The thumbs list is the no-JavaScript fallback; the script hides it and builds the dots and arrows from the slides, so nothing else needs editing.

Rules: 1 to 6 images per card. `width` and `height` must be the file's real pixel size so the card never shifts while loading. The first figure is the image the card opens on. All slides share one aspect ratio (`--frame` on the `.gallery`, currently `1200 / 750`), which keeps the card height fixed as you swipe; a portrait screenshot needs `--frame` changed to match. With one image the card shows no arrows or dots. `styles.css` is linked with a `?v=` query: bump it whenever you change the CSS so a cached stylesheet cannot pair with new HTML.
