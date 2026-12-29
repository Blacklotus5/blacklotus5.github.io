# blacklotus5.github.io

Personal portfolio website for **Archit Singh Chauhan**, B.Tech Electronics and Communication Engineering student at Gati Shakti Vishwavidyalaya, Vadodara.

Live site: https://blacklotus5.github.io

## Overview

Built as a lightweight static site (HTML5, CSS3, vanilla JavaScript) with `.nojekyll` enabled for direct, zero-build deployment on GitHub Pages.

- **Responsive layout** with desktop and mobile navigation
- **Dark and light themes** with `localStorage` persistence
- **Interactive project filtering** across Embedded & Hardware, Signal & Comms, Control & Robotics, HDL & Architecture, and ML & Software
- **Accessible semantics** including skip link, ARIA attributes, and keyboard-friendly controls
- **Zero emojis and zero external build dependencies**

## Structure

```text
.
├── .nojekyll               # Serves site directly on GitHub Pages
├── index.html              # Portfolio markup and content
├── assets/
│   ├── css/
│   │   └── styles.css      # Design tokens, responsive grid, light/dark themes
│   └── js/
│       └── main.js         # Theme switcher, mobile menu, category filter
├── LICENSE
└── README.md
```

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
