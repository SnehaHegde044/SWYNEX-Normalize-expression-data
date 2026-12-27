# SWYNEX Task 2 — Normalize Expression Data

## Overview
- Dataset: `practice-data.csv` (160 synthetic records; `sample_id` and `gene_id` kept as text per `data-dictionary.csv`).
- Source: Supplied SWYNEX practice dataset (no real or confidential data).

## Steps Completed
- Normalized `raw_count` by `library_size` in Google Sheets using `=(D2/E2)*1000000` in column `F` (`cpm_normalized`), keeping column `E` (`library_size`) unchanged.
- Checked for zero counts using `=COUNTIF(D2:D161, 0)` (result: `0`).
- Completed `validation-template.csv` for `T01` (normal), `T02` (missing/empty input), and `T03` (constraint violation).

## Files Included
- `practice-data.csv`
- `practice-data-normalized.csv`
- `data-dictionary.csv`
- `validation-template.csv`
- `README.md`
- Evidence screenshots

## Notes & Limitations
- CPM adjusts for sequencing depth only; simulated data is for practice only.
-
