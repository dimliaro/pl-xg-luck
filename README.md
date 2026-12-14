# Premier League: Luck or skill?

**Question:** 
Which PL teams are genuinely good and which are lucky? how early in the season can we tell?

In this project we explore whether a team's results reflect real quality or luck — and whether we can spot overperformers early enough to predict a drop.

Which teams are overperforming this season, and should we expect them to drop? 

**Data:** Understat (team match-level xG and expected points), via `jeke-understat-scrapper`.
## Progress
- **Session 1:** Pulled 2025/26 season data, compared actual points vs expected points (xPts).

![Luck chart](luck_25_26.png)

**First finding:** Aston Villa earned ~14 points more than their chances justified and
finished 4th; based on xPts alone they'd have been 12th. Wolves were ~15 points below
expectation — but at 35 xPts they would still have been relegated.

Open question: is this luck or skill? Next step is to check whether over/underperformance
persists across seasons. Can we predict this season's lucky teams?


- **Session 2:**  Extended the data to 12 seasons (2014/15–2025/26, 240 team-seasons) and ranked every team-season by how far they over- or under-performed their expected points.

**Sanity Check**
Luck should roughly cancel out accross each season. In 2025/26 it summed to -20.
The reason: every draw removes 1 point from the league total (2 points for each team, leaving 1 out) 25-26 season had 104 draws versus 84 expected draws predicted by the model. To compare teams fairly, accross seasons, luck is adjusted by substracting each season's average ('luck_adj').

**5 Largest**
![Actual vs expected points](pts_vs_xpts_all(Nlargest).png)
**5 Smallest**
![Actual vs expected points](pts_vs_xpts_all(Nsmallest).png)

**Findings** 
- **Liverpool 2019-2020**  is the biggest overperofmer of the decade. 99 points from 74 expected points (+25).
But 74 points would still have made them a great team. So they were good AND lucky.
Luck sits on top of quality; it doesn't replace it.
- **Aston Villa 2025/26** (+14) ranks 7th of the decade, and 2025/26 is the only season with two teams in the top 10 (Villa and Sunderland).
- **Manchester United** appears twice in the top 10 (2017/18 and 2023/24), but six years apart with different managers and squads. Even though I'm a United fan, that's not evidence that overperformance persists.

**Model limitation:** xG measures the quality of chances, not the quality of the goalkeeper (David De Gea saving the Titanic!)
facing them. An elite goalkeeper season shows up here as "luck", even though it's skill.

**Next (Session 3):** Does luck in one season predict luck in the next? If it's mostly luck, the relationship should be close to zero.


- **Session 3:** Tested whether over/underperformance persists from one season to the next.

**Method:** For every team, each season was paired with the same team's *next* season
(a self-join on team and season + 1). This gives 187 pairs across 11 consecutive-season
transitions; relegated teams drop out because they have no next Premier League season.
I then measured the year-to-year correlation (Pearson r) of two things: quality (xPts)
and luck (points above xPts, adjusted per season).

![Year-to-year persistence](persistence.png)

**Findings:**

| Metric | Year-to-year r | p-value | Interpretation |
|---|---|---|---|
| Quality (xPts) | 0.76 | < 0.001 | Persists strongly |
| Luck (pts − xPts) | 0.11 | 0.14 | No significant persistence |

- Quality is stable: this season's xPts explain about 58% (r²) of the variation in next season's xPts.
- Luck mostly disappears: a team that is +15 points "lucky" one season is expected to be only
  about +1.5 the next. This is **regression to the mean**.
- Example: Liverpool 2019/20, the luckiest season of the decade (+25), had roughly neutral luck
  the following season.

**Caveat:** A p-value of 0.14 doesn't prove luck has *zero* persistence — it means there's no
significant evidence of it. If a skill component exists (e.g. elite finishing or goalkeeping),
it is small. Relegated teams are also excluded from the pairs, which could slightly bias the result.

**Conclusion so far:** When a team's points run well ahead of its xPts, the gap is mostly
luck — expect it to shrink.

**Next:** How early in a season can we tell? Using match-by-match data, check after how many
games xPts becomes a better predictor of final points than the actual table.


- **Session 4:** How early in a season can we tell?

**Method:** Ordered every team's matches within each season and computed running totals.
At each point of the season (after 1, 2, ... 37 games), I compared two predictors of the
points a team would earn in its *remaining* games: points so far (the table) and xPts so far.
Predicting remaining points — rather than final points — avoids giving the table an unfair
advantage, since final points already include points so far. This is a backtest: the
"future" is already known for past seasons, so each predictor can be scored against it.

![How early can we tell](how_early.png)

**Findings:**
- At almost every stage of the season, xPts so far predicts remaining points better than
  the table does (e.g. after 10 games: r = 0.71 vs 0.68; after 19 games: r = 0.76 vs 0.70).
- The advantage appears from the very first games and holds until the final rounds.
- Both curves fall late in the season because the target itself gets noisier: predicting
  points from a handful of remaining games is mostly luck. In the last game, neither
  predictor does better than the other.

**Conclusion:** If you want to know how a team will do from here on, look at its xPts,
not its league position.

- **Session 5:** Applied the findings to the live 2026/27 season (data as of <DATE>,
  after 6 games for every team).

**Method:** Projected each team's final points two ways, keeping the points already earned:
current pace (points per game) vs xPts pace (xPts per game). Session 4 showed the xPts pace
is the better predictor of remaining points.

