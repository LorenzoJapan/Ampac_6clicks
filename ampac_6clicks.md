# AM-PAC "6-Clicks" Calculator

A single-page, no-dependency calculator for the AM-PAC "6-Clicks" Basic Mobility and Daily Activity
short forms. Scores, saves responses locally in the browser, and displays discharge-planning and
therapy-consult interpretation bands alongside each raw score.

- App file: `ampac_6clicks.html`
- Entry point / redirect: `index.html`
- Storage key: `ampac6clicks_calc_v5` (browser `localStorage`, this device/browser only — nothing is sent to a server)

## What it does

1. **Mode picker** — switch between the two short forms. Responses for both forms are kept
   independently, so you can fill in one, switch to the other, and come back without losing data.
2. **6-item scoring** — each short form has 6 items, each scored on a 4-point scale (1 = total
   assistance/dependent, 4 = independent). The app sums the 6 item scores into a raw score from
   6 to 24 and updates live as you answer.
3. **Interpretation panel (A/B)** — two side-by-side panels translate the raw score into commonly
   referenced clinical bands (see below). Bands update live, including a "partial" note when fewer
   than 6 items have been answered.
4. **Local persistence** — responses are saved to `localStorage` under the key
   `ampac6clicks_calc_v5` automatically as you interact, and explicitly via the **Save** button.
   Use **Reset this form** to clear the active short form, or **Reset both forms** to clear
   everything.

## Short forms and items

### Basic Mobility

| # | Item |
|---|------|
| 1 | Turning over in bed |
| 2 | Moving from lying to sitting on the edge of the bed |
| 3 | Moving from sitting to standing |
| 4 | Transferring between bed and chair (or wheelchair) |
| 5 | Walking in the room |
| 6 | Walking 50 feet with two turns |

### Daily Activity

| # | Item |
|---|------|
| 1 | Eating a meal |
| 2 | Grooming (e.g., washing face and hands, brushing teeth) |
| 3 | Bathing self (bathing/showering, excluding transfers) |
| 4 | Dressing upper body |
| 5 | Dressing lower body |
| 6 | Putting on and taking off shoes and socks |

## Response scale

| Score | Label | Anchor |
|---|---|---|
| 4 | Independent | No help needed from another person |
| 3 | A little help | Supervision, setup, or verbal cueing |
| 2 | A lot of help | Moderate physical assistance required |
| 1 | Dependent | Total assistance required, or activity not attempted |

Raw score range per short form: **6–24** (sum of the 6 item scores).

## Score interpretation

These bands reflect commonly cited clinical cutoffs for the AM-PAC "6-Clicks" raw score (see
References). They are decision-support only — always weigh them against the full clinical
picture, not as a standalone diagnostic threshold.

### Panel A — Discharge destination

| Raw score | Interpretation |
|---|---|
| 18–24 | Score pattern consistent with discharge to **home** |
| ≤17 (6–17) | Score pattern consistent with discharge to a **facility** (SNF/IRF) |

### Panel B — Therapy consult

| Raw score | Interpretation |
|---|---|
| 22–24 | Therapy consult **may not be needed** |
| 6–17 | Score **triggers a PT/OT consult** |

> Note: raw scores of 18–21 fall outside the explicit "may not be needed" / "triggers consult"
> bands above and are left to clinician judgment; the app flags this range explicitly.

## References

1. Haley SM, Coster WJ, Andres PL, Ludlow LH, Ni P, Bond TL, et al. Activity outcome measurement
   for postacute care. Med Care. 2004;42(1 Suppl):I49–I61.
2. Jette DU, Stilphen M, Ranganathan VK, Passek S, Frost FS, Jette AM. Validity of the AM-PAC
   "6-Clicks" inpatient daily activity and basic mobility short forms. Phys Ther. 2014;94(3):379–391.
3. Jette DU, Stilphen M, Ranganathan VK, Passek SD, Frost FS, Jette AM. AM-PAC "6-Clicks"
   functional assessment scores predict acute care hospital discharge destination. Phys Ther.
   2014;94(9):1252–1261.
4. Jette DU, Stilphen M, Ranganathan VK, Passek SD, Frost FS, Jette AM. Interrater reliability of
   AM-PAC "6-Clicks" basic mobility and daily activity short forms. Phys Ther. 2015;95(5):758–766.
5. Menendez ME, et al. Does "6-Clicks" day 1 postoperative mobility score predict discharge
   disposition after total hip and knee arthroplasties? J Arthroplasty. 2016;31(9):1916–1920.
6. Warren M, Knecht J, et al. Association of AM-PAC "6-Clicks" basic mobility and daily activity
   scores with discharge destination. Phys Ther. 2021;101(4):pzab043.

*Author/citation details above were compiled from publicly indexed bibliographic records; verify
against PubMed/the publisher before citing in a manuscript or clinical policy document.*

## Disclaimer

This tool reproduces publicly described AM-PAC "6-Clicks" scoring logic for convenience. It is not
a substitute for clinical judgment, a licensed clinician's assessment, or an institution's
discharge-planning policy, and it has not been independently validated against the original
instrument. AM-PAC is a registered trademark of Trustees of Boston University; this project is an
independent, unofficial implementation and is not endorsed by or affiliated with Boston University
or CRE Care, LLC. See `LICENSE` for full terms.
