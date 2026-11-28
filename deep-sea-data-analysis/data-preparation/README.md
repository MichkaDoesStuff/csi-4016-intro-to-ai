# Deep-Sea Data Preparation

I cleaned and explored 6,371 synthetic missions from the Abyssal Survey and Robotics Centre (ASRC), a fictional operator of autonomous underwater vehicles. About one in three missions ended early. The report explains how I checked the data, decided which values and columns to keep, and measured the interruption rate.

- The notebook contains the code, cleaning decisions, and plots. [Data preparation report](deep-sea-data-preparation.ipynb)
- The export contains one row per mission with its observed outcome. [Cleaned mission data](asrc_missions_cleaned.csv)

## Data and goal

The predictors describe conditions known before the main survey, such as planned depth, water temperature, and battery health. The outcome, `mission_interrupted`, is `1` if the vehicle returned before finishing its planned survey and `0` if it completed the survey. I wanted to prepare these records for analysis and see how often each outcome occurred.

## How I prepared and explored the data

1. **Audited the raw records.** I loaded the CSV from GitHub and checked its shape, sample rows, data types, and distinct values. The audit showed that several measurement columns were read as text and that small formatting differences split some categories.
2. **Standardized missing values and labels.** I converted measurement columns to numeric types and treated blanks, `NA`, `?`, and failed conversions as missing. I also standardized capitalization, spaces, and separators in category labels so that, for example, `heavy duty` and `heavy-duty` counted as the same vehicle class.
3. **Checked measurement validity.** I marked six battery-health readings outside 0–100%, six planned depths above 10,000 m, and six negative current speeds as missing. I kept every mission and left those cells blank so the export would preserve which measurements were unavailable.
4. **Examined distributions and relationships.** Planned depth was right-skewed, with a median of 1,640 m, while sonar noise was roughly symmetric around a median of 72.2 dB. The joint plot showed that battery health tended to be lower as the number of missions since service increased.
5. **Selected columns and checked the export.** I compared the two depth columns using a metre-to-foot conversion and kept the measurement in metres. I dropped the unique mission ID because it only identified individual records. After exporting, I reloaded the CSV and checked its shape, column order, deployment-batch sequence, and numeric summaries.

## Cleaned dataset

`asrc_missions_cleaned.csv` has **6,371 rows and 15 columns**. It keeps the original row order and places `mission_interrupted` after the 14 predictors. The file contains 832 blank predictor cells across eight columns, with water temperature accounting for the most (169). All outcome labels are present.

## Overall mission interruption probabilities

I divided each outcome count by the total number of missions.

| Outcome | `mission_interrupted` | Missions | Observed probability |
| --- | ---: | ---: | ---: |
| Completed the survey | 0 | 4,295 | 67.41% |
| Returned early | 1 | 2,076 | 32.59% |

## Conclusion

The cleaned dataset preserves every mission and keeps missing measurements visible. Completed surveys outnumbered interrupted surveys by about two to one, so a model evaluated on these data would need to be judged against that class balance.
