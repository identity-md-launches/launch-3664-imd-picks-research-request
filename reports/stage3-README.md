# Stage 3 – final intelligence review (README)

Question: for six football matches on 2026-12-06 (UTC), give one primary forecast and one alternative per match, and a BET / NO BET verdict.

Deliverables (uploaded separately, not committed): `artifacts/report.md` (French) and `artifacts/report.json` (English, schema imd-picks.report/5).

Inputs: `reports/specialist-stats.md` (Stage 1 Poisson baseline) and `reports/specialist-markets.md` (Stage 2 prices). The ESPN core odds feed was re-read at 2026-12-05T21:56:20Z. All DraftKings prices and the bet365 1X2 prices matched Stage 2. The bet365 double-chance and goal-line prices were not re-read.

Method (inference): each probability is 60% the same-book margin-free price and 40% the Stage 1 model, with an interval of ±0.06 (±0.07 for handicaps). Primaries are ranked by the interval's lower bound. A BET needs a positive EV at that lower bound.

Result: NO BET on all six matches. The forecasts are kept.

Limits: lineups were not yet published. Injuries were not checked (ESPN pages returned 403 and were not bypassed). BTTS, team totals and scorer markets were excluded. Bookmaker rules pages were not read. The prices come from US-facing books and may not be available in the customer's region.
