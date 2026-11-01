# Reclaimed Ventures · Law Office Automation

Official website for the law office automation service of **Reclaimed Ventures LLC** (Conway, Arkansas).

Administrative workflow design and configuration for small law offices: missed-call text-back, new-client intake routing, consultation reminders, document collection, and follow-up workflows.

**Live site:** https://ezduzit501.github.io/Law-Office-Automation-/

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | The full single-page site (HTML, CSS, and JS in one file) |
| `404.html` | Branded "page not found" page |
| `assets/` | Favicon, Apple touch icon, and social share image (`og-image.png`) |
| `robots.txt` | Allows search engines to index the site |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Editing

Everything lives in `index.html`. Contact details appear in four places: the header, the contact card, the footer, and the structured data block in `<head>`. Update all four if the phone, email, or booking link changes.

The booking link is `https://cal.com/james-hensley-6u98pw/30min`.

## Media

Background footage is free-licensed stock from Pexels (Pavel Danilyuk, Sora Shimazaki, Fábio Reis de Abreu). Videos stream from Pexels, load only when scrolled into view, and are skipped entirely for visitors with reduced motion or data saver turned on, who see still frames instead.

## Hosting

Served by GitHub Pages from the `main` branch root. A custom domain can be added later under **Settings → Pages → Custom domain**.

## Disclaimer

Reclaimed Ventures LLC is not a law firm and does not provide legal advice. Services are limited to administrative workflow design and configuration.

© 2026 Reclaimed Ventures LLC. All rights reserved.
