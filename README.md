# Portfolio V2 Iteration

Independent development and deployment copy of the Portfolio V2 website.

## Project Structure

```text
.
├── index.html
├── app.js
├── style.css
├── easterEgg.js
├── cloudbase-sdk.min.js
├── favicon.svg
├── hero-illus.png
├── sidebar-logo.png
└── archive/
    └── original-docs/
```

## Local Preview

Because this is a static site, it can be previewed with any local static server:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://localhost:4173/
```

## Deployment

This repository deploys with GitHub Pages through `.github/workflows/pages.yml`.
After the repository is pushed to GitHub, enable Pages with source set to
`GitHub Actions`.

For a repository named `portfolio-v2-iteration`, the public URL will be:

```text
https://erem1ka.github.io/portfolio-v2-iteration/
```

## Relationship To The Original Site

This project is intentionally separated from the original portfolio repository.
Changes here do not affect:

```text
https://erem1ka.github.io/portfolio/v2/
```

To publish improvements back to the original site, manually copy the selected
files into the original repository and push from there.
