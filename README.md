# Netflix ML Tasks

Four tasks from the Auspify Technologies remote machine learning internship (Sep–Oct 2026).

## Data

8,790 Netflix titles (Auspify link).

## Tasks

| Task | Goal | Method | Result |
|------|------|--------|--------|
| 1 | Content-based recommender | TF-IDF, cosine similarity | 96.8% genre overlap on 200 random titles |
| 2 | Movie vs TV Show classifier | Random forest | 98.1% test accuracy |
| 3 | 12-class rating classifier | Tuned random forest | About 46% accuracy, macro F1 0.36 |
| 5 | Monthly titles added (forecast) | Seasonal baseline, ARIMA, SARIMA | SARIMA: MAE 35.6, RMSE 43.2 |

### Task 1: Content-based recommender
Recommends similar titles using TF-IDF and cosine similarity. Checked by genre overlap on 200 random titles (96.8%). This check is partly circular because genre is one of the features.

### Task 2: Movie vs TV Show classifier
Random forest with 98.1% test accuracy. Features that reveal the answer (duration, type-named genres) were excluded.

### Task 3: Rating classifier
12-class classifier using a tuned random forest. Accuracy is about 46% with a macro F1 of 0.36, limited by rare classes.

### Task 5: Time-series forecast
Forecasts the number of titles added per month using a seasonal baseline, ARIMA and SARIMA. SARIMA had the lowest MAE (35.6) and RMSE (43.2), while the baseline had slightly lower MAPE. Includes an 8-month forecast with a 95% interval.

## Tools

Python, pandas, scikit-learn, statsmodels.

## Usage

Run the notebooks in order.
