# Manager-templates

## GitHub Pages

This repository contains a static dashboard preview. GitHub Actions publishes it
to [https://hugme-tek.github.io/Manager-templates/](https://hugme-tek.github.io/Manager-templates/)
whenever changes are pushed to `main`.

The workflow is in `.github/workflows/pages.yml` and initializes Pages with
GitHub Actions. If repository or organization settings prevent automatic setup,
set **Pages → Build and deployment → Source** to **GitHub Actions**. The page
entry point is `index.html`.
