# mbmassie.github.io

Personal portfolio and systems architecture website for Mackenzie Birly Massie, deployed via GitHub Pages.

## Run locally

Serve the static files from the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Structure

- `index.html`, `dossier.html`, `landing.html`, `404.html` — Static pages with strict Content Security Policy
- `css/` — Modular stylesheets (`tokens.css`, `base.css`, `components.css`, `sections.css`, `landing.css`)
- `js/main.js`, `js/modules/` — Vanilla JS modules (`cli.js`, `keynav.js`, `navigation.js`, `reveal.js`, `faq.js`, `contact.js`)
- `assets/`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `.well-known/security.txt` — Static assets and site metadata
