# Mic Fajardo Manuel Portfolio

A static, single-page portfolio. There's no build step: `index.html` and the image folders are the whole site.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `portfolio`.
2. Upload everything in this folder to the repository root: `index.html`, `.nojekyll`, `logos/`, `beetalk-images/` and `hvm-images/`.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to "Deploy from a branch", and pick the `main` branch with the `/ (root)` folder.
4. After a minute or two the site is live at `https://<your-username>.github.io/portfolio/`.

To use `https://<your-username>.github.io/` instead, name the repository `<your-username>.github.io`.

## Editing

All text lives in `index.html`. The case studies and the Experience list are near the bottom, in the `cases` and `jobs` arrays inside the `<script>` tag.
