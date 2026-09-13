# mever — LUONGiC Portfolio

Personal developer portfolio for Lê Hiền Lương (LUONGiC), themed around
Spider-Man and FC Barcelona.

Live: https://luongic.github.io/mever/

## Stack

Plain HTML, CSS and JavaScript — no build step, no framework, no package
manager. Open `index.html` in a browser and it runs.

Two third-party libraries load from jsDelivr, both pinned:

| Library   | Version | Used for                       |
| --------- | ------- | ------------------------------ |
| AOS       | 2.3.4   | Scroll-reveal animations       |
| GLightbox | 3.3.1   | Project screenshot lightbox    |

Both are optional at runtime: if either CDN request fails the page still
renders and stays interactive, it just loses that one effect.

## Layout

```
index.html          Markup for every section
styles.css          Design system, layout primitives, components, inlined icons
script.js           All behaviour, inside one DOMContentLoaded handler
tools/build-icons.js Regenerates the inlined icon set in styles.css
assets/img/         WebP screenshots, favicons, OG image
assets/files/       Downloadable CV
RESUME.md           CV in markdown
```

### Design system

`styles.css` opens with the token layer: surfaces, ink, borders, offset
shadows and three colour themes (`red`, `blue`, `yellow`). Themes are swapped
by setting `data-theme` on `<html>` — the "Spider-Sense" button cycles them and
persists the choice to `localStorage`. Every foreground/background pair is
annotated with its measured contrast ratio and passes WCAG AA.

The page does not use Bootstrap. The grid and the handful of utilities it
needed (`.row`, `.col-*`, `.d-flex`, `.gy-*`, …) are reimplemented in the
LAYOUT PRIMITIVES section.

### Icons

Bootstrap Icons are inlined into `styles.css` as CSS masks rather than loaded
as a webfont, which drops 86 KB of CSS and a 127 KB WOFF2 for the ~29 glyphs
actually in use. `<i class="bi bi-name">` works exactly as it did.

After adding or removing an icon in the markup, regenerate the block:

```sh
node tools/build-icons.js
```

The script scans `index.html` and `script.js` for `bi-*` class names, fetches
those SVGs from the CDN, and rewrites everything between the
`/* icons:start */` and `/* icons:end */` sentinels. It needs network access
and nothing else — no dependencies.

### Projects

The Trophy Room is rendered from the `projectsData` array in `script.js`. Add
an entry there — `category` must be one of `professional`, `personal` or
`certification` to match the filter buttons — and drop a WebP screenshot into
`assets/img/`.

## Notes

- Right-click anywhere opens a contact menu instead of the browser's own.
  Hold **Shift** to get the native menu back.
- Years of experience are computed from `data-since` on `.years-count`; the
  number in the markup is only the no-JS fallback.
