# Bajusz Bea — Personal Website

A multilingual personal website for Bajusz Beáta, a holistic mentor and consultant based in Hungary. The site presents her practice, her philosophical book *Mr. Mici*, and a contact form for prospective clients.

## Overview

The site is built entirely with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, no dependencies. All three language versions share a single stylesheet and script, keeping the codebase minimal and straightforward to maintain.

### Pages

| File | Language | Purpose |
|------|----------|---------|
| `index.html` | Hungarian | Main landing page |
| `index_de.html` | German | German translation |
| `index_it.html` | Italian | Italian translation |
| `mr-mici.html` | Hungarian | Book presentation page |
| `mr-mici_de.html` | German | — |
| `mr-mici_it.html` | Italian | — |
| `adatkezeles.html` | Hungarian | GDPR / privacy policy |
| `adatkezeles_de.html` | German | — |
| `adatkezeles_it.html` | Italian | — |

## Features

- **Sticky header** with a hamburger navigation menu on mobile
- **Language switcher** — dropdown flag buttons linking between the HU / DE / IT versions of each page
- **Hero section** — full-width background image with an overlaid quote
- **Intro / About section** — profile photo alongside a biographical text
- **Service cards** — three consultation types (Nutrition, Soul-Healing, Universal Life Order), responsive flex layout
- **Mr. Mici preview** — teaser section linking to the dedicated book page
- **Image gallery** — horizontally scrollable slider with 16 photos, previous/next controls, and automatic adjustment on window resize
- **Contact form** — handled by [Formspree](https://formspree.io), no server-side code required
- **Privacy policy pages** — GDPR-compliant data handling disclosure in all three languages

## Tech Stack

| Concern | Solution |
|---------|---------|
| Markup | HTML5 |
| Styling | CSS3 (custom, no framework) |
| Interactivity | Vanilla JavaScript |
| Form backend | Formspree |
| Fonts | Georgia (system serif) |
| Hosting | Static (any web server or CDN) |

## Project Structure

```
.
├── index.html           # Main page (HU)
├── index_de.html        # Main page (DE)
├── index_it.html        # Main page (IT)
├── mr-mici.html         # Book page (HU)
├── mr-mici_de.html      # Book page (DE)
├── mr-mici_it.html      # Book page (IT)
├── adatkezeles.html     # Privacy policy (HU)
├── adatkezeles_de.html  # Privacy policy (DE)
├── adatkezeles_it.html  # Privacy policy (IT)
├── style.css            # Shared stylesheet
├── script.js            # Shared JavaScript (menu + gallery)
├── profilkep.jpg        # Profile photo
├── gallery1–16.jpg      # Gallery images
├── kep1–5.jpg           # Book illustration images
└── cica a kertben.jpeg  # Hero background image
```

## Local Development

No build step is required. Open any HTML file directly in a browser, or serve the directory with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

## Deployment

Drop all files onto any static host (GitHub Pages, Netlify, Vercel, a shared hosting provider, etc.). No environment variables or server-side configuration are needed — the contact form is delegated entirely to Formspree.

---
