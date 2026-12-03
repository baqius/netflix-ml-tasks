Netflix ML Tasks
Four tasks from the Auspify Technologies remote machine learning internship (Sep–Oct 2026). Data: 8,790 Netflix titles(Auspify link).

Task 1: content-based recommender (TF-IDF, cosine similarity). Checked by genre overlap on 200 random titles (96.8%; this check is partly circular because genre is a feature).
Task 2: Movie vs TV Show classifier. Random forest 98.1% test accuracy. Features that reveal the answer (duration, type-named genres) were excluded.
Task 3: 12-class rating classifier. Tuned random forest: about 46% accuracy, macro F1 0.36. Limited by rare classes.
Task 5: monthly titles added, forecast with a seasonal baseline, ARIMA and SARIMA. SARIMA had the lowest MAE (35.6) and RMSE (43.2); the baseline had slightly lower MAPE. 8-month forecast with 95% interval.
Tools: Python, pandas, scikit-learn, statsmodels. Run notebooks in order.
