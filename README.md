# siddharthkumar.com

**The founder card of Siddharth Kumar, Founder of SteadyData.** SteadyData is a founder-led e-commerce price and stock monitoring service for DTC brands, Shopify stores and online retailers. This site is one screen that points to [steadydata.co](https://steadydata.co), where the offer, FAQ and case studies live.

[![Prices live in the public monitor](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fpublic%2Ffeed.json&search=%22rows_live%22%3A%5Cs%2A%28%5Cd%2B%29%28%5Cd%7B3%7D%29&replace=%241%2C%242&label=prices%20live&color=0B7468)](https://monitor.steadydata.co/) [![Date of the latest published run](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fpublic%2Ffeed.json&query=%24.daily%5B-1%3A%5D.date&label=last%20checked&color=0B7468)](https://monitor.steadydata.co/)

**[Open siddharthkumar.com](https://siddharthkumar.com)** · **[Want this for your competitors? Free sample](https://steadydata.co/contact/)**

![The link picture of siddharthkumar.com: a photo of Siddharth Kumar beside his name, Founder, SteadyData, and the line E-commerce price and stock monitoring.](assets/og.png)

Plain HTML and CSS on GitHub Pages: no build step, no scripts, no forms, no external requests.

| Path | What it is |
|---|---|
| `index.html` | The founder card, with ProfilePage structured data |
| `404.html` | Page shown for broken links (not indexed) |
| `assets/style.css` | All styles (light system v1); bump `?v=` in both HTML files after a change |
| `assets/fonts/` | Plus Jakarta Sans, Latin subset, weights 400 to 700 (SIL Open Font License) |
| `assets/img/siddharth-kumar.webp` | Photo, 800 px; `siddharth-kumar-400.webp` is the 400 px copy |
| `assets/og.png` | Link preview picture, 1200 × 630 |
| `favicon.ico`, `assets/img/icon.svg`, `assets/img/apple-touch-icon.png`, `assets/img/icon-192.png`, `assets/img/logo-512.png`, `site.webmanifest` | The SteadyData mark, the same icon set as steadydata.co (copied from its repo, not edited here) |
| `llms.txt` | Short plain-text summary for AI assistants |
| `robots.txt`, `sitemap.xml` | Crawler rules and the page list |
| `docs/maintainers.md`, `tests/check_canvas.cjs` | The canvas rule for every picture, and its check (`node tests/check_canvas.cjs`) |
| `CNAME` | Serves this site at siddharthkumar.com |
| `.nojekyll` | Serves the files exactly as they are |

`/ecommerce-price-monitor/`, `/job-postings-pipeline/` and `/cross-store-price-comparison/` belong to the GitHub Pages of their own repositories, which live on steadydata.co addresses: [monitor.steadydata.co](https://monitor.steadydata.co/), [jobs.steadydata.co](https://jobs.steadydata.co/) and [compare.steadydata.co](https://compare.steadydata.co/). Those folders must never be created here, so the old addresses keep forwarding.

## Changing the photo

Replace both photo files with square WebP images of the same names (800 × 800 and 400 × 400), then render a new `assets/og.png` with the same photo, on the `#F3F8F7` canvas (`docs/maintainers.md`).
