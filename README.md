# iNWEB Photo Card Studio

A standalone browser-based photo-card creator. Paste a direct image URL, customize the brand label, date, and call-to-action text, preview the design, and export a 1200 × 1200 PNG or JPG.

## Live app
https://inweb-official.github.io/iNWEB-Photo-Card-Studio/

## Features
- Direct HTTP/HTTPS image URL input
- Live preview with editable logo, date, and CTA text
- 1200 × 1200 PNG and JPG export
- Responsive mobile and desktop layout
- No account, backend, or server-side image storage

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Image and export limitations
Use a direct image URL, not a webpage URL. The image host must permit cross-origin access (CORS) for canvas export. A browser may display an image while still blocking export if the host does not grant CORS permission. This app does not proxy, upload, or store submitted images.

## Deployment
GitHub Actions deploys the repository root to GitHub Pages when changes are pushed to `main`. In **Settings → Pages**, select **GitHub Actions** as the build and deployment source if it is not already selected.

## Project boundary
This repository is an independent project and is not currently integrated with iNWEB Framework.

## License
MIT. See [LICENSE](LICENSE).
