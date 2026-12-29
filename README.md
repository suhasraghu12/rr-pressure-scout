# RR Pressure Scout

Which T20 players deliver when the match is actually on the line?

**[Open the live dashboard](https://suhasraghu12.github.io/rr-pressure-scout/)**

Built for Round 1 of SupeRR Selector Season 2, a contest by Rajasthan Royals and Unstop. The brief was to identify the most reliable players under pressure.

## The main finding

Only 30% of deliveries are pressure balls, but they hold 63% of all the swings in win chance. A player's overall average hides how he performs on the balls that decide matches, so this project scores those balls separately.

| | |
|---|---|
| Matches | 867 IPL and T20I matches, 2022 to 2026 |
| Deliveries scored | 200,961 |
| Players ranked | 110 batters and 110 bowlers |

## How it works

1. **Replay every match.** Each game is rebuilt ball by ball, and a win predictor is trained on the situation before every delivery.
2. **Find the balls that matter.** Each ball is scored by how much it could swing the result. The top 30% are pressure balls. Needing 20 off 12 is pressure. Needing 92 off 12 is not, because the game is already decided.
3. **Rate the players.** The score combines three things:
   - impact on pressure balls (60%)
   - how far the player rises above his normal level (20%)
   - how often he delivers (20%)
4. **Test the ranking.** Players are re-ranked under three definitions of pressure and across 300 reshuffled seasons.

Impact is measured in percentage points of win chance added per 100 balls, compared with an average player.

## Results

The last column shows how often a player stayed in the top 10 across the 300 reshuffles. A random qualified player would manage about 9%.

**Top 5 batters**

| Rank | Player | Pressure balls | Impact, pressure | Impact, normal | Top 10 in reshuffles |
|---|---|---|---|---|---|
| 1 | Suryakumar Yadav | 917 | 12.07 | 10.89 | 68% |
| 2 | Tim David | 441 | 10.72 | 8.22 | 65% |
| 3 | Tilak Varma | 831 | 11.17 | 3.62 | 51% |
| 4 | Shreyas Iyer | 525 | 11.19 | 8.89 | 38% |
| 5 | Daryl Mitchell | 329 | 6.76 | -1.86 | 25% |

**Top 5 bowlers**

| Rank | Player | Pressure balls | Impact, pressure | Impact, normal | Top 10 in reshuffles |
|---|---|---|---|---|---|
| 1 | Rashid Khan | 760 | 6.81 | 0.95 | 89% |
| 2 | Jasprit Bumrah | 562 | 6.60 | 0.74 | 68% |
| 3 | Josh Hazlewood | 476 | 7.33 | 1.49 | 63% |
| 4 | Sunil Narine | 488 | 5.00 | 1.18 | 65% |
| 5 | Krunal Pandya | 446 | 5.68 | 0.31 | 57% |

The dashboard also has an auction-ready list, which removes players RR could not buy: those predicted to be retained, those already at RR and those not available in the IPL.

## Limitations

- **Some rankings are much firmer than others.** Rashid Khan stays in the top 10 in 89% of reshuffles, Daryl Mitchell in 25%.
- **The definition of pressure matters.** Glenn Phillips ranks 1st under two of the three definitions and 78th under the third.
- **Availability is a forecast.** Retention status uses predictions published on 8 November 2026, before the official retentions on 17 November.

## In this repository

`index.html` is the complete dashboard, built with D3.js. It contains summary figures only. The contest's ball-by-ball data is not included.

## Author

Suhas Raghu, AI/ML engineer, Bengaluru. [Portfolio](https://suhasraghu12.github.io/)
