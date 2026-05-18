# Vogue & Valor — accessibility audit pages

Two builds of the Vogue & Valor boutique home page, hosted side by side so a WAVE accessibility scan can be run against each.

| URL | Build |
|-----|-------|
| `/` (index.html) | **Baseline** — original page with seventeen accessibility defects. WAVE scan = Figure 1 of the conformance report. |
| `/remediated/` | **Remediated** — same page with every WAVE Error, Contrast Error and Alert cleared. WAVE scan = Figure 2. |

## How to scan

1. Install the WAVE WebAIM Chrome extension.
2. Open each URL above.
3. Click the WAVE toolbar icon and screenshot the left-hand Summary panel.

The baseline should report 8 Errors, ~9 Contrast Errors, ~8 Alerts and an AIM Score around 4.8 / 10.
The remediated build should report 0 Errors, 0 Contrast Errors, 0 Alerts and an AIM Score of 10 / 10.