![2026/27 projections](projection_2026-10-13.png)

**Projections as of <DATE>:**
- **Expected to climb:** Nottingham Forest (5 pts now, ~14th → projected 4th, ~66 pts),
  plus Bournemouth, Fulham, Tottenham and Sunderland.
- **Expected to slow down:** Manchester City and Arsenal still projected 1st and 2nd,
  but well below their current pace (City's current pace would mean 114 points).
  Hull, Chelsea, Ipswich and Newcastle are projected to drop from mid-table.
- **Projected bottom three:** Fulham, Aston Villa, Coventry. Aston Villa, last season's
  biggest overperformer (+14), has lost both its luck and some of its quality
  (1.34 → 0.96 xPts per game).

**Limitations:** After only 6 games these projections are noisy: a single result moved
Newcastle's projection by 4 points. They ignore the schedule and last season's quality,
so they are probably too extreme in both directions.

**Check-in:** I'll revisit these projections later in the season to see how they held up.


# Model v2 (shrinkage):** After a few games, this season's xPts per game is noisy (Session 4),
  while last season's quality is a strong guide (r = 0.76, Session 3). So v2 blends the two:
  last season's xPts per game counts like K extra "virtual games", and as real games are played,
  this season gradually takes over.

      blended rate = (xPts this season + K × last season's xPts per game) / (games played + K)

  Promoted teams have no Premier League data from last season, so they use this season's rate only.
  The original projection (13 Oct, v1) is kept unchanged for comparison.

- **Session 6:** Is v2 actually better, and what is the right K?

**Method:** Backtest on 11 past seasons (2015/16–2025/26, 220 team-seasons). For each team,
time was frozen after 8 games and its remaining points were projected with K = 0, 5, 10, 20, 30, 50.
K = 0 is v1 (no weight on last season). Projections were scored with MAE: the average number
of points the projection was off by.

![Tuning K](tune_k_after_8.png)

**Findings:**

| Projection | MAE (points) |
|---|---|
| Table pace (current points per game) | 13.31 |
| v1: this season's xPts only (K = 0) | 9.26 |
| v2: K = 10 | 7.54 |
| v2: K = 20 or 30 | 7.44 |
| v2: K = 50 | 7.50 |

- Adding last season cuts the projection error by about 20% compared with v1, and by almost
  half compared with the league table.
- After 8 games, last season is worth roughly 20 games of this season. Any K between 10 and 30
  performs almost the same; the big gain is going from K = 0 to any reasonable K.
- Even the best model is off by about 7.4 points over the remaining 30 games: there is still
  a lot of uncertainty in a football season.

**Limitations:** Tested only at the 8-game mark. Promoted teams get no shrinkage, which may
make them look worse than they are relative to other teams.

**Across the season:** the same backtest after 4, 8, 15 and 25 games.

| Games played | v1 (K = 0) | Best v2 | Improvement | Table pace |
|---|---|---|---|---|
| 4 | 13.12 | 8.67 (K = 20) | −34% | 20.45 |
| 8 | 9.26 | 7.44 (K = 20–30) | −20% | 13.31 |
| 15 | 5.91 | 5.42 (K = 10) | −8% | 6.80 |
| 25 | 3.93 | 3.70 (K = 20–30) | −6% | 4.20 |

Last season helps most early on and less as games accumulate. The best K stays around
10–20 throughout, because the formula already reduces last season's weight as more games
are played. v2 now uses K = 20.

Note: MAE falls later in the season for every method simply because fewer games remain,
so values are only comparable within the same row.

- **Session 7:** Strength of schedule: were some teams helped or hurt by who they've played?

**Method:** Paired every match's home and away rows (same date, mirrored xG/xGA) to find each
team's opponent. Each team's strength was measured with the Model v2 blended xPts rate (K = 20).
A team's strength of schedule is the average strength of the opponents it has faced, compared
with the league average. Data: snapshot of the first 8 games (Understat was offline at the time).

**Findings:**
- Hardest schedules so far: Sunderland and Aston Villa. Easiest: Fulham and Manchester City.
- The effect is small: the gap between the easiest and hardest schedules is only about 2 xPts
  over 8 games. So far, luck has mattered more than schedule.
- Aston Villa's results were not inflated by easy opponents: it faced the second-hardest
  schedule, including Arsenal and Man City.

**Limitations:** Home advantage is ignored (only *who*, not *where*). Strong teams look like
they have easier schedules partly by construction, since a team never plays itself.

**Next (Session 8):** the remaining schedule: who has the hardest run-in from here?

- **Check-in (11 Dec 2026):** How did the 13 October projections do, 8 games later?

**Method:** Recovered the points-per-game rate each method used on 13 October (after 6 games),
projected the points each team would gain over the next 8 games, and compared with what
actually happened (MAE). v2 (K = 20) was applied retroactively to the same 13 October data.

![Check-in](check_in_2026-12-11.png)

| Method | MAE (points over 8 games) | vs table pace |
|---|---|---|
| Table pace | 5.48 | — |
| v1: xPts (published 13 Oct) | 4.30 | −22% |
| v2: xPts + last season | 3.41 | −38% |

- The published projection (v1) beat the league table by about 22%.
- v2 cut the error by a further ~21%, close to the ~20% the Session 6 backtest predicted.
- Only v1 was published on 13 October; v2 was built afterwards, with K chosen on past seasons,
  not on this season's results.
- 20 teams over 8 games is a small sample: encouraging, not conclusive.
