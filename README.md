# blacklotus5.github.io

This is the repository for my personal portfolio website, hosted on GitHub Pages at https://blacklotus5.github.io.

The site is built as plain static HTML, CSS, and JavaScript. A `.nojekyll` file is included so GitHub Pages serves the files directly without a build step.

## What It Includes

- Responsive layout with separate desktop and mobile navigation
- Light and dark themes saved in `localStorage`
- Project category filters for Embedded and Hardware, Signal and Comms, Control and Robotics, HDL and Architecture, and ML and Software
- Keyboard-friendly navigation with a skip link and basic ARIA attributes

## Structure

- `.nojekyll` - Tells GitHub Pages to serve the static files as they are.
- `index.html` - Page markup and portfolio content.
- `assets/css/styles.css` - Layout grid, styling variables, and light/dark themes.
- `assets/js/main.js` - Theme toggle, mobile menu handling, and category filtering.
- `LICENSE` - Repository license.
- `README.md` - This file.

## Local Preview

From this folder, start a simple HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.
