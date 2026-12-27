# NFL Win Correlation

This project explores the relationship between team-level offensive statistics and regular-season wins in recent NFL regular seasons. Using publicly available offensive and standings data, I perform data cleaning, integration, correlation analysis, and visualization to identify which metrics are most associated with winning.

The project emphasizes reproducible data analysis, handling real-world messy datasets, and statistical reasoning.

---

## Project Goals

- Clean and standardize real-world sports datasets
- Merge offensive performance data with team standings
- Quantify relationships between offensive metrics and team wins
- Visualize correlations clearly
- Demonstrate reproducible data analysis in Python

---

## How to Run

```bash
git clone https://github.com/steven150704/NFL-Win-Correlation
cd NFL-Win-Correlation
pip install -r data/requirements.txt
jupyter notebook win_analysis.ipynb
```

Run all cells top to bottom — later cells depend on dataframes and functions defined earlier (e.g. the multi-season regression cells depend on `df_team` and `model` from the single-season section).

---

## Data Sources

- **Team Offensive Statistics (2021)**  
  Season-level offensive metrics including passing, rushing, scoring, efficiency, and penalties.  
  Source: [Pro Football Reference – Team Offense 2021](https://www.pro-football-reference.com/years/2021/)  
  > Data was downloaded and **cleaned and renamed manually** for analysis.

- **AFC and NFC Standings (2021)**  
  Team win totals by conference.  
  Source: [Pro Football Reference – 2021 Standings](https://www.pro-football-reference.com/years/2021/)  

- **Team Offensive Statistics (2022)**  
  Season-level offensive metrics including passing, rushing, scoring, efficiency, and penalties.  
  Source: [Pro Football Reference – Team Offense 2022](https://www.pro-football-reference.com/years/2022/)  
  > Data was downloaded and **cleaned and renamed manually** for analysis.

- **AFC and NFC Standings (2022)**  
  Team win totals by conference.  
  Source: [Pro Football Reference – 2022 Standings](https://www.pro-football-reference.com/years/2022/)  

- **Team Offensive Statistics (2023)**  
  Season-level offensive metrics including passing, rushing, scoring, efficiency, and penalties.  
  Source: [Pro Football Reference – Team Offense 2023](https://www.pro-football-reference.com/years/2023/)  
  > Data was downloaded and **cleaned and renamed manually** for analysis.

- **AFC and NFC Standings (2023)**  
  Team win totals by conference.  
  Source: [Pro Football Reference – 2023 Standings](https://www.pro-football-reference.com/years/2023/)  

- **Team Offensive Statistics (2024)**  
  Season-level offensive metrics including passing, rushing, scoring, efficiency, and penalties.  
  Source: [Pro Football Reference – Team Offense 2024](https://www.pro-football-reference.com/years/2024/)  
  > Data was downloaded and **cleaned and renamed manually** for analysis.

- **AFC and NFC Standings (2024)**  
  Team win totals by conference.  
  Source: [Pro Football Reference – 2024 Standings](https://www.pro-football-reference.com/years/2024/)  

> Data in this repo was manually exported from Pro Football Reference for personal, educational analysis — not intended for redistribution as a standalone dataset. See [Pro Football Reference's Terms of Use](https://www.sports-reference.com/data_use.html) for their data-use policies.

---

## Methodology

### Data Cleaning & Standardization
- Removed Excel artifacts
- Dropped non-team summary rows (`Avg Team`, `League Total`, `Avg Tm/G`) included in the raw export before any matching or merging, so they can't get fuzzy-matched onto a real team
- Normalized team names (case, whitespace, special characters)
- Converted numeric columns to appropriate types

### Identifier Reconciliation
- Used **RapidFuzz** to resolve minor inconsistencies in team naming conventions across datasets
- Prevented data loss during merges and avoided manual corrections

### Data Integration
- Combined AFC and NFC standings
- Merged offensive stats with standings using standardized team names
- Asserted exactly 32 teams survive the merge, as a sanity check against silent duplicate or mismatched rows

### Correlation Analysis
- Used **Pearson correlation** to assess linear relationships between offensive metrics and wins
- Removed constant or non-informative variables
- Ranked metrics by strength of association with team success

### Visualization
- Bar plots comparing correlations across offensive metrics
- Highlighted the top correlations for clarity
- Included axis labels and numeric annotations
- Correlation heatmaps (full 17-stat matrix and single-vs-multi-season comparison) to visualize multicollinearity
- Regression diagnostics: actual-vs-predicted scatter and coefficient plots with 95% confidence intervals, including a direct single-season vs multi-season comparison

---

## Key Findings

- **Score%**, **Yards per Pass Attempt (Yds/PassAtt)**, and **ExpectedPoints** show the strongest positive correlations with team wins (0.77, 0.77, and 0.72, respectively).
  - **Score%** and **Yds/PassAtt** reflect offensive efficiency.
  - **ExpectedPoints** represents the total expected points contributed by all offensive plays over the season, showing that teams generating more scoring opportunities across the season tend to win more games.

- Passing production is also meaningfully associated with wins: **PassYds** (0.66) and **PassTD** (0.63) both show moderately strong positive correlations, as does **Pass 1stD** (0.55).

- Rushing production shows a positive but weaker relationship: **RushTD** (0.57) and **RushYds** (0.41) correlate positively with wins, while **RushYds/Att** (0.20) is only weakly associated — suggesting rushing volume and scoring matter more than per-carry efficiency.

- Turnover-related metrics (**TO%, Fumbles Lost, Interceptions**) show negative correlations with wins. This is an association in the analyzed season, not evidence that these metrics independently cause changes in wins.

- Penalty-related metrics (**Penalties, PenYds, 1stDByPen**) show weak positive correlations, which is likely incidental rather than causal — teams that run more plays and sustain more drives may simply accumulate more penalties along the way.

- Overall, **offensive efficiency and cumulative scoring contributions (Score%, Yds/PassAtt, ExpectedPoints)** show the strongest pairwise associations with wins, with passing production close behind. These correlations do not establish independent effects or causation. No single statistic dominates, and rushing efficiency in particular shows only a weak relationship with winning.

---

## Controlling for Collinearity

Before running a multivariate model, it's worth checking how correlated the offensive stats are with *each other*, not just with wins. A full correlation matrix across all 17 offensive metrics shows several tightly coupled pairs — `PassYds`↔`Pass 1stD` (0.95), `TO`↔`TO%` (0.95), `Score%`↔`ExpectedPoints` (0.91), and notably `Score%`↔`Yds/PassAtt` (0.83), the two strongest single-stat predictors of wins. This is the direct explanation for why the regression below flags a high condition number: several of the "best" predictors aren't independent signals but are different measurements of largely the same thing.

The findings above are also pairwise Pearson correlations, which don't account for offensive stats moving together (e.g. more passing yards tends to come with a higher Score%). A multiple regression on `Score%`, `Yds/PassAtt`, `RushYds`, and `TO%` (R²=0.64) estimates each feature's association with wins while holding the other included features constant. In this single-season model, `RushYds` and `TO%` have p-values of 0.72 and 0.98, respectively, so the analysis does not provide evidence that either has an association with wins beyond the other included features. These p-values are based on the model's conventional OLS standard errors and should be interpreted cautiously.

Two plots illustrate the fitted model. The actual-versus-predicted scatter (R²=0.64) shows in-sample fit because the model is evaluated on the same 2023 observations used to estimate it; it does not establish how accurately the model would predict wins in an unseen season. Cleveland Browns and Pittsburgh Steelers have more wins than the model estimates, while the Arizona Cardinals and LA Chargers have fewer. A coefficient plot with 95% confidence intervals shows the intervals for `RushYds` and `TO%` crossing zero, consistent with their non-significant conditional associations in this single-season model.

A partial-correlation check confirms this directly — controlling for `Score%` collapses the raw correlations substantially:

| Stat | Raw r | Partial r (controlling for Score%) |
|---|---|---|
| PassYds | 0.66 | 0.20 |
| PassTD | 0.63 | 0.08 |
| RushYds | 0.41 | 0.07 |
| RushTD | 0.57 | 0.22 |

In other words, most of what looks like a "passing volume matters" or "rushing matters" signal in the raw correlations is largely explained by teams that score efficiently also happening to accumulate more yards and touchdowns along the way — not by yardage or touchdowns independently driving wins.

## Multi-Season Analysis 

A single season (2023, n=32 teams) is a small sample for examining correlations across 17 offensive metrics. Extending the same pipeline to 2021, 2022, and 2024 gives 128 team-season observations: one observation for each of 32 teams in each of four seasons.

| Stat | 2023 only (n=32) | 2021–2024 (n=128) |
|---|---|---|
| Score% | 0.77 | 0.77 |
| ExpectedPoints | 0.72 | 0.77 |
| Yds/PassAtt | 0.77 | 0.71 |
| PassTD | 0.63 | 0.64 |
| PassYds | 0.66 | 0.58 |
| RushTD | 0.57 | 0.53 |
| TO% | -0.09 | -0.43 |
| TO | -0.13 | -0.43 |
| Int | -0.13 | -0.39 |
| Penalties | 0.22 | -0.07 |
| PenYds | 0.34 | 0.00 |

The top-line finding is consistent across the two samples: **Score%, ExpectedPoints, and Yds/PassAtt have the strongest positive correlations with wins.** These are associations, not evidence that the metrics independently cause wins. Two things change meaningfully with more data:

- **Turnovers matter more than the single-season data suggested.** `TO%`, `TO`, and `Int` all show a much stronger negative relationship with wins once the sample grows (roughly -0.13 → -0.43). The 2023-only sample was too small to pick this up reliably.
- **The penalty correlations were noise.** `Penalties` and `PenYds` looked weakly positive in 2023 alone but flatten to roughly zero across four seasons, consistent with the incidental relationship suspected in the single-season findings — teams that run more plays picking up more penalties along the way, rather than penalties themselves being linked to winning.

### Multi-Season Regression

The same four-feature OLS regression fit to the full 2021–2024 dataset (128 team-season observations) gives a similar R² (0.640 vs. 0.643), while the conventional coefficient p-values differ from the single-season model. Because the same teams appear in multiple seasons, these observations are not fully independent. The reported OLS p-values do not account for this team-level dependence and may understate uncertainty:

| Feature | 2023 only (n=32) | 2021–2024 (n=128) |
|---|---|---|
| Score% | not significant (p=0.078) | p<0.001 |
| Yds/PassAtt | not significant (p=0.058) | p=0.010 |
| RushYds | not significant (p=0.722) | not significant (p=0.498) |
| TO% | not significant (p=0.981) | p=0.007, coef -0.18 |

At n=32, none of the four coefficients reached conventional significance in the single-season model. In the pooled 2021–2024 model, the conventional OLS p-values for `Score%`, `Yds/PassAtt`, and `TO%` fall below 0.05, while `RushYds` does not. These results suggest that the estimated conditional associations are more precisely estimated in the larger pooled dataset under the model's assumptions. However, because repeated observations from the same teams are treated as independent, the multi-season p-values may overstate the strength of the evidence. The coefficient comparison plot shows the estimated coefficients and conventional 95% confidence intervals; it does not resolve the dependence limitation.

---

## Limitations

- The single-season findings above are based on 32 teams — a small sample for examining correlations across 17 offensive metrics, which is part of why the multi-season extension was added.
- The multi-season analysis includes 128 team-season observations, but treats them as independent even though each team appears in four seasons. Outcomes for the same team across years may be correlated, so conventional OLS standard errors and p-values may understate uncertainty. The pooled analysis should not be interpreted as 128 fully independent observations.
- These are still Pearson correlations and a small 4-feature OLS regression rather than a fully controlled multivariate model. The regression addresses collinearity among four selected metrics, but wasn't extended to the full 17-metric set.

---

## Future Directions

- **Extend the regression to the full feature set.** The current model only uses 4 of the 17 available offensive metrics. A regularized approach would handle the correlated predictors better than dropping variables by hand, and could reveal whether any of the excluded stats (e.g. `PassTD`, `Pass 1stD`) add value once penalization accounts for collinearity.

- **Bring in defensive and special teams stats.** This analysis only looks at offensive production. Wins are a function of point differential. Therefore defensive efficiency (points/yards allowed, takeaways forced) and special teams metrics are a natural next dataset to pull from Pro Football Reference and merge in the same way.

- **Validate out-of-sample.** All current regression results are fit and evaluated on the same data. A proper train/test split (e.g. train on 2021–2023, test on 2024) or leave-one-season-out cross-validation would show whether the model predicts wins in unseen seasons rather than describing the seasons it was trained on.

- **Model the team-season dependency directly.** The multi-season analysis currently treats all 128 team-season observations as independent, which may understate uncertainty since the same team appears in all four seasons. A mixed-effects model with a team-level random intercept would account for this properly instead of just flagging it as a limitation.

- **Test for non-linear relationships.** Pearson correlation and OLS both assume linearity. It's plausible some stats matter differently at the extremes (e.g. turnovers might barely matter until a threshold, then hurt sharply). This is something that could be checked with a tree-based model or polynomial terms. 

- **Extend further back in time.** Four seasons (n=128) is still a modest sample for 17 offensive metrics. Pulling 2015–2020 in addition would both grow the sample and let the analysis check whether these relationships have shifted as the league has become more pass-heavy over time, while still being relevant to modern play styles.

---

## Repository Structure

```text
NFL-Win-Correlation/
│
├─ data/
│   ├─ team_offense_2021.csv
│   ├─ team_offense_2022.csv
│   ├─ team_offense_2023.xlsx
│   ├─ team_offense_2024.csv
│   ├─ afc_standings_2021.csv
│   ├─ afc_standings_2022.csv
│   ├─ afc_standings_2023.xlsx
│   ├─ afc_standings_2024.csv
│   ├─ nfc_standings_2021.csv
│   ├─ nfc_standings_2022.csv
│   ├─ nfc_standings_2023.xlsx
│   ├─ nfc_standings_2024.csv
│
├─ win_analysis.ipynb
│
├─ requirements.txt
├─ README.md
```