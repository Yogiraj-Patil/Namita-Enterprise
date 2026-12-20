# Namita Enterprise

A responsive, single-page website for Namita Enterprise, a Pune-based electrical contractor.

## Business details represented

- **Business name:** Namita Enterprise (नमिता एंटरप्राइज)
- **Location:** HV7W+C2F, Mahada Colony, MHBoard, Yerawada, Pune, Maharashtra 411006
- **License scope:** The business owner states that a Government of Maharashtra electrical contractor license authorizes electrical installation work across all voltage levels in the state.
- **Google Business Profile:** [Namita Enterprise](https://maps.app.goo.gl/HzkLp9QUs9ji294a6)

The license statement is based on information supplied by the business owner and has not been independently verified. No license number, phone number, email address, or opening hours were provided, so the site does not invent or display them. The Google profile showed a “temporarily closed” status when checked on December 20, 2026; confirm the current status with the owner before adding it to the site.

## Project files

- [`index.html`](./index.html) — page content, metadata, map, and structured business data
- [`styles.css`](./styles.css) — layout, visual design, and responsive styles
- [`script.js`](./script.js) — accessible mobile navigation behavior
- [`.github/workflows/pages.yml`](./.github/workflows/pages.yml) — GitHub Pages deployment workflow

This is a static site: it has no build step, package manager, backend, or enquiry form.

## Preview locally

Open `index.html` in a browser, or run a local server from the project directory:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`. The embedded map and external Google links require an internet connection.

## Deployment

The public site is hosted with GitHub Pages at [yogiraj-patil.github.io/Namita-Enterprise](https://yogiraj-patil.github.io/Namita-Enterprise/). Pushes to `main` run the workflow in `.github/workflows/pages.yml` and publish the repository root.

`AI-Handoff.md` is intentionally kept on the separate `ai-handoff` branch and is not part of the deployed `main` branch.

## Content and design guidance

- Keep the site responsive and keyboard accessible; preserve visible focus states and the mobile menu's Escape/link-close behavior.
- Do not add unconfirmed phone numbers, emails, hours, license identifiers, project history, customer names, certifications, or service categories.
- Do not present the license summary graphic as an official government document or seal.
- Confirm business details with the owner before changing public claims.
