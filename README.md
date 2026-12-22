# Fading West website

Static site for Fading West (fadingwest.com): Home, About, Who We Serve, Home Collections with a page for each collection, Portfolio with 18 project pages, Careers, Warranty, Financing, For Sale, Contact, Press and the Blog with three posts.

Exported from the Fading West design canvases. Plain HTML, CSS and JavaScript, with no build step and nothing to install.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `our-story.html` | Our Story |
| `our-team.html` | Our Team |
| `faqs.html` | FAQs |
| `financing.html` | Financing: six lending partners |
| `for-sale.html` | For Sale: four Colorado homes, each linked to its listing |
| `municipalities-nonprofits.html` | Municipalities & Nonprofits |
| `developers.html` | Developers |
| `builders-dealers.html` | Builders & Dealers |
| `homeowners.html` | Homeowners |
| `home-collections.html` | Home Collections (Cypress, Aspen, Redwood) |
| `cypress-collection.html` | The Cypress Collection: 12 models with a model picker, specs and floor plans |
| `aspen-collection.html` | The Aspen Collection: 4 models |
| `redwood-collection.html` | The Redwood Collection: 5 models |
| `portfolio.html` | Portfolio: all projects |
| `careers.html` | Careers |
| `warranty.html` | Warranty |
| `contact.html` | Contact Us |
| `contact-sales.html` | Contact our sales team (inquiry form) |
| `press.html` | Press: featured stories, coverage cards and news releases |
| `offsite-construction-summit.html` | Offsite Construction Summit, Los Angeles, June 23, 2026 |
| `precision-contractors-partnership.html` | Precision Contractors partnership announcement, June 2026 |
| `blog.html` | Blog: all posts |
| `blog-western-colorado-university.html` | Post: Western Colorado University (December 16, 2026) |
| `blog-five-years.html` | Post: Five years (November 1, 2026) |
| `blog-west-oahu.html` | Post: West O‘ahu homesteads (October 26, 2026) |

Project pages, linked from `portfolio.html` and to each other with previous/next links:

`the-farm.html`, `the-midland.html`, `adams-way.html`, `cdot-workforce-housing.html`, `ilium.html`, `kit-carson.html`, `lahaina.html`, `the-larkspur.html`, `pinion-park.html`, `quartz-at-poncha-meadows.html`, `rock-creek.html`, `sawmill-meadow-village.html`, `sawtooth.html`, `the-crossing.html`, `the-village-at-spruce-hill.html`, `townhomes-at-8th-street.html`, `waterview.html`, `wetterhorn-homes.html`

## Folders

- `js/dc-lite.js`: a small runtime that renders each page's template and runs its interactions (menus, dropdowns, galleries and lightboxes, carousels, FAQ accordions, the contact form steps). Each page's markup sits in `<template id="page">` and its own logic in a `<script>` at the bottom of that page. Each page's styles are in a `<style>` block in its `<head>`.
- `css/fw-site.css` and `js/fw-menu.js`: shared phone and tablet rules for every page. Below 1024 px wide, the header links are replaced by a MENU button that opens a full-screen menu. The menu is built from the page footer's links, so it always matches the footer.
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
- **Links with no page yet.** These menu and footer links still point to `#`: on the Warranty page, "File a claim" and "Read the full terms".
- **To confirm: Builders & Dealers.** Confirm that the "You, on the site" list applies to every builder in the network (flagged 2026-12-21).
- **To confirm: Financing.** Lender names, numbers, links and claims come from the current fadingwest.com, read 2026-12-21, with light copy edits. Ask each lender to approve its entry.
- **To confirm: collection specs.** Crestone Ranch module width (left off the page: `widths` is empty in `redwood-collection.html`); Maui and Harvard specs; Democrat and Cloud Ranch prices; Ellingwood, Redcloud, Shasta Ranch and Wilson Ranch bed and bath counts; Aspen prices and the 2-car garage. Specs sit in `models()` at the bottom of each page.
- **Collection PDFs.** The Cypress floor plan PDFs, finishes guide and catalog download still open on the current fadingwest.com. Copy them here before the domain moves to this site.
- **For Sale listings.** Homes, bed and bath counts, copy and links come from the current fadingwest.com, read 2026-12-21. Confirm each home is still available and check its bed and bath count against its listing.
- **For Sale photos.** The listing photos are screen-size copies (about 1,200 px wide). Replace them with the originals.
- **Lender logos.** The Financing logos are screen-size PNGs. Replace them with vector files from each lender.
- **Summit presentation.** The Offsite Construction Summit page downloads the PDF from the current fadingwest.com. Copy it here before the domain moves to this site.
- **Blog photos.** The O‘ahu photos and the Sawtooth ribbon-cutting photo are screen-size copies (1,211 px wide). Replace them with the originals.
- **O‘ahu gallery.** The post shows 4 of 47 photos; "View all 47 photos" opens the post on the current fadingwest.com. Add the full gallery here before the domain moves to this site.
- **Fonts.** Saira and Montserrat load from Google Fonts.
