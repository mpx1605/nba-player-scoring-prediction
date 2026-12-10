# Predicting NBA Player Scoring Using Historical Performance

**NBA analytics | Python · Pandas · SQL/SQLite · scikit-learn · Matplotlib**

An end-to-end project studying whether earlier NBA regular-season performances can predict points scored in a player's next **recorded appearance**. Developed for Rutgers University CS 210 by **Mahit Patel, Jay Patel, and Mukund Patel** (December 2026).

## Key result

Across five NBA seasons (2020–21 through 2024–25), the **season-to-date scoring average** outperformed the other four evaluated prediction approaches on the held-out 2024–25 season: **MAE 4.711 points, RMSE 6.205, R² 0.504**. More model complexity did not necessarily produce better predictions.

![Held-out 2024–25 test MAE across five scoring prediction methods](assets/test-model-mae.svg)

## Project at a glance

| Metric | Value |
| --- | ---: |
| Cleaned player-game observations | 126,298 |
| Players | 991 |
| Games | 5,934 |
| Teams | 30 |
| Observations eligible after 5 previous appearances | 112,638 |
| Training data | 2020–21 to 2022–23 (66,878 records) |
| Validation data | 2023–24 (22,227 records) |
| Test data | 2024–25 (23,533 records) |

## Pipeline

1. **Collect and validate data.** Inspect five related NBA files: `PlayerStatistics.csv`, `Players.csv`, `Games.csv`, `TeamStatistics.csv`, and `TeamHistories.csv`. Three contribute directly to the analytical pipeline; two provide exploratory context. All originate from a single Kaggle dataset.
2. **Clean records.** Filter to five regular seasons, remove 28,720 records with missing minutes, and recover 26,018 missing player-team/opponent IDs from the game records. Retain 126,298 cleaned appearances.
3. **Design a SQLite relational database.** Build `Players`, `Teams`, `Games`, and `PlayerStatistics` tables with primary/foreign keys and referential-integrity checks. Query scoring patterns using joins, aggregation, and conditional logic.
4. **Explore performance.** Analyze scoring distributions, top scorers, seasonal averages, home-versus-away performance, opponent splits, minutes, assists, and player-level variance.
5. **Engineer time-aware features.** Use `shift(1)` before rolling five-game and expanding season-to-date averages within each player/season, preventing a game's actual result from entering that game's predictors.
6. **Compare prediction approaches.** Evaluate two historical-average baselines and three linear regression configurations using chronological training, validation, and test seasons.

## Model comparison: held-out 2024–25 season

| Approach | MAE ↓ | RMSE ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| **Season-to-date average** | **4.711** | **6.205** | **0.504** |
| Last 5 games average | 4.851 | 6.402 | 0.472 |
| Simple linear regression | 4.854 | 6.314 | 0.486 |
| Multiple linear regression | 4.818 | 6.278 | 0.492 |
| Expanded linear regression | 4.825 | 6.285 | 0.491 |

**Interpretation:** The longer season-to-date scoring history was a stronger baseline than the recent five-game average or the tested regressions. The regression versions did **not** include season-to-date average as an input, so this does not imply regression can never outperform that baseline.

### Error analysis

| Actual game points | Test observations | Mean absolute error |
| --- | ---: | ---: |
| 0–10 | 13,009 | 3.595 |
| 11–20 | 7,118 | 5.013 |
| 21+ | 3,406 | 8.342 |

Unusually high-scoring games were harder to predict. These groups use actual final scores, so this comparison is retrospective, not a pregame difficulty classification.

## Repository files and reproducibility

**Currently published:** [`notebooks/Final_Project_Code.ipynb`](notebooks/Final_Project_Code.ipynb), [`assets/test-model-mae.svg`](assets/test-model-mae.svg), and [`data/README.md`](data/README.md), plus this README, `.gitignore`, and `requirements.txt`.

**Not included in this GitHub repository yet:** the five raw CSV files and the full PDF project report. This portfolio README summarizes the report, but the notebook cannot execute until the original CSVs are supplied. The original source materials and report are retained separately by the project owner.

**Data limitation:** `PlayerStatistics.csv` is approximately 375 MiB and exceeds GitHub's 100 MiB per-file limit; it should be obtained from the original dataset source and placed in `data/PlayerStatistics.csv`, rather than pushed to ordinary Git history.

**Data source:** [Eoin A. Moore — Historical NBA Data and Player Box Scores (Kaggle)](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores). Results reflect the project's local December 2026 snapshot; newer Kaggle data can yield different counts.

### Suggested local setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run the notebook from the repository root with all matching source CSVs in `data/`. It builds cleaned data and SQLite databases, then performs SQL, exploratory analysis, and prediction evaluations. **A clean full rerun after portability changes has not yet been independently verified.**

## Tools and methods

Python, Pandas, NumPy, SQLite, SQL joins and aggregations, relational schema design, Matplotlib, scikit-learn linear regression, rolling and expanding historical averages, chronological validation, MAE, RMSE, and R².

## Limitations

- Predictions are conditional on a recorded appearance and at least five previous appearances that season; player availability and injuries are not predicted.
- The datasets come from one published source, not five independent sources.
- Five prediction **approaches** were compared, but the fitted models are three variations of one algorithm: ordinary least-squares linear regression.
- No prospective rest, injury, lineup, or advanced opponent-strength factors were included.
- This is a historical season-based evaluation, not a deployed real-time forecasting system.

## Credits

**Mahit Patel, Jay Patel, and Mukund Patel**, Rutgers University — CS 210 group project, December 2026. All three are credited; individual task attribution should follow the group's verified contribution statement.
