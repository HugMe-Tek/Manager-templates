# Manager-templates

## GitHub Pages

This repository contains a static dashboard preview. GitHub Actions publishes it
to [https://hugme-tek.github.io/Manager-templates/](https://hugme-tek.github.io/Manager-templates/)
whenever changes are pushed to `main`.

Before the first deployment, open the repository's **Settings → Pages** and set
**Build and deployment → Source** to **GitHub Actions**. Then run the
`Deploy static site to GitHub Pages` workflow from the **Actions** tab (or push
to `main`). Later pushes to `main` deploy automatically. The page entry point is
`index.html`.
