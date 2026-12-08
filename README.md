# Kimi Antonelli — GRIDO1 Racing Systems

A one-page driver site for Kimi Antonelli (driver_012, rookie season with the Mercedes-AMG F1 Team), built as a single self-contained `index.html`.

- **Hero** — WebGL depth-parallax portrait with a Mercedes helmet that burns away and reappears under the cursor, wireframe scan and animated contour backdrop, behind a helmet-shaped loading veil.
- **The season so far** — chequered-flag seam, an 8,004-dot halftone circuit map, a 6-second lap that fills the track, and a cursor reticle.
- **From karts to F1** — seven stepped-corner photo plates on a sticky stack with parallax, a progress rail and letter-by-letter years.
- **From the paddock** — race report, stats panels and a five-round calendar strip over a marching-squares contour field.
- **Keep pushing forward** — cyan-framed footer with the helmet-and-suit figure.

Pure HTML/CSS/JS. three.js and Lenis load from jsDelivr; every image, the 3D helmet, the HDR and the fonts are embedded, so the page works offline-from-assets and on any static host.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

To publish with GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
