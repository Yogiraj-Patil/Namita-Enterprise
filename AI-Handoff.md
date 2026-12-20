# AI Handoff: Namita Enterprise Website

## Purpose

This repository contains the public business website for Namita Enterprise, a Pune-based electrical contractor. The goal is to describe owner-provided project experience, accept customer enquiries, provide the business email, and show a generalized local area.

## Business context and content boundaries

- Business name: Namita Enterprise; Marathi listing name: नमिता एंटरप्राइज.
- A Google Business Profile informed initial address research. Do not link it from the site because it exposes the exact map pin.
- Listed address: HV7W+C2F, Mahada Colony, MHBoard, Yerawada, Pune, Maharashtra 411006.
- Enquiries email supplied by the owner: namitaenterprise95@gmail.com.
- Enquiry form posts to the public Formspree endpoint `https://formspree.io/f/xrpkypyl`. It collects name, email, phone, and work details; visitors must consent to Formspree processing and forwarding their submission.
- The Formspree account must have `namitaenterprise95@gmail.com` configured and verified as the recipient. The endpoint is public and is not an API secret; never add account credentials or API keys to this static site.
- Owner-provided work experience: ZP school maintenance; Gram Panchayat road streetlight repairs; government office wiring; water pump electrical connections; private society and commercial building electrical work; subcontracting with established electrical contractors.
- Location preference: keep the written address, but omit exact map coordinates, the business pin, direct profile links, and directions links. The map query is a generalized area around Tridal Nagar/Nagpur Chawl, Yerawada, at zoom 15; label it “Shastri Nagar & Nagpur Chawl” and approximately 2 km. This is not a service-radius claim.
- Google controls map boundary styling. If a red locality boundary appears, the view should include Nagpur Chawl; do not claim the boundary is custom drawn.
- The business states it holds an electrical contractor license issued by the Government of Maharashtra. Keep public license copy general; do not describe detailed authorization scope.
- That license statement has not been independently verified. No license number, copy, expiry date, phone number, or opening hours were supplied.
- The Google profile showed “temporarily closed” when checked on December 20, 2026. The website intentionally omits that status; confirm it with the owner before changing public content.

Do not invent project history, customer names, years of experience, certifications, alternative contact details, or license particulars. The work categories above were supplied by the owner; do not add unconfirmed ones. Use the supplied email for enquiries. Do not restore exact coordinates or profile/directions links without the owner's request. Do not make the license summary graphic look like an official government document or seal.

## Project structure

- `index.html` holds the single-page content, metadata, postal-address data, Formspree enquiry form, contact links, and generalized Google Maps embed.
- `styles.css` contains the responsive visual system and layouts.
- `script.js` controls the mobile navigation menu.
- `.github/workflows/pages.yml` publishes the repository root to GitHub Pages.
- `ReadMe.md` on `main` contains setup and deployment notes.

This is plain HTML, CSS, and JavaScript with no package manager, build step, or custom backend. Formspree handles enquiry submissions. Keep the relative asset paths (`./styles.css` and `./script.js`) so the site continues to work at the GitHub Pages project subpath.

## Design and behavior to preserve

- The visual system uses a warm off-white background, deep green, and lime accent, with inline SVG artwork rather than external stock images.
- Preserve responsive behavior, semantic headings, visible keyboard focus, reduced-motion support, and accessible labels.
- The mobile menu must open from its button and close on Escape or when a navigation link is selected.
- Keep the required Formspree consent checkbox and processing notice with the form. Do not submit fabricated customer details to the live endpoint for testing.
- The generalized map embed and enquiry form require an internet connection.

## GitHub Pages and branches

- Repository: https://github.com/Yogiraj-Patil/Namita-Enterprise
- Public site: https://yogiraj-patil.github.io/Namita-Enterprise/
- `main` is the production branch. Pushes to `main` run the Pages workflow; changes on `ai-handoff` alone do not publish.
- The Pages publishing source is GitHub Actions. It was configured in repository settings. Do not set `enablement: true` on `actions/configure-pages` with the default `GITHUB_TOKEN`; that input requires a separate token with additional permissions.
- `AI-Handoff.md` belongs on the separate `ai-handoff` branch as requested. Keep it off `main` unless the owner explicitly asks to merge it.

## Push approval

Before every push to GitHub, ask the owner explicitly: “May I push these changes?” A previous approval, a provided repository or form endpoint, or permission to edit files does not authorize a later push. If approval is not given, leave changes local and wait.

## Local preview and validation

Open `index.html` directly, or run `python -m http.server 8000` from the project directory and visit `http://localhost:8000`. For UI changes, check desktop and mobile layouts, confirm there is no horizontal overflow, and exercise the mobile menu.

## Follow-up details to request from the owner

Before adding stronger business claims or more contact paths, ask for current license particulars and confirmation of the Google profile's operating status. Confirm any additional service categories with the owner, and ensure the Formspree recipient remains verified.
