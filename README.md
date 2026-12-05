# James Barrett · Portfolio

Personal portfolio for **James Barrett**, Machine Learning Engineer (Explainable AI, time series, ML security).

**Live site:** https://jbsec.github.io/portfolio-site/

![Portfolio screenshot](docs/screenshot.png)

## Stack

- Plain HTML, CSS and a small vanilla JS file. No framework, no build step, fast on any connection.
- Responsive layout with light and dark themes (follows the OS, with a manual toggle).
- Accessible: semantic landmarks, skip link, keyboard focus styles, reduced-motion support.
- SEO: meta description, canonical URL, Open Graph / Twitter cards (`og-image.png`), `schema.org/Person` JSON-LD, `sitemap.xml`, `robots.txt`.
- Print stylesheet so the page prints as a clean one-pager.
- GitHub Actions (`.github/workflows/deploy.yml`): validates HTML and checks for broken links on every push and PR, then deploys to GitHub Pages from `main`.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying

In the repo's **Settings → Pages**, set **Source** to **GitHub Actions**. Every push to `main` then checks and deploys the site.

## To do

- [ ] Add repo, demo or paper links to each project card (`.card-links` block in `index.html`).
- [ ] Replace the `JB` monogram with a headshot: put an `<img>` inside `.avatar`.
- [ ] Add DOIs / links for published papers in the Research section.

## License

MIT
