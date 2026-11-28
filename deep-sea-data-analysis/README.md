# Deep-Sea Data Analysis

This three-part report follows synthetic missions from the fictional Abyssal Survey and Robotics Centre (ASRC) through data preparation, classical modelling, and neural-network experiments. The goal is to understand the mission records, then estimate whether an autonomous underwater vehicle will return before completing its planned survey.

## Workflow

1. **Prepare and explore the mission records.** Audit the raw data, standardize category labels, flag invalid measurements, and export the cleaned records. [Data preparation overview](data-preparation/README.md) · [Notebook](data-preparation/deep-sea-data-preparation.ipynb) · [Cleaned mission data](data-preparation/asrc_missions_cleaned.csv)
2. **Establish a classical modelling baseline.** Compare classifiers using the supplied labelled datasets, test the selected random forest on held-out data, and refit it on all labelled missions to generate interruption probabilities. [Modelling and prediction overview](modelling-and-prediction/README.md) · [Notebook](modelling-and-prediction/deep-sea-modelling-and-prediction.ipynb) · [Random forest predictions](modelling-and-prediction/asrc_missions_hidden_predictions.csv)
3. **Train and diagnose neural networks.** Compare architectures and training choices, evaluate the selected network on the same held-out split, and compare it with the saved random forest results. Refit the network on all labelled missions to generate a second set of hidden predictions. [Neural-network overview](neural-networks/README.md) · [Notebook](neural-networks/deep-sea-neural-networks.ipynb) · [Neural-network predictions](neural-networks/asrc_missions_hidden_predictions.csv)

The preparation notebook writes a local cleaned CSV. The two modelling notebooks use the supplied modelling datasets and each writes its own predictions CSV.
