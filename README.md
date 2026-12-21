# Fading West website

Static site for Fading West (fadingwest.com): Home, About, Who We Serve, Home Collections, Portfolio with 18 project pages, Careers, Warranty and Contact.

Exported from the Fading West design canvases. Plain HTML, CSS and JavaScript, with no build step and nothing to install.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `our-story.html` | Our Story |
| `our-team.html` | Our Team |
| `faqs.html` | FAQs |
| `municipalities-nonprofits.html` | Municipalities & Nonprofits |
| `developers.html` | Developers |
| `homeowners.html` | Homeowners |
| `home-collections.html` | Home Collections (Cypress, Aspen, Redwood) |
| `portfolio.html` | Portfolio: all projects |
| `careers.html` | Careers |
| `warranty.html` | Warranty |
| `contact.html` | Contact Us |
| `contact-sales.html` | Contact our sales team (inquiry form) |

Project pages, linked from `portfolio.html` and to each other with previous/next links:

`the-farm.html`, `the-midland.html`, `adams-way.html`, `cdot-workforce-housing.html`, `ilium.html`, `kit-carson.html`, `lahaina.html`, `the-larkspur.html`, `pinion-park.html`, `quartz-at-poncha-meadows.html`, `rock-creek.html`, `sawmill-meadow-village.html`, `sawtooth.html`, `the-crossing.html`, `the-village-at-spruce-hill.html`, `townhomes-at-8th-street.html`, `waterview.html`, `wetterhorn-homes.html`

## Folders

- `js/dc-lite.js`: a small runtime that renders each page's template and runs its interactions (menus, dropdowns, galleries and lightboxes, carousels, FAQ accordions, the contact form steps). Each page's markup sits in `<template id="page">` and its own logic in a `<script>` at the bottom of that page. Each page's styles are in a `<style>` block in its `<head>`.
- `assets/`: every photo, logo and video. Files are named by ID; the pages reference them directly. The three videos (Home hero, Our Story, Sawmill Meadow Village) are 14–18 MB each.

## Run it locally

Serve the folder (opening the files straight from disk can block some features):

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish with GitHub Pages

1. In the repository, go to **Settings › Pages**.
2. Set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. To use a custom domain, enter it on the same page and add the DNS record GitHub shows you.

## Before launch

- **Contact forms.** The forms walk through their steps and show a thank-you, but they don't send anything yet. Connect a form service (Formspree, Basin or similar) in each page's form handler.
- **Links with no page yet.** These menu and footer links still point to `#`: Financing, Builders & Dealers, Press, Offsite Construction Summit, Precision Contractor Partnership, DHHL Partnership, For Sale, the LinkedIn / Facebook / Instagram icons, and on the Warranty page "File a claim" and "Read the full terms".
- **Phone layout.** Four pages are wider than a phone screen at 390 px and scroll sideways:
  - `index.html`: the Home page is set to a fixed 1440 px width.
  - `our-team.html`: one intro paragraph has a fixed 948 px width.
  - `warranty.html`: one large heading doesn't wrap.
  - `contact-sales.html`: the form fields are a few pixels too wide.
  The other pages fit a phone screen.
- **Fonts.** Saira and Montserrat load from Google Fonts.
