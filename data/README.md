# Dataset setup

This project uses a December 2026 snapshot of five CSV files from [Eoin A. Moore's NBA dataset on Kaggle](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores).

| File | Role | GitHub status |
| --- | --- | --- |
| `Players.csv` | Player identities and names | Included |
| `TeamHistories.csv` | Historical team metadata | Included |
| `Games.csv` | Game dates and home/away teams | Upload needed |
| `TeamStatistics.csv` | Supplemental team context | Upload needed |
| `PlayerStatistics.csv` | Main player-game modeling dataset | Upload needed — use Git LFS |

The `PlayerStatistics.csv` file is approximately 375 MiB, above GitHub's 100 MiB limit for ordinary Git files. Git LFS stores large file contents separately while keeping versioned pointers in the repository. The three files not yet uploaded are available in the original project data.

To reproduce the analysis, place all five CSVs in `data/` and run the notebook from the repository root. It creates `NBA_Cleaned.csv`, `NBA_Project.db`, `NBA_Final.db`, and figures as local outputs.

*Note:* Counts and results reflect the project's original snapshot; the current Kaggle release may differ.
