# SonoUnfold website

Static project website for **SonoUnfold: Benchmarking Ultrasound Video Understanding as Evidence Unfolds**.

## Local preview

The site has no build dependency. Run `python -m http.server 8080` from this directory and open `http://localhost:8080`.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository root on every push to `main` or `master`. In the repository settings, set Pages to **GitHub Actions** if it is not already enabled.

## Before public release

Update the Paper and Citation links in `index.html` after the arXiv identifier is available. Add the final PDF and supplementary material under `assets/` when those files are ready. The current website uses only text and CSS visuals, so it can be deployed before the final figures are exported.

Pages source is configured through GitHub Actions.
