# AM-PAC 6-Clicks Calculator

A lightweight, dependency-free, single-page web app that implements the AM-PAC "6-Clicks" Basic
Mobility and Daily Activity short forms, with automatic scoring and a discharge-destination /
therapy-consult interpretation panel.

**[Open the calculator](ampac_6clicks.html)** &middot; full scoring reference: [`ampac_6clicks.md`](ampac_6clicks.md)

## Features

- **Mode picker** for the two short forms (Basic Mobility / Daily Activity), each with its own
  6-item, 4-point response scale.
- **Live raw score** (6–24 range) as items are answered.
- **A/B interpretation panel**:
  - Panel A (discharge destination): 18–24 → home, ≤17 → facility
  - Panel B (therapy consult): 22–24 → consult may not be needed, 6–17 → triggers PT/OT consult
- **Local persistence only** — responses are saved to the browser's `localStorage` under the key
  `ampac6clicks_calc_v5`. Nothing is transmitted anywhere; there is no backend, analytics, or
  network call in this app.
- **Zero build step** — plain HTML/CSS/JavaScript, no frameworks or CDN dependencies. Works
  offline once loaded.

## Getting started

Clone or download this repository, then open `index.html` (which redirects to
`ampac_6clicks.html`) in any modern browser — no server or build step required.

```bash
git clone <this-repo-url>
cd ampac-6clicks-calculator
open index.html   # or: xdg-open index.html / start index.html
```

To host it, serve the folder with any static file server (GitHub Pages, Netlify, a simple
`python -m http.server`, etc.) and point users at `index.html` or directly at
`ampac_6clicks.html`.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Redirects to `ampac_6clicks.html` (useful as a repo/Pages entry point) |
| `ampac_6clicks.html` | The calculator app |
| `ampac_6clicks.md` | Full item list, scoring anchors, interpretation bands, and references |
| `README.md` | This file |
| `LICENSE` | MIT license plus medical / AM-PAC-instrument notices |
| `.gitignore` | Standard ignores for OS, editor, and Node/Python tooling artifacts |

## Clinical & legal notices

This is a **clinical decision-support convenience tool**, not a validated diagnostic instrument
and not a substitute for clinical judgment. It reproduces publicly described AM-PAC "6-Clicks"
scoring logic but has not been independently validated against the original copyrighted
instrument or normed against Rasch-based AM-PAC scoring. Always follow your institution's
official discharge-planning and therapy-consult policies.

AM-PAC&reg; is a registered trademark of Trustees of Boston University. This project is an
independent, unofficial implementation and is **not** endorsed by, affiliated with, or
distributed by Boston University or CRE Care, LLC, the AM-PAC instrument's licensors. If you
intend to use the official AM-PAC instrument (including item banks, computer-adaptive testing,
or normed/T-scores) in a clinical or commercial setting, obtain proper licensing at
[crecare.com](https://www.crecare.com).

Full terms, including the MIT license for the source code, are in [`LICENSE`](LICENSE).

## Contributing

Issues and pull requests are welcome. Please keep the app dependency-free (no external JS/CSS
libraries) and avoid adding any network calls — the local-only, offline-friendly behavior is a
deliberate design choice for a tool that may handle patient-adjacent clinical scoring.

## References

See [`ampac_6clicks.md`](ampac_6clicks.md#references) for the full Vancouver-style reference list
supporting the scoring and interpretation bands used in this tool.
