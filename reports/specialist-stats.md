# Stage 1 – Statistics specialist (pre-odds baseline)

Season 2026-27, league tables "updated to matches played on 5 December 2026" (fetched 2026-12-05 ~21:50 UTC). No odds were looked at; no odds are claimed. Kick-offs are 2026-12-06 UTC as given in the request.

Sources (one per league table, all facts G/GA/P below come from these):
- Bundesliga: https://en.wikipedia.org/wiki/2026–27_Bundesliga
- Serie A: https://en.wikipedia.org/wiki/2026–27_Serie_A
- Premier League: https://en.wikipedia.org/wiki/2026–27_Premier_League
- LaLiga: https://en.wikipedia.org/wiki/2026–27_La_Liga

## Method (inference, not fact)
- Per-team attack/defence = (goals + 8 × league-average) / (games + 8), relative to league average (shrinks 11-15 game samples toward baseline).
- Expected goals: league avg goals per team-game × attack × opponent defence; home factor ×1.10, away ÷1.10 (assumed, not fitted). Independent Poisson, scores 0-9.
- No home/away splits, lineups, injuries, rest days, referee or weather were obtainable (see Agent). ESPN pages/API returned 403/Access Denied and were not bypassed. Verified record (hit 74.1% vs forecast 64.9%) hints at under-confidence in favourites; used only as a note, not applied numerically.
- Model numbers are pure season-rate outputs and are probably too extreme for lopsided matches (Elo-type priors/market would pull toward the middle); treat tails with caution.

## 1. VfB Stuttgart vs SV Elversberg (Elversberg home, 2026-12-06 16:30Z)
- Facts: Stuttgart 11th, P11 4W2D5L GF17 GA17 14 pts; Elversberg 15th, P11 4W1D6L GF17 GA24 13 pts (Bundesliga source).
- Model: xG Elversberg 1.68 – Stuttgart 1.70. Home 38.1% / Draw 22.7% / Away 39.2%; Over 2.5 65.6%; BTTS 66.5%; Over 1.5 85.1%.
- Inference: near coin-flip with both defences leaky (Elversberg 2.18 GA/g). Totals/BTTS lean over/yes is the better statistical angle than a 1X2 side.
- Uncertainty: no team news; small sample; promoted-side home form unknown.

## 2. Borussia Dortmund vs Schalke 04 (Schalke home, 2026-12-06 14:30Z)
- Facts: Dortmund 4th, P11 7W3D1L GF18 GA9 24 pts; Schalke 16th, P11 1W4D6L GF6 GA19 7 pts (Bundesliga source).
- Model: xG Schalke 0.80 – Dortmund 1.52. Home 19.5% / Draw 25.9% / Away 54.6%; Over 2.5 40.9% (Under 59.1%); BTTS 42.9%.
- Inference: Dortmund the clear side; Schalke scored only 6 in 11 so Dortmund win/DNB or under 2.5 are supported; Dortmund -1 handicap would depend on price.
- Uncertainty: derby (Revierderby) variance, no lineups/injuries, Dortmund have a game fewer than most.

## 3. Parma vs AC Milan (Milan home, 2026-12-06 19:45Z)
- Facts: Milan 4th, P13 9W3D1L GF29 GA14 30 pts; Parma 19th, P13 2W2D9L GF10 GA25 8 pts (Serie A source).
- Model: xG Milan 2.50 – Parma 0.79. Home 74.7% / Draw 15.6% / Away 9.7%; Over 2.5 63.7%; BTTS 50.0%.
- Inference: strongest statistical favourite of the card; high p for Milan win but a short price is likely (value unknown until odds stage). Milan -1 and over 1.5 are the alternates.
- Uncertainty: no lineup/injury data; model likely overstates xG 2.50.

## 4. Udinese vs Juventus (Juventus home, 2026-12-06 17:00Z)
- Facts: Juventus 8th, P13 6W3D4L GF19 GA15 21 pts; Udinese 17th, P13 2W3D8L GF14 GA26 9 pts (Serie A source).
- Model: xG Juventus 1.94 – Udinese 0.96. Home 60.3% / Draw 21.6% / Away 18.1%; Over 2.5 55.5%; BTTS 53.0%.
- Inference: Juventus favoured, but their own goal rate (1.46/g) is modest; win or DNB is supported more than a big handicap.
- Uncertainty: no team news; Juventus' mid-table record (4 losses) shows variance.

## 5. Arsenal vs Tottenham Hotspur (Tottenham home, 2026-12-06 16:30Z)
- Facts: Arsenal 1st, P13 9W3D1L GF20 GA10 30 pts; Tottenham 10th, P13 5W4D4L GF15 GA12 19 pts (Premier League source).
- Model: xG Tottenham 0.99 – Arsenal 1.07. Home 32.8% / Draw 30.3% / Away 36.9%; Over 2.5 33.9% (Under 66.1%); BTTS 41.2%.
- Inference: both teams low-scoring and defensively sound; Under 2.5 is the clearest statistical lean; 1X2 is tight, Arsenal slight edge, draw high (~30%). North London derby dampens/raises variance.
- Uncertainty: no lineup/injury news; model gives Arsenal only a small edge despite 11-pt table gap because of the ×1.10 home factor and shrinkage.

## 6. Real Madrid vs Athletic Club (Athletic home, 2026-12-06 15:15Z)
- Facts: Real Madrid 2nd, P15 12W0D3L GF38 GA13 36 pts; Athletic Bilbao 10th, P13 5W4D4L GF19 GA15 19 pts (LaLiga source). Athletic have played fewer games (13).
- Model: xG Athletic 1.18 – Real Madrid 1.70. Home 26.5% / Draw 23.9% / Away 49.6%; Over 2.5 54.9%; BTTS 56.6%.
- Inference: Madrid favoured but San Mamés is a tough away venue; Madrid win or DNB supported, draw-no-bet likely better than outright. Both-teams-score near 57%.
- Uncertainty: no lineups, rotation or fatigue info; Madrid's 0 draws shows high variance; calibration note suggests favourites slightly under-rated.

## Summary table (model only, no odds)
| # | Match | Home | Draw | Away | O2.5 | BTTS |
|---|---|---|---|---|---|---|
| 1 | Stuttgart at Elversberg | 38.1% | 22.7% | 39.2% | 65.6% | 66.5% |
| 2 | Dortmund at Schalke | 19.5% | 25.9% | 54.6% | 40.9% | 42.9% |
| 3 | Parma at Milan | 74.7% | 15.6% | 9.7% | 63.7% | 50.0% |
| 4 | Udinese at Juventus | 60.3% | 21.6% | 18.1% | 55.5% | 53.0% |
| 5 | Arsenal at Tottenham | 32.8% | 30.3% | 36.9% | 33.9% | 41.2% |
| 6 | Real Madrid at Athletic | 26.5% | 23.9% | 49.6% | 54.9% | 56.6% |

Unanswered for later stages: current prices (none observed), lineups/injuries, weather, referees, home/away splits.

## Agent
- Role: statistics specialist, Stage 1 of 3 (pre-odds baseline). Only this agent ran; no other agents' activity is claimed.
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5).
- Gaps: ESPN (event pages, standings API) returned 403 and was not bypassed; no fixture-week team news, home/away splits, xG data, rest days, referee or weather; the only data are Wikipedia league tables as of 2026-12-05. Probabilities are model outputs from small samples, not verified forecasts.
