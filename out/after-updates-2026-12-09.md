# Post-update check — hoitokotikuikanpesa.fi
Checked 09-12-2026, after the core and plugin updates were applied via Atarim Claro.
Compare against baseline-before-updates-2026-12-09.md.

## Versions

| Component | Before | After | Result |
|---|---|---|---|
| WordPress core | 7.1.5 | 7.2 | Applied, minor release |
| NextGEN Gallery | 4.6.2 | 4.7.0 | Applied |
| Other 17 plugins | current | unchanged | No change |
| Workstation Pro (child) | 1.1.3 | 1.1.3 | No change |
| Genesis (parent) | 3.6.2 | 3.6.2 | No change |
| Themes installed | 3 | 4 | Ipsum 1.0 added by the core update (WP 7.2 default theme, inactive) |

Pending updates after: none.

## Pages

| Page | HTTP | Title | Canonical | Redirect |
|---|---|---|---|---|
| / | 200 | unchanged | unchanged | none |
| /galleria/ | 200 | unchanged | unchanged | none |
| /omavalvontasuunnitelmat/ | 200 (checked before only) | - | - | - |

Home page screenshot: 1280x10979 before AND after, identical height. Only the MetaSlider
slide and the Facebook feed posts differ, which is normal rotation.
Gallery page screenshot: byte-identical before and after (same md5).

## Lighthouse (desktop)

| Page | Perf | A11y | Best practices | SEO | LCP | CLS | SI | Weight |
|---|---|---|---|---|---|---|---|---|
| / before | 90 | 94 | 73 | 100 | 1.8 s | 0.024 | 1.4 s | 16,239 KiB |
| / after | 79 | 94 | 73 | 100 | 2.5 s | 0.022 | 2.4 s | 16,239 KiB |
| /galleria/ before | 96 | 96 | 58 | 100 | 1.1 s | 0.012 | 1.3 s | 4,728 KiB |
| /galleria/ after | 92 | 96 | 58 | 100 | 1.4 s | 0.001 | 1.6 s | 4,731 KiB |

Page weight unchanged, so the drop is server response time, not new assets.

## Vulnerability scan

1 of 23 components vulnerable, unchanged: Blox Lite 1.2.8, CVE-2025-62940, medium 6.5,
no fix, verdict replace. Core no longer behind. 2 abandoned, 3 untracked.

## Findings

1. Ipsum 1.0 theme added by the core update. Expected, inactive, harmless.
2. Gallery page prints "no images were found" under "Tapahtumia ja reissuja vuosien takaa".
   PRE-EXISTING, not update damage: gallery gid 8 holds 0 pictures in wp_ngg_pictures, and
   the total is still 51 pictures across 7 galleries, same as the baseline. Content fix, not
   an update fix.
3. Home page performance 90 -> 79, gallery 96 -> 92. PHP-FPM logs "executing too slow"
   warnings on POST /index.php every ~55 seconds, 5-6 seconds each, still ongoing. Pattern
   suggests the Wordfence scan/WAF installed earlier today rather than the core update.
   Re-run Lighthouse once Wordfence's first scan finishes.

## Known gap in the baseline

The PHP error log was NOT captured before the updates, so the
`PHP Warning: Undefined array key "type"` entries in wp-includes/rest-api.php (a core file,
continuing under 7.2 at new line numbers) cannot be attributed to the update either way.
Capture the error log in future baselines.

## Rollback point still available

JetBackup snapshot snap_2026-12-09_112650_054ed4e9e3795e61d704ef12, files + database,
789.55 MB, taken before the updates. Staging copy: https://hoitokotikuikanpesa.wsdfy.com/

## Screenshots

screenshots/home_before.png, screenshots/home_after.png,
screenshots/galleria_after.png, screenshots/galleria_empty_gallery.png
