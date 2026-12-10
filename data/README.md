# Data sources and usage

The original project used five CSV files from [Eoin A. Moore's historical NBA dataset on Kaggle](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores):

- `PlayerStatistics.csv` — core player-game dataset, **approximately 375 MiB**; too large for a standard GitHub repository file. Download the original source data and place it in this folder.
- `Players.csv` — names and player IDs.
- `Games.csv` — game identifiers, home/away teams, and dates.
- `TeamStatistics.csv` and `TeamHistories.csv` — inspected as context, not model features.

**The December 2026 snapshot used for the report may not match newer Kaggle downloads.** The source notebook expects all five files in `data/`. The analysis outputs `NBA_Cleaned.csv`, `NBA_Project.db`, `NBA_Final.db`, and plots when executed from the repository root.

The main dataset was not uploaded here due to GitHub size limits. Source files are redistributable only according to the source dataset's terms.
