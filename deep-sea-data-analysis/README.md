# Deep-Sea Data Analysis

This two-part report follows synthetic missions from the fictional Abyssal Survey and Robotics Centre (ASRC) through data preparation and mission interruption prediction. The goal is to understand the mission records, then estimate whether an autonomous underwater vehicle will return before completing its planned survey.

## Workflow

1. **Prepare and explore the mission records.** Audit the raw data, standardize category labels, flag invalid measurements, and export the cleaned records. [Data preparation overview](data-preparation/README.md) · [Notebook](data-preparation/deep-sea-data-preparation.ipynb) · [Cleaned mission data](data-preparation/asrc_missions_cleaned.csv)
2. **Train and evaluate models, then score hidden missions.** Compare classifiers using the supplied labelled datasets, test the selected pipeline on held-out data, and refit it on all labelled missions to export interruption probabilities. [Modelling and prediction overview](modelling-and-prediction/README.md) · [Notebook](modelling-and-prediction/deep-sea-modelling-and-prediction.ipynb) · [Hidden mission predictions](modelling-and-prediction/asrc_missions_hidden_predictions.csv)

The workflow is conceptual. The preparation notebook writes the local cleaned CSV, and the modelling notebook loads its own supplied complete, cleaned, and hidden inputs from GitHub.
