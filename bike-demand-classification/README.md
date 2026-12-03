# Bike Demand Classification

I trained decision trees to classify hourly bike rental demand in Seoul using time of day, weather, season, holiday status, and whether the bike-sharing service was operating. The selected four-class tree reached **79.53% accuracy on 1,314 held-out hours**.

- Data preparation, model comparisons, and evaluation. [Project notebook](bike-demand-classification.ipynb)
- The Seoul dataset with 8,760 hourly records from December 2017 through November 2018. [Bike rental data](SeoulBikeData-4.csv)

## How I prepared the data and evaluated the models

1. **Audited and encoded the data.** I checked data types, ranges, categories, missing values, and duplicates. I found no missing values or duplicate rows. I converted wind speed to km/h, encoded season as indicator columns, and converted holiday and service status to Boolean values.
2. **Defined the demand classes.** I kept zero rentals in a separate class and split positive counts into five quantile bins for the baseline. I then tried three positive-demand bins to get four classes in total (None, Little, Moderate, and High). I excluded the rental count from the predictors because it defined the target.
3. **Tested outliers and engineered features.** I used Local Outlier Factor on a copy with injected temperature extremes and trained the trees on the original observations. I also tested an alternate feature set with time-of-day bands, apparent temperature, and a wind-rain index. Its mean four-fold accuracy was 61.38%, compared with 68.45% for the six-class baseline.
4. **Compared and tested the trees.** I reserved 15% of the rows for testing with a stratified random split and compared depth and minimum leaf size using validation accuracy and four-fold cross-validation. The selected tree used a maximum depth of 20 and a minimum of eight samples per leaf. It averaged 80.35% in cross-validation before I refit it on the combined training and validation rows.

## Held-out results

The final tree reached **0.84 macro F1**. Moderate demand was the hardest class, with 0.68 recall. The four-class setup uses broader labels, which changes the prediction task. The quantile cutoffs were computed before splitting the data, and the random holdout measures performance on sampled hours from the same year of observations. Predictions are evaluated in the notebook.

## Companion regression analysis

The notebook also contains Anthony Farkouh's used-car price study. It uses linear regression to compare outlier filtering and features for vehicle age and kilometres driven per year. The saved final test output reports an R2 of 0.5249.
