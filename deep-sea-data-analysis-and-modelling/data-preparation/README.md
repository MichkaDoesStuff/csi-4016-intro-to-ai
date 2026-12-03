# Deep-Sea Data Preparation

I cleaned and explored 6,371 synthetic missions from the Abyssal Survey and Robotics Centre (ASRC), a fictional operator of autonomous underwater vehicles. The report shows how I checked the raw records and prepared a dataset with one row per mission.

- Data audit, cleaning decisions, and plots. [Data preparation report](deep-sea-data-preparation.ipynb)
- Cleaned records with their observed outcomes. [Cleaned mission data](asrc_missions_cleaned.csv)

## Data and goal

The predictors describe conditions known before the main survey, such as planned depth, water temperature, and battery health. The outcome, `mission_interrupted`, is `1` if the vehicle returned before finishing the survey and `0` otherwise.

## How I prepared and explored the data

1. **Audited the raw records.** I loaded the CSV from GitHub and checked its shape, sample rows, data types, and distinct values. The audit showed that several measurement columns were read as text and that small formatting differences split some categories.
2. **Standardized missing values and labels.** I converted measurement columns to numeric types and treated blanks, `NA`, `?`, and failed conversions as missing. I standardized capitalization, spaces, and separators so labels such as `heavy duty` and `heavy-duty` counted as the same vehicle class.
3. **Checked measurement validity.** I marked six battery-health readings outside 0–100%, six planned depths above 10,000 m, and six negative current speeds as missing. I kept every mission and left those measurements unfilled.
4. **Examined distributions and relationships.** Planned depth was right-skewed, with a median of 1,640 m, while sonar noise was roughly symmetric around a median of 72.2 dB. A joint plot showed that battery health tended to be lower as the number of missions since service increased.
5. **Selected columns and checked the export.** I used a metre-to-foot conversion to check that the two depth columns represented the same measurement, then kept depth in metres. I dropped the unique mission ID because it only identified individual records. I reloaded the exported CSV and checked its shape, column order, deployment-batch sequence, and numeric summaries.

## Cleaned dataset

`asrc_missions_cleaned.csv` has **6,371 rows and 15 columns**. It keeps the original row order and places `mission_interrupted` after the 14 predictors. The file contains 832 blank predictor cells across eight columns, with water temperature accounting for the most (169). All outcome labels are present.
