# Chopcherry — Portfolio

A responsive, single-page portfolio for an independent 3D artist and illustrator.

## Project structure

- `index.html` — page structure and content
- `css/style.css` — visual design, layout and responsive styles
- `js/script.js` — project gallery filters
- `assets/` — artwork, renders, illustrations and other media
- `.github/workflows/pages.yml` — GitHub Pages deployment

## Add your artwork

1. Upload an image to `assets/` (for example, `assets/opium-bird.webp`).
2. Open `index.html` and find the matching project card in the Selected Work section.
3. Replace its abstract placeholder visual with an image element, e.g.:
   `<img class="project-image" src="assets/opium-bird.webp" alt="3D render of the Opium Bird">`
4. Add the same class to the hero artwork if you want to feature a standout piece.
5. Update each project's title, category and description so the site reflects real work.

Use compressed WebP or AVIF images where possible. Keep originals locally and export web-sized images (roughly 1600–2200px on the long edge).

## Local preview

Open `index.html` in a browser. No build step or package installation is required.

## Deployment

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the site when changes are pushed to `main`. In the repository's Settings → Pages, the source should be set to **GitHub Actions**.
