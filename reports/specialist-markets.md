# Stage 2 – Markets specialist (prices and market availability)

Question: for each of the 6 events (all kick off 2026-12-06 UTC), which widely available markets are open, at what price, with what settlement rules, and how have prices moved? This stage observes prices only. It gives no probabilities, picks, EV or verdicts; those belong to stage 3. Stage 1 was not used (own seat).

Snapshot: all prices were read 2026-12-05 between 21:52:50Z and 21:53:26Z UTC. Every price below is a fact about that feed at that time and nothing more. Prices move. A later stage must re-check each price before using it.

## Sources and method
- Source: ESPN's public odds feed (`sports.core.api.espn.com/v2/sports/soccer/leagues/{league}/events/{id}/competitions/{id}/odds`). For each match it carries one record from DraftKings (provider 100) and one from bet365, and a DraftKings prop list at `…/odds/100/propBets`. The feed URL is listed for each event. The quote URLs are the book deep links taken from that feed, copied exactly. The bet365 links are affiliate redirects published by ESPN; the book's own site was not checked.
- Pages not reached (403 / Access Denied), and no attempt was made to get around them: ESPN `site.api` summary, oddschecker.com, sportsbook.draftkings.com, bet365.com, the Pinnacle guest API. DraftKings and bet365 also restrict access by region and need a login, so a price in a table may not be available to the customer.
- How the numbers were converted (method, not observed fact): DraftKings American odds were turned into decimal (+X → 1+X/100; −X → 1+100/X). bet365 fractional odds were turned into decimal (a/b → 1+a/b). Implied = 1/decimal, with the bookmaker margin left in. "Open → current" is the feed's own `open` and `current` fields. The bet365 records have no `open` field, so their movement is "not observed". The feed gives no time for when a price opened.
- Settlement (from standard market definitions; the book rules pages could not be opened, so treat this as an inference until checked): 1X2, double chance, handicap and totals settle on 90 minutes plus stoppage time. Extra time does not apply in league matches. On a half-goal line (x.5) no push is possible. On a bet365 whole Asian goal line (3.0) the stake is returned if exactly 3 goals are scored. No quarter lines (x.25/x.75) were seen. DraftKings' ±0.5 "spread" settles the same way as a win, or as the double chance for the side getting +0.5.
- Cross-book prices: DraftKings (US) and bet365 are separate books. The tables do not show a combined price anyone can bet. Taking the best price from each book is a comparison only.

## Market availability (applies to all 6 events unless noted)
| Market | Status | Why |
|---|---|---|
| 1X2 / moneyline | available (DK + bet365) | in feed |
| Double chance | available (bet365) | in feed |
| Handicap / spread (±0.5 or ±1.5) | available (DK) | in feed. The line moved on event 6 |
| Draw no bet | unavailable / not observed | not in feed. Book pages blocked |
| Asian handicap (0, ±0.25, −1, etc.) | not observed | not in feed |
| Total goals (main line) | available (DK; bet365 Asian goal line) | in feed. bet365 has no line for event 6 |
| Alternative totals (other lines) | not observed | DK feed carries one main line only |
| BTTS | excluded | DK prop feed has two BTTS prices per match but does not say which is Yes and which is No. Assigning them would be a guess |
| Team totals | excluded | DK feed has Team Total Goals at 0.5/1.5/2.5/3.5 but does not label Over or Under, and the `open` line differs from the `current` line in the same record |
| Team clean sheet, odd/even, 1st-half 1X2/total | excluded | same labelling problem, or (1st half) a period outside the requested main markets |
| Anytime goalscorer | available (DK prop feed), stale | prices last updated 2026-11-30 to 2026-12-03 per feed. The 3 shortest-priced players are listed per event. Squad and lineup status not checked. Only page 1 of 2 of the prop feed was read |
| Player shots/assists/cards milestones | excluded | low priority for this brief, labelling unclear |
| Corners | excluded | not in the requested list |

## 1. VfB Stuttgart at SV Elversberg

