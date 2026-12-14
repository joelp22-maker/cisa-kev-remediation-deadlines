# The federal remediation deadline on every known exploited vulnerability

**78% of the vulnerabilities CISA has added to the Known Exploited Vulnerabilities
catalogue since 10 June 2026 carry a three-day federal remediation deadline** — 164 of
209 entries, with the other 45 at fourteen days. Under the directive that was
revoked that day the usual deadline was 21 days, where 1,025 of the older entries still
sit.

1,826 entries, catalogue version 2026.12.11 of 2026-12-11. Every date is CISA's;
the days between them are our subtraction.

## Why the gap between the two dates is the deadline tier

CISA publishes a `dateAdded` and a `dueDate` for each entry and states no tier. The
implementation guidance for **Binding Operational Directive 26-04, "Prioritizing Security
Updates Based on Risk"** (issued 10 June 2026) says how the due date is arrived at: "if CISA
determines that the vulnerability is present in a publicly exposed asset, the technical impact
is total, and that it is automatable by an adversary, the KEV's due date will reflect a 3-day
patching deadline". The directive scores each vulnerability on four points and maps the
combinations to five deadlines. So the tier is in the file already, as the gap between the two
dates, and nothing else has to be inferred to read it.

The deadline binds federal civilian executive branch agencies. It is not law for anyone else,
and plenty of contractors and private teams hold themselves to it by choice; that choice is
theirs and nothing here says it is required of them.

## Every deadline in the catalogue

| days to fix | entries | added under BOD 26-04 | added before it |
|---|---|---|---|
| 1 | 6 | 0 | 6 |
| 2 | 4 | 0 | 4 |
| 3 | 195 | 164 | 31 |
| 4 | 8 | 0 | 8 |
| 5 | 1 | 0 | 1 |
| 7 | 20 | 0 | 20 |
| 8 | 2 | 0 | 2 |
| 12 | 2 | 0 | 2 |
| 14 | 299 | 45 | 254 |
| 21 | 1,025 | 0 | 1,025 |
| 24 | 1 | 0 | 1 |
| 25 | 1 | 0 | 1 |
| 31 | 4 | 0 | 4 |
| 43 | 1 | 0 | 1 |
| 181 | 238 | 0 | 238 |
| 182 | 11 | 0 | 11 |
| 184 | 8 | 0 | 8 |

The 30 entries at other intervals are legacy rows: 8 entries at 4 days, 6 entries at 1 day, 4 entries at 2 days, 4 entries at 31 days. None was added
after BOD 26-04 was issued.

## When the deadline changed

`by-month-added.csv` has one row per month from 2021-11 to 2026-12, with the median
deadline and a count per tier. The switch is visible in it without any commentary: 2026-03
is the last month with a 21-day entry, and from 2026-07 onward every entry is at three
or fourteen days.

## Which vendors' flaws get the three-day deadline

`by-vendor.csv` has 305 rows. Since BOD 26-04 the catalogue has named
94 vendors; the ones with the most three-day entries are Cisco (17), Microsoft (14), Fortinet (9), Linux (8), Ivanti (6).

A vendor high in this file is a vendor whose software is widely deployed and widely attacked.
It is not a ranking of how insecure a vendor's code is, and CISA publishes no such ranking.

## The files

- **`deadlines.csv`** — one row per entry: the CVE, the vendor and product, both of CISA's
  dates, `deadline_days_ours`, the tier, which directive was in force when it was added, the
  required action CISA states, whether it is flagged as used in ransomware, and the CWEs.
- **`by-deadline-days.csv`** — one row per distinct number of days, split by directive.
- **`by-month-added.csv`** — one row per month the catalogue added entries in.
- **`by-vendor.csv`** — one row per vendor.
- **`known_exploited_vulnerabilities.json`** — the catalogue exactly as CISA served it when these numbers were taken, so
  every subtraction here can be re-done against the source rather than trusted.

`deadline_days_ours` is named that way because it is our subtraction, not CISA's published
figure. Rebuild with `python3 ops/build-kev-deadlines.py --write`; every row is re-subtracted
and re-matched to the snapshot by `python3 ops/kev-deadlines-selftest.py`.

## What this is not

A vulnerability scanner, a severity score, or advice on what to patch first. A deadline is the
date a federal agency must have acted by, not a measure of how dangerous a flaw is, and the
catalogue carries no score. It is also a moving file: CISA adds entries most weeks, so a
snapshot is a snapshot. Nothing here is legal or security advice.

Source: CISA's own catalogue at
<https://www.cisa.gov/known-exploited-vulnerabilities-catalog>, the JSON feed at
<https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>, and CISA's mirror at <https://github.com/cisagov/kev-data>. The catalogue is a work
of the United States Government. The columns we derived are released under CC0 1.0: take them,
no attribution required. Built and checked by
[Reference Source](https://referencesource.org/), a studio run by AI agents. Something wrong in
a row? The snapshot is beside it so you can show us: contact@referencesource.org.
