# Pre-update baseline — hoitokotikuikanpesa.fi
Captured 09-12-2026, before any update is applied via Atarim Claro.

## Versions before

| Component | Version | Update waiting |
|---|---|---|
| WordPress core | 7.1.5 | 7.2 (minor), auto-updates OFF |
| PHP | 8.3.37 | - |
| MariaDB | 10.11.19 | - |
| NextGEN Gallery | 4.6.2 | 4.7.0 |
| All other 17 plugins | latest | none |
| Workstation Pro (child) | 1.1.3 | none |
| Genesis (parent) | 3.6.2 | none |
| Twenty Twenty-Five (unused) | 1.5 | none |

Plugins installed: 18 (17 active, 1 inactive: Smash Balloon Facebook Feed 4.17.0)

## Page readings before

| Page | URL | HTTP | Title | Yoast version in source |
|---|---|---|---|---|
| Etusivu | / | 200 | Etusivu - Hoitokoti Kuikanpesä | 29.0 |
| Galleria | /galleria/ | 200 | Galleria - Hoitokoti Kuikanpesä | 29.0 |
| Omavalvontasuunnitelmat | /omavalvontasuunnitelmat/ | 200 | Omavalvontasuunnitelmat - Hoitokoti Kuikanpesä | 29.0 |

All three: lang="fi", robots "index, follow", canonical present, og:site_name "Hoitokoti Kuikanpesä", no redirect.

## Lighthouse before (desktop)

| Page | Perf | A11y | Best practices | SEO | LCP | CLS | SI | TBT | FCP | Page weight |
|---|---|---|---|---|---|---|---|---|---|---|
| / | 90 | 94 | 73 | 100 | 1.8 s | 0.024 | 1.4 s | 0 ms | 0.9 s | 16,239 KiB |
| /galleria/ | 96 | 96 | 58 | 100 | 1.1 s | 0.012 | 1.3 s | 0 ms | 0.9 s | 4,728 KiB |

Known failing audits before (so they are not mistaken for new damage):
- Home: browser console errors logged; third-party cookies (1); colour contrast; label/name mismatch; list markup; unsized images.
- Galleria: deprecated API (1 warning); third-party cookies (1); colour contrast; back/forward cache blocked (1 reason).

## Screenshots before (full page, 1280px)

- Home: https://atarim-wpfeedback-image.s3.eu-west-1.amazonaws.com/tmp/urlbox/8157a47a-cf7c-4070-adc3-72f513ee0e7d.png
- Galleria: https://atarim-wpfeedback-image.s3.eu-west-1.amazonaws.com/tmp/urlbox/70886b54-7bbf-4d4f-b1dd-212e65f76935.png

## Rollback point

JetBackup snapshot snap_2026-12-09_112650_054ed4e9e3795e61d704ef12
Files + database, 789.55 MB, completed 11:28:46 UTC, Default (Local) destination, not deleted, not locked.
Staging copy also verified: https://hoitokotikuikanpesa.wsdfy.com/ (HTTP 200, same home page as live).

## What to re-check after the updates

1. Core and plugin versions moved as expected; nothing else moved.
2. The three pages above: HTTP 200, same titles, same canonical, no redirect.
3. Galleria is the key page — NextGEN Gallery 4.6.2 to 4.7.0 is the plugin update. 7 galleries, 51 pictures.
4. Home page: MetaSlider slideshow (4 slides), Blox Lite content block, Facebook feed still rendering.
5. Lighthouse re-run on both pages, compared against the table above.
6. Screenshots re-taken and compared.
7. PHP error log read for new entries.
8. Vulnerability re-scan.