- Fact: DK has Stuttgart 1.833 (1.800 at open), and bet365 has Stuttgart 1.833 too. DK main total is 3.5. bet365 goal line is also 3.5 at 1.925 / 1.925.
- Movement: Stuttgart shortened slightly at DK and DK Over 3.5 drifted (1.833 → 1.909). These are small moves.
- Oddity (fact): DK Stuttgart −0.5 spread is 1.800, below its own moneyline of 1.833, although the two bets settle the same way. Use the moneyline.
- Inference: both books put Stuttgart at about 50–52% after removing the margin. A 3.5 main total means the market expects many goals.
- Anytime goalscorer (Ermedin Demirovic 2.20 (open 2.20, feed lastUpdated 2026-12-01T22:44Z); Deniz Undav 2.40 (open 2.40, feed lastUpdated 2026-12-01T22:44Z); Dzenan Pejcinovic 2.55 (open 2.55, feed lastUpdated 2026-12-01T22:44Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/ger.1/events/401884710/competitions/401884710/odds (fetched 2026-12-05T21:52:50Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | SV Elversberg | — | DraftKings | 3.400 (+240) | 3.400 → 3.400 | 0.294 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0ML87390379_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 4.100 (+310) | 4.000 → 4.100 | 0.244 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0ML87390379_2 |
| 1X2 (moneyline) | VfB Stuttgart | — | DraftKings | 1.833 (-120) | 1.800 → 1.833 | 0.545 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0ML87390379_3 |
| Spread / handicap | SV Elversberg | +0.5 | DraftKings | 1.909 (-110) | 1.909 → 1.909 | 0.524 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0HC87390503P50_1 |
| Spread / handicap | VfB Stuttgart | -0.5 | DraftKings | 1.800 (-125) | 1.741 → 1.800 | 0.556 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0HC87390503N50_3 |
| Total goals | Over | 3.5 | DraftKings | 1.909 (-110) | 1.833 → 1.909 | 0.524 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0OU87390498O350_1 |
| Total goals | Under | 3.5 | DraftKings | 1.870 (-115) | 1.870 → 1.870 | 0.535 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077259?outcomes=0OU87390498U350_3 |
| 1X2 | SV Elversberg | — | bet365 | 3.600 (13/5) | not observed (no open in feed) | 0.278 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-420829394~13/5&bet=1 |
| 1X2 | Draw | — | bet365 | 4.333 (10/3) | not observed (no open in feed) | 0.231 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-420829397~10/3&bet=1 |
| 1X2 | VfB Stuttgart | — | bet365 | 1.833 (5/6) | not observed (no open in feed) | 0.545 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-420829398~5/6&bet=1 |
| Double chance | SV Elversberg or Draw | — | bet365 | 1.909 (10/11) | not observed (no open in feed) | 0.524 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-425326662~10/11&bet=1 |
| Double chance | Draw or VfB Stuttgart | — | bet365 | 1.286 (2/7) | not observed (no open in feed) | 0.778 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-425326654~2/7&bet=1 |
| Double chance | SV Elversberg or VfB Stuttgart | — | bet365 | 1.200 (1/5) | not observed (no open in feed) | 0.833 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331305-425326659~1/5&bet=1 |
| Goal line (Asian total) | Over | 3.5 | bet365 | 1.925 (37/40) | not observed (no open in feed) | 0.519 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331306-420829407~37/40&bet=1 |
| Goal line (Asian total) | Under | 3.5 | bet365 | 1.925 (37/40) | not observed (no open in feed) | 0.519 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331306-420829409~37/40&bet=1 |

- DraftKings 1X2 overround 1.083; de-vigged (proportional) H/D/A = 0.271 / 0.225 / 0.503

- Bet 365 1X2 overround 1.054; de-vigged (proportional) H/D/A = 0.264 / 0.219 / 0.518

## 2. Borussia Dortmund at Schalke 04

- Fact: Dortmund shortened at DK. Moneyline went −145 → −165 (1.690 → 1.606) and Dortmund −0.5 went 1.645 → 1.571. Draw 3.75 → 4.10. Schalke 4.10 → 4.70. bet365 has Dortmund 1.615.
- Fact: the bet365 goal line is a whole 3.0 (Over 1.975 / Under 1.875). Exactly 3 goals returns the stake, so that market needs a win/push/loss split. DK Over 2.5 is 1.588.
- Inference: money has moved toward Dortmund since the open (Schalke and the draw both drifted). De-vigged, Dortmund is about 58–59%.
- Anytime goalscorer (Serhou Guirassy 1.95 (open 1.95, feed lastUpdated 2026-12-01T22:38Z); Maximilian Beier 2.80 (open 2.75, feed lastUpdated 2026-12-01T22:38Z); Felix Nmecha 3.70 (open 3.70, feed lastUpdated 2026-12-01T22:38Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/ger.1/events/401884711/competitions/401884711/odds (fetched 2026-12-05T21:52:51Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | Schalke 04 | — | DraftKings | 4.700 (+370) | 4.100 → 4.700 | 0.213 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0ML87390376_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 4.100 (+310) | 3.750 → 4.100 | 0.244 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0ML87390376_2 |
| 1X2 (moneyline) | Borussia Dortmund | — | DraftKings | 1.606 (-165) | 1.690 → 1.606 | 0.623 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0ML87390376_3 |
| Spread / handicap | Schalke 04 | +0.5 | DraftKings | 2.250 (+125) | 2.000 → 2.250 | 0.444 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0HC87390469P50_1 |
| Spread / handicap | Borussia Dortmund | -0.5 | DraftKings | 1.571 (-175) | 1.645 → 1.571 | 0.636 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0HC87390469N50_3 |
| Total goals | Over | 2.5 | DraftKings | 1.588 (-170) | 1.571 → 1.588 | 0.630 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0OU87390464O250_1 |
| Total goals | Under | 2.5 | DraftKings | 2.350 (+135) | 2.250 → 2.350 | 0.426 | half-goal line, no push | https://sportsbook.draftkings.com/event/35077258?outcomes=0OU87390464U250_3 |
| 1X2 | Schalke 04 | — | bet365 | 5.000 (4/1) | not observed (no open in feed) | 0.200 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-420829212~4/1&bet=1 |
| 1X2 | Draw | — | bet365 | 4.333 (10/3) | not observed (no open in feed) | 0.231 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-420829214~10/3&bet=1 |
| 1X2 | Borussia Dortmund | — | bet365 | 1.615 (8/13) | not observed (no open in feed) | 0.619 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-420829215~8/13&bet=1 |
| Double chance | Schalke 04 or Draw | — | bet365 | 2.250 (5/4) | not observed (no open in feed) | 0.444 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-424685485~5/4&bet=1 |
| Double chance | Draw or Borussia Dortmund | — | bet365 | 1.167 (1/6) | not observed (no open in feed) | 0.857 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-424685477~1/6&bet=1 |
| Double chance | Schalke 04 or Borussia Dortmund | — | bet365 | 1.200 (1/5) | not observed (no open in feed) | 0.833 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331303-424685482~1/5&bet=1 |
| Goal line (Asian total) | Over | 3 | bet365 | 1.975 (39/40) | not observed (no open in feed) | 0.506 | whole line: exact total = push (stake back) | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331304-420829229~39/40&bet=1 |
| Goal line (Asian total) | Under | 3 | bet365 | 1.875 (7/8) | not observed (no open in feed) | 0.533 | whole line: exact total = push (stake back) | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331304-420829230~7/8&bet=1 |

- DraftKings 1X2 overround 1.079; de-vigged (proportional) H/D/A = 0.197 / 0.226 / 0.577

- Bet 365 1X2 overround 1.050; de-vigged (proportional) H/D/A = 0.191 / 0.220 / 0.590

## 3. Parma at AC Milan

- Fact: the DK total line moved from 2.5 to 3.5. The open price (Over 2.5 1.606) is for a different line than the current one (Over 3.5 2.350 / Under 3.5 1.571), so it is not a price move on the same line. The bet365 goal line is a whole 3.0 (Over 1.900 / Under 1.950; push at exactly 3).
- Fact: Milan is 1.211 at DK (−475; −500 at open) and 1.222 at bet365. Milan −1.5 is 1.625 at DK.
- Inference: Milan is the shortest favourite on the card (about 76–77% de-vigged). The moneyline gives little return. Handicap and totals are the markets where the price is meaningful.
- Anytime goalscorer (Christian Pulisic 2.05 (open 2.05, feed lastUpdated 2026-12-01T14:45Z); Francesco Camarda 2.35 (open 2.35, feed lastUpdated 2026-12-01T14:45Z); Omari Hutchinson 2.90 (open 2.95, feed lastUpdated 2026-12-01T14:45Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/ita.1/events/401874995/competitions/401874995/odds (fetched 2026-12-05T21:52:52Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | AC Milan | — | DraftKings | 1.211 (-475) | 1.200 → 1.211 | 0.826 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0ML87412516_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 6.000 (+500) | 5.750 → 6.000 | 0.167 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0ML87412516_2 |
| 1X2 (moneyline) | Parma | — | DraftKings | 11.000 (+1000) | 10.500 → 11.000 | 0.091 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0ML87412516_3 |
| Spread / handicap | AC Milan | -1.5 | DraftKings | 1.625 (-160) | 1.667 → 1.625 | 0.615 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0HC87412641N150_1 |
| Spread / handicap | Parma | +1.5 | DraftKings | 2.150 (+115) | 2.000 → 2.150 | 0.465 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0HC87412641P150_3 |
| Total goals | Over | 2.5 → 3.5 (line moved; open price was for 2.5) | DraftKings | 2.350 (+135) | 1.606 → 2.350 | 0.426 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0OU87412636O350_1 |
| Total goals | Under | 2.5 → 3.5 (line moved; open price was for 2.5) | DraftKings | 1.571 (-175) | 2.150 → 1.571 | 0.636 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085947?outcomes=0OU87412636U350_3 |
| 1X2 | AC Milan | — | bet365 | 1.222 (2/9) | not observed (no open in feed) | 0.818 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-420836664~2/9&bet=1 |
| 1X2 | Draw | — | bet365 | 6.500 (11/2) | not observed (no open in feed) | 0.154 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-420836674~11/2&bet=1 |
| 1X2 | Parma | — | bet365 | 11.000 (10/1) | not observed (no open in feed) | 0.091 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-420836675~10/1&bet=1 |
| Double chance | AC Milan or Draw | — | bet365 | 1.050 (1/20) | not observed (no open in feed) | 0.952 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-425464531~1/20&bet=1 |
| Double chance | Draw or Parma | — | bet365 | 4.000 (3/1) | not observed (no open in feed) | 0.250 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-425464525~3/1&bet=1 |
| Double chance | AC Milan or Parma | — | bet365 | 1.111 (1/9) | not observed (no open in feed) | 0.900 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331374-425464529~1/9&bet=1 |
| Goal line (Asian total) | Over | 3 | bet365 | 1.900 (9/10) | not observed (no open in feed) | 0.526 | whole line: exact total = push (stake back) | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331375-420836708~9/10&bet=1 |
| Goal line (Asian total) | Under | 3 | bet365 | 1.950 (19/20) | not observed (no open in feed) | 0.513 | whole line: exact total = push (stake back) | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331375-420836709~19/20&bet=1 |

- DraftKings 1X2 overround 1.084; de-vigged (proportional) H/D/A = 0.762 / 0.154 / 0.084

- Bet 365 1X2 overround 1.063; de-vigged (proportional) H/D/A = 0.770 / 0.145 / 0.086

## 4. Udinese at Juventus

- Fact: Juventus drifted at DK from −300 to −240 (1.333 → 1.417) and Juventus −1.5 from 1.952 to 2.200. bet365 has Juventus 1.420. Over 2.5 drifted at DK (1.714 → 1.800) and is 1.825 at bet365.
- Inference: money has moved against Juventus since the open. The feed gives no reason (team news not checked here). De-vigged, Juventus is about 66%.
- Anytime goalscorer (Nick Woltemade 2.55 (open 2.55, feed lastUpdated 2026-11-30T20:06Z); Edon Zhegrova 2.70 (open 2.70, feed lastUpdated 2026-11-30T20:06Z); Jeff Ekhator 2.70 (open 2.95, feed lastUpdated 2026-11-30T20:06Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/ita.1/events/401875006/competitions/401875006/odds (fetched 2026-12-05T21:52:53Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | Juventus | — | DraftKings | 1.417 (-240) | 1.333 → 1.417 | 0.706 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0ML87412524_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 4.400 (+340) | 4.600 → 4.400 | 0.227 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0ML87412524_2 |
| 1X2 (moneyline) | Udinese | — | DraftKings | 7.000 (+600) | 7.500 → 7.000 | 0.143 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0ML87412524_3 |
| Spread / handicap | Juventus | -1.5 | DraftKings | 2.200 (+120) | 1.952 → 2.200 | 0.455 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0HC87412886N150_1 |
| Spread / handicap | Udinese | +1.5 | DraftKings | 1.606 (-165) | 1.690 → 1.606 | 0.623 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0HC87412886P150_3 |
| Total goals | Over | 2.5 | DraftKings | 1.800 (-125) | 1.714 → 1.800 | 0.556 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0OU87412881O250_1 |
| Total goals | Under | 2.5 | DraftKings | 2.000 (+100) | 2.000 → 2.000 | 0.500 | half-goal line, no push | https://sportsbook.draftkings.com/event/35085954?outcomes=0OU87412881U250_3 |
| 1X2 | Juventus | — | bet365 | 1.420 (21/50) | not observed (no open in feed) | 0.704 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-420836463~21/50&bet=1 |
| 1X2 | Draw | — | bet365 | 4.500 (7/2) | not observed (no open in feed) | 0.222 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-420836466~7/2&bet=1 |
| 1X2 | Udinese | — | bet365 | 7.500 (13/2) | not observed (no open in feed) | 0.133 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-420836467~13/2&bet=1 |
| Double chance | Juventus or Draw | — | bet365 | 1.100 (1/10) | not observed (no open in feed) | 0.909 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-425351541~1/10&bet=1 |
| Double chance | Draw or Udinese | — | bet365 | 2.750 (7/4) | not observed (no open in feed) | 0.364 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-425351536~7/4&bet=1 |
| Double chance | Juventus or Udinese | — | bet365 | 1.182 (2/11) | not observed (no open in feed) | 0.846 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331371-425351539~2/11&bet=1 |
| Goal line (Asian total) | Over | 2.5 | bet365 | 1.825 (33/40) | not observed (no open in feed) | 0.548 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331372-420836476~33/40&bet=1 |
| Goal line (Asian total) | Under | 2.5 | bet365 | 2.025 (41/40) | not observed (no open in feed) | 0.494 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331372-420836477~41/40&bet=1 |

- DraftKings 1X2 overround 1.076; de-vigged (proportional) H/D/A = 0.656 / 0.211 / 0.133

- Bet 365 1X2 overround 1.060; de-vigged (proportional) H/D/A = 0.665 / 0.210 / 0.126

## 5. Arsenal at Tottenham Hotspur

- Fact: Arsenal shortened from +105 to −105 (2.050 → 1.952) at DK and is 1.950 at bet365. Tottenham drifted 3.45 → 3.95. Total 2.5 is about even money at both books (DK 1.909 / 1.909, bet365 1.900 / 1.950).
- Fact: DK's 1X2 margin is the lowest on the card (1.047).
- Inference: about 49% Arsenal and 27–28% draw. The market has the draw high, which is consistent with the derby.
- Anytime goalscorer (Kai Havertz 3.35 (open 3.45, feed lastUpdated 2026-12-02T16:20Z); James Maddison 3.75 (open 3.60, feed lastUpdated 2026-12-02T16:20Z); Noni Madueke 3.85 (open 4.00, feed lastUpdated 2026-12-02T16:20Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/eng.1/events/401879209/competitions/401879209/odds (fetched 2026-12-05T21:52:54Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | Tottenham Hotspur | — | DraftKings | 3.950 (+295) | 3.450 → 3.950 | 0.253 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0ML87484092_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 3.550 (+255) | 3.600 → 3.550 | 0.282 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0ML87484092_2 |
| 1X2 (moneyline) | Arsenal | — | DraftKings | 1.952 (-105) | 2.050 → 1.952 | 0.512 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0ML87484092_3 |
| Spread / handicap | Tottenham Hotspur | +0.5 | DraftKings | 1.800 (-125) | 1.741 → 1.800 | 0.556 | half-goal line, no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0HC87484341P50_1 |
| Spread / handicap | Arsenal | -0.5 | DraftKings | 1.870 (-115) | 1.952 → 1.870 | 0.535 | half-goal line, no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0HC87484341N50_3 |
| Total goals | Over | 2.5 | DraftKings | 1.909 (-110) | 1.833 → 1.909 | 0.524 | half-goal line, no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0OU87484336O250_1 |
| Total goals | Under | 2.5 | DraftKings | 1.909 (-110) | 1.909 → 1.909 | 0.524 | half-goal line, no push | https://sportsbook.draftkings.com/event/35114484?outcomes=0OU87484336U250_3 |
| 1X2 | Tottenham Hotspur | — | bet365 | 4.000 (3/1) | not observed (no open in feed) | 0.250 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-420820113~3/1&bet=1 |
| 1X2 | Draw | — | bet365 | 3.400 (12/5) | not observed (no open in feed) | 0.294 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-420820117~12/5&bet=1 |
| 1X2 | Arsenal | — | bet365 | 1.950 (19/20) | not observed (no open in feed) | 0.513 | 90 min; no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-420820118~19/20&bet=1 |
| Double chance | Tottenham Hotspur or Draw | — | bet365 | 1.800 (4/5) | not observed (no open in feed) | 0.556 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-425301047~4/5&bet=1 |
| Double chance | Draw or Arsenal | — | bet365 | 1.222 (2/9) | not observed (no open in feed) | 0.818 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-425301027~2/9&bet=1 |
| Double chance | Tottenham Hotspur or Arsenal | — | bet365 | 1.300 (3/10) | not observed (no open in feed) | 0.769 | no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331231-425301041~3/10&bet=1 |
| Goal line (Asian total) | Over | 2.5 | bet365 | 1.900 (9/10) | not observed (no open in feed) | 0.526 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331232-420820132~9/10&bet=1 |
| Goal line (Asian total) | Under | 2.5 | bet365 | 1.950 (19/20) | not observed (no open in feed) | 0.513 | half-goal line, no push | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331232-420820134~19/20&bet=1 |

- DraftKings 1X2 overround 1.047; de-vigged (proportional) H/D/A = 0.242 / 0.269 / 0.489

- Bet 365 1X2 overround 1.057; de-vigged (proportional) H/D/A = 0.237 / 0.278 / 0.485

## 6. Real Madrid at Athletic Club

- Fact: only DraftKings has a record for this match. The bet365 record is absent, so bet365 is "not observed". The DK spread line moved from −0.5 to −1.5 (Real Madrid −1.5 at 2.300). Real Madrid shortened −160 → −190 (1.625 → 1.526) and Athletic drifted 4.60 → 5.25. Total 3.5: Over 2.150 / Under 1.714 (Under shortened from 1.556 at open).
- Inference: there is one book and no cross-check, so price uncertainty is higher. De-vigged, Real Madrid is about 62%.
- Anytime goalscorer (Jude Bellingham 3.15 (open 3.25, feed lastUpdated 2026-12-03T08:10Z); Yan Diomande 3.55 (open 3.65, feed lastUpdated 2026-12-03T08:10Z); Iñaki Williams 4.20 (open 4.10, feed lastUpdated 2026-12-03T08:10Z)). These are stale and unconfirmed against lineups. Use them only after a price re-check.

Feed: https://sports.core.api.espn.com/v2/sports/soccer/leagues/esp.1/events/401882785/competitions/401882785/odds (fetched 2026-12-05T21:52:55Z)

| Market | Outcome | Line | Book | Decimal (current) | Open → current | Implied 1/odds | Settlement | Quote URL |
|---|---|---|---|---|---|---|---|---|
| 1X2 (moneyline) | Athletic Club | — | DraftKings | 5.250 (+425) | 4.600 → 5.250 | 0.190 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0ML87429151_1 |
| 1X2 (moneyline) | Draw | — | DraftKings | 4.800 (+380) | 4.200 → 4.800 | 0.208 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0ML87429151_2 |
| 1X2 (moneyline) | Real Madrid | — | DraftKings | 1.526 (-190) | 1.625 → 1.526 | 0.655 | 90 min + stoppage; no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0ML87429151_3 |
| Spread / handicap | Athletic Club | +0.5 → +1.5 (line moved) | DraftKings | 1.556 (-180) | 2.150 → 1.556 | 0.643 | half-goal line, no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0HC87429343P150_1 |
| Spread / handicap | Real Madrid | -0.5 → -1.5 (line moved) | DraftKings | 2.300 (+130) | 1.571 → 2.300 | 0.435 | half-goal line, no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0HC87429343N150_3 |
| Total goals | Over | 3.5 | DraftKings | 2.150 (+115) | 2.300 → 2.150 | 0.465 | half-goal line, no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0OU87429338O350_1 |
| Total goals | Under | 3.5 | DraftKings | 1.714 (-140) | 1.556 → 1.714 | 0.583 | half-goal line, no push | https://sportsbook.draftkings.com/event/35092370?outcomes=0OU87429338U350_3 |

- DraftKings 1X2 overround 1.054; de-vigged (proportional) H/D/A = 0.181 / 0.198 / 0.622

## Summary (best observed price per main outcome; comparison only, not a combined bet)
| # | Match | Fav. (book, dec.) | Draw (best) | Main total, line: Over / Under (book) | 1X2 movement (DK) | Books |
|---|---|---|---|---|---|---|
| 1 | Stuttgart at Elversberg | Stuttgart 1.833 (DK = bet365) | 4.333 bet365 | 3.5: 1.925 / 1.925 (bet365) | Stuttgart shortened slightly | DK, bet365 |
| 2 | Dortmund at Schalke | Dortmund 1.615 (bet365) | 4.333 bet365 | DK 2.5: 1.588 / 2.350; bet365 3.0 (Asian, push) | Dortmund shortened (1.690→1.606) | DK, bet365 |
| 3 | Parma at Milan | Milan 1.222 (bet365) | 6.500 bet365 | DK line moved 2.5→3.5; bet365 3.0 (Asian, push) | Milan slightly lengthened (1.200→1.211) | DK, bet365 |
| 4 | Udinese at Juventus | Juventus 1.420 (bet365) | 4.500 bet365 | 2.5: Over 1.825 bet365 / Under 2.025 bet365 | Juventus drifted (1.333→1.417) | DK, bet365 |
| 5 | Arsenal at Tottenham | Arsenal 1.952 (DK) | 3.550 DK | 2.5: 1.909 DK / 1.950 bet365 | Arsenal shortened (2.050→1.952) | DK, bet365 |
| 6 | Real Madrid at Athletic | Real Madrid 1.526 (DK) | 4.800 DK | 3.5: 2.150 / 1.714 (DK) | Real Madrid shortened (1.625→1.526) | DK only |

## Facts, inferences, uncertainty, unanswered
- Facts: every price, line, open/current value and URL in the tables above comes from the ESPN feed at the stated UTC time.
- Inferences: de-vigged probabilities (proportional method), descriptions of moves as shortening or drifting, and the settlement descriptions, which come from standard rules and not from book rules pages that were actually read.
- Uncertainty: the feed has no timestamp for when prices opened. US DraftKings prices may differ from what the customer can get in their region. Prop prices are 2–5 days old. There is only one book for event 6. The bet365 whole lines (events 2 and 3) can push.
- Unanswered for stage 3: draw-no-bet and Asian-handicap prices (not observed); BTTS and team-total Yes/No or Over/Under labels; settlement rules confirmed on the book rules pages; lineups and injuries; whether the prices are still current at decision time; whether each book is available in the customer's jurisdiction.

## Agent
- Role: markets specialist, Stage 2 of 3. Only this agent ran in this stage, and no other agent's activity is claimed. No probabilities, picks, EV or verdicts are produced here.
- Model: Claude Opus 5.5 (claude-opus-5-5).
- Actions: read the ESPN core odds feed (6 events), its DraftKings prop feed (page 1 of 2 per event), and athlete records to get goalscorer names. No paywall, region block or login was bypassed.
- Gaps: book sites, oddschecker and ESPN site.api all returned 403. No bet365 record for event 6. Prop sides are unlabelled. No price history beyond the feed's open/current fields.
