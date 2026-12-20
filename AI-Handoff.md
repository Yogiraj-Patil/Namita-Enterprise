# AI Handoff: Namita Enterprise Website

## Purpose

This repository contains the public business website for Namita Enterprise, a Pune-based electrical contractor. The goal is to explain the firm's owner-provided license scope, establish its Pune location, and direct visitors to its Google Business Profile and map directions.

## Business context and content boundaries

- Business name: Namita Enterprise; Marathi listing name: नमिता एंटरप्राइज.
- Google Business Profile: https://maps.app.goo.gl/HzkLp9QUs9ji294a6
- Listed address: HV7W+C2F, Mahada Colony, MHBoard, Yerawada, Pune, Maharashtra 411006.
- Enquiries email supplied by the owner: namitaenterprise95@gmail.com.
- The owner states that an electrical contractor license issued by the Government of Maharashtra authorizes Namita Enterprise to perform electrical installation work across all voltage levels in Maharashtra.
- That license statement has not been independently verified. No license number, copy, expiry date, phone number, or opening hours were supplied.
- The Google profile showed “temporarily closed” when checked on December 20, 2026. The website intentionally omits that status; confirm it with the owner before changing public content.

Do not invent service categories (such as residential, commercial, or industrial work), project history, customer names, years of experience, certifications, alternative contact details, or license particulars. Use the supplied email for enquiries. Do not make the license summary graphic look like an official government document or seal.

## Project structure

- `index.html` holds the single-page content, metadata, structured business data, contact links, and Google Maps embed.
- `styles.css` contains the responsive visual system and layouts.
- `script.js` controls the mobile navigation menu.
- `.github/workflows/pages.yml` publishes the repository root to GitHub Pages.
- `ReadMe.md` on `main` contains setup and deployment notes.

This is plain HTML, CSS, and JavaScript. There is no package manager, build step, backend, form handling, or test suite. Keep the relative asset paths (`./styles.css` and `./script.js`) so the site continues to work at the GitHub Pages project subpath.

## Design and behavior to preserve

- The visual system uses a warm off-white background, deep green, and lime accent, with inline SVG artwork rather than external stock images.
- Preserve responsive behavior, semantic headings, visible keyboard focus, reduced-motion support, and accessible labels.
- The mobile menu must open from its button and close on Escape or when a navigation link is selected.
- The map embed and Google links require an internet connection. Do not add a contact form unless a real delivery mechanism is implemented.

## GitHub Pages and branches

- Repository: https://github.com/Yogiraj-Patil/Namita-Enterprise
- Public site: https://yogiraj-patil.github.io/Namita-Enterprise/
- `main` is the production branch. Pushes to `main` run the Pages workflow; changes on `ai-handoff` alone do not publish.
- The Pages publishing source is GitHub Actions. It was configured in repository settings. Do not set `enablement: true` on `actions/configure-pages` with the default `GITHUB_TOKEN`; that input requires a separate token with additional permissions.
- `AI-Handoff.md` belongs on the separate `ai-handoff` branch as requested. Keep it off `main` unless the owner explicitly asks to merge it.

## Local preview and validation

Open `index.html` directly, or run `python -m http.server 8000` from the project directory and visit `http://localhost:8000`. For UI changes, check desktop and mobile layouts, confirm there is no horizontal overflow, and exercise the mobile menu.

## Follow-up details to request from the owner

Before adding stronger business claims or more contact paths, ask for current license particulars and confirmation of the Google profile's operating status. Confirm any additional service categories with the owner.
