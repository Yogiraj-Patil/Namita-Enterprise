# Namita Enterprise

A responsive, single-page website for Namita Enterprise, a Pune-based electrical contractor.

## Business details represented

- **Business name:** Namita Enterprise (नमिता एंटरप्राइज)
- **Location:** HV7W+C2F, Mahada Colony, MHBoard, Yerawada, Pune, Maharashtra 411006
- **Enquiries:** [namitaenterprise95@gmail.com](mailto:namitaenterprise95@gmail.com)
- **License:** The business states it holds an electrical contractor license issued by the Government of Maharashtra.
- **Reported work:** ZP school maintenance; Gram Panchayat road streetlight repairs; government office wiring; water pump connections; private society and commercial building electrical work; subcontracting for established electrical contractors.
- **Map display:** Approximate 2 km Yerawada view centered on Tridal Nagar/Nagpur Chawl, labelled for Shastri Nagar and Nagpur Chawl; exact business pin is omitted.

The license statement is based on information supplied by the business owner and has not been independently verified. No license number, phone number, or opening hours were provided, so the site does not invent or display them. The Google profile showed a “temporarily closed” status when checked on December 20, 2026; confirm the current status with the owner before adding it to the site.

## Project files

- [`index.html`](./index.html) — page content, enquiry form, metadata, map, and structured business data
- [`sitemap.xml`](./sitemap.xml) — the public page URL for search engine discovery
- [`styles.css`](./styles.css) — layout, visual design, and responsive styles
- [`script.js`](./script.js) — accessible mobile navigation behavior
- [`.github/workflows/pages.yml`](./.github/workflows/pages.yml) — GitHub Pages deployment workflow

This is a static site with no build step, package manager, or custom backend. The enquiry form posts to Formspree at `https://formspree.io/f/xrpkypyl`; the public endpoint is not a secret.

## Enquiry form

The form collects a name, email address, phone number, and work enquiry. It requires consent because Formspree processes the submission before forwarding it. Configure the Formspree recipient as `namitaenterprise95@gmail.com` and verify that address in the Formspree account before accepting enquiries. Do not remove the form's processing notice or consent checkbox, and do not put account credentials or API keys in this static site.

## Preview locally

Open `index.html` in a browser, or run a local server from the project directory:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`. The embedded approximate-area map requires an internet connection.

## Deployment

After deployment, submit `https://yogiraj-patil.github.io/Namita-Enterprise/sitemap.xml` in Google Search Console to help Google discover the page. A sitemap does not guarantee indexing or search ranking.

The public site is hosted with GitHub Pages at [yogiraj-patil.github.io/Namita-Enterprise](https://yogiraj-patil.github.io/Namita-Enterprise/). Pushes to `main` run the workflow in `.github/workflows/pages.yml` and publish the repository root.

## Content and design guidance

- Keep the site responsive and keyboard accessible; preserve visible focus states and the mobile menu's Escape/link-close behavior.
- Keep the written address, but do not restore exact map coordinates, pin, directions, or Google Business Profile links without the owner's request.
- Keep the map generalized around Yerawada to include Shastri Nagar and Nagpur Chawl; do not present its approximate 2 km view as a service-radius claim.
- Keep license copy to the general licensed-contractor statement supplied by the owner; do not add authorization-scope details.
- Keep the Formspree processing notice and required consent checkbox with the enquiry form.
- Do not add unconfirmed phone numbers, emails, hours, license identifiers, project history, customer names, certifications, or service categories.
- Do not present the license summary graphic as an official government document or seal.
- Confirm business details with the owner before changing public claims.
