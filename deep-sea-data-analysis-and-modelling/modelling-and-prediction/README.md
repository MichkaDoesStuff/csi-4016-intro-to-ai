# Deep-Sea Modelling and Prediction

I compared four classifiers to predict whether an autonomous underwater vehicle would return before completing its planned survey. A tuned random forest had the highest cross-validation F1 and achieved **0.7065 F1 on the held-out test set**. I then refit it on all labelled missions and generated predictions for 2,124 missions whose outcomes were hidden.

- Model comparison, tuning, test results, and prediction plots. [Modelling and prediction report](deep-sea-modelling-and-prediction.ipynb)
- Predicted classes and interruption probabilities for the hidden missions. [Hidden mission predictions](asrc_missions_hidden_predictions.csv)

## How I trained and evaluated the models

1. **Set aside a test set.** I loaded the supplied complete and cleaned datasets, each with 6,371 labelled missions. I split the complete data into 80% for model development and 20% for testing. Stratification kept the proportion of interrupted missions similar across the two groups.
2. **Preprocessed within each pipeline.** I scaled numeric measurements, one-hot encoded nominal and binary fields, and encoded maintenance grade in order from poor to excellent. Fitting preprocessing inside each cross-validation fold kept validation rows out of those calculations.
3. **Compared and tuned four models.** I evaluated logistic regression, a decision tree, k-nearest neighbours, and a random forest on the same five stratified folds. The always-interrupted baseline scored 0.492 F1. Grid search selected a random forest with 300 trees, unrestricted depth, and one sample per leaf. Its mean cross-validation F1 rose from 0.6990 to 0.7115.
4. **Tested the selected model.** On the held-out complete data, the forest achieved 0.8100 precision, 0.6265 recall, 0.7065 F1, and 0.8797 ROC AUC. It missed 155 actual interruptions and raised 61 false alarms. Those counts show the trade-off that the F1 score alone leaves out.
5. **Checked how the pipeline handled missing values.** I reused the same development rows and folds, filling missing numeric values with the median and missing categories with the most frequent value inside each fold. The imputed pipeline averaged 0.011 higher F1 in the notebook's comparison. The complete-data comparison used the default forest, and the imputed pipeline also changed categorical encoding, so the difference reflects the pipelines as a whole.

## Hidden prediction CSV

After evaluation, I refit the selected complete-data pipeline on all 6,371 labelled missions. The export has one row per hidden mission in the original input order.

| Column | Meaning |
| --- | --- |
| `mission_id` | Unique ID from the hidden mission data |
| `predicted_class` | `1` for a predicted interruption and `0` otherwise |
| `predicted_probability` | Model estimate for class `1`, saved without rounding |

I checked that the IDs were unique and in the original order, probabilities were between 0 and 1, and class `1` was assigned only when the probability exceeded 0.5. In a fresh notebook session, run the prediction export cell in section 2.7.3 before the checks in section 2.7.2 that use its output.

## Overall mission interruption probabilities

| Predicted outcome | Missions | Share of predictions |
| --- | ---: | ---: |
| Survey completed (class `0`) | 1,598 | 75.24% |
| Survey interrupted (class `1`) | 526 | 24.76% |

The mean predicted interruption probability was **31.69%**, and the median was **21.67%**. Individual estimates ranged from **0% to 97.67%**, with most below the 50% decision threshold. The class shares count predictions after applying that threshold. With the true hidden outcomes unavailable, test performance comes from the separate labelled holdout.
