# Mohamed Gouda — personal site

Single-page portfolio: about, experience, projects, skills and contact.
Plain HTML and CSS, no JavaScript, no build step, no third-party requests.
The only font is a self-hosted Inter subset; everything else is local.

Deployed with GitHub Pages from the repository root.

## Project screenshots

Each project card holds a small gallery. To add a screenshot:

1. Drop the file in `assets/img/` named `<project>-<n>.jpg`, e.g. `sahabat-masjid-2.jpg`.
2. In `index.html`, add one `<figure class="shot" id="<project>-<n>">` line inside that card's `.gallery`, copying the one above it and changing the `src`, `width`, `height` and `alt`.
3. Add one `<li><a href="#<project>-<n>">` line to that card's `.thumbs` list (create the list if the card has none).

Rules: 1 to 6 images per card. `width` and `height` must be the file's real pixel size so the card never shifts while loading. The first figure is the image the card opens on. The thumbnails are plain links; a few lines of inline script scroll the strip to the chosen image, and with scripting off the links still work. No other files need touching.
