# WebD

A small collection of front-end web demos and exercises built with plain HTML, CSS and JavaScript. This repository is a learning / demo playground that contains two standalone pages you can open in the browser: a To‑Do application and an E‑commerce landing / product listing page.

> Language: HTML (plain static pages)

## Projects in this repo

- `index.html` — A small To‑Do application demonstration (HTML + CSS + script.js). Contains UI for adding tasks, filtering, and simple stats.
- `E-commerce` — A full-page static E‑commerce landing / product listing HTML page (includes inline CSS and JS). Note: the file is an HTML document but currently named `E-commerce` in the repo root; you can rename it to `E-commerce.html` if you prefer a `.html` extension for local editing/preview tools.

## Features

- Clean, responsive layouts using CSS Grid/Flexbox and custom properties
- Interactive UI implemented with vanilla JavaScript (add to cart alerts, wishlist toggle, filter buttons, basic search behavior)
- Mobile-responsive styles with breakpoints at 768px and 480px

## How to view locally

These are static HTML files — the simplest way to open them is with your browser.

Option A — Open directly
- Double-click `index.html` (or `E-commerce` if your OS recognizes it as HTML) to open in your default browser.

Option B — Run a lightweight local server (recommended)
- From the repository root run:

```bash
# Python 3 built-in server
python3 -m http.server 8000
```

- Open http://localhost:8000/index.html for the To‑Do app
- Open http://localhost:8000/E-commerce for the E‑commerce page (or `E-commerce.html` if you rename it)

Option C — VS Code Live Server
- Install the Live Server extension and click "Go Live" to preview and get automatic reload while editing.

## Development notes

- These pages are built with plain HTML/CSS/JavaScript. There are no build steps or package managers required.
- If you add new files, keep consistent naming and add a brief note to this README.
- Consider splitting the large inline stylesheet in `E-commerce` into a separate CSS file (e.g. `ecommerce.css`) for easier editing.

## Recommended improvements (ideas)

- Add a proper product data model (JSON) and render products dynamically instead of hard-coding product cards
- Persist To‑Do items to localStorage so they survive page reloads
- Add accessibility improvements (semantic landmarks, ARIA labels, keyboard focus states)
- Add unit or integration tests where applicable (e.g. test helper functions if moving JS into modules)

## Contributing

Contributions are welcome. If you plan to contribute:

1. Fork the repository
2. Create a feature branch (git checkout -b feat/your-feature)
3. Commit your changes and open a pull request with a clear description of what you changed and why

If you'd like help deciding what to work on, see the "Recommended improvements" section above.

## License

No license is specified in this repository. If you want to publish the project under an open-source license, add a `LICENSE` file (for example the MIT license) and update this README.

## Contact

If you have questions about the code or want to collaborate, open an issue or contact the repository owner: @OmSinghal09
