# Predicting Next-Season Hitter Performance

Predicts a hitter's home runs per game and OPS for the following season, using Lahman baseball data from 1980 onward.

## Approach

- **Data:** Combined mid-season stints into one row per player-season. Kept seasons with at least 200 plate appearances, ages 20–42, and a following season to predict.
- **Features:** Compared an original set of basic stats with an expanded set adding per-plate-appearance rates, league context, two prior seasons, a Marcel-style projection, park factor, body size and handedness.
- **Models:** Linear Regression, Ridge, Random Forest and XGBoost.
- **Baselines:** Repeating the current season (both targets) and a Marcel-style projection (home runs only).
- **Evaluation:** Trained on seasons before 2020 and tested on 2020 onward. Used 5-fold cross-validation grouped by player on the training data. Reported R² and RMSE.
- **Analysis:** Feature group ablation, feature importance (impurity and permutation) and K-Means player archetypes (k=4).

## Dependencies

Python 3 with:

- numpy
- pandas
- matplotlib
- scikit-learn
- xgboost
- jupyter


## How to Run

1. Keep `Batting.csv`, `People.csv` and `Teams.csv` in the same folder as the notebook. If using Google Colab, upload all three to the session first.
2. Open `ML_Sabermetrics_Final_Project.ipynb` and run all cells.

Figures and tables are saved to `project_outputs/`.
