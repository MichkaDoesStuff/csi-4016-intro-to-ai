# Deep-Sea Data Analysis

This project uses synthetic missions from the fictional Abyssal Survey and Robotics Centre (ASRC) to study whether an autonomous underwater vehicle will return before completing its planned survey.

## Workflow

1. [Prepare and explore the mission records](data-preparation/README.md). Audit the raw data, standardize category labels, flag invalid measurements, and export the cleaned records.
2. [Model mission interruptions](modelling-and-prediction/README.md). Compare classical classifiers, test the selected random forest on held-out data, and refit it on all labelled missions to generate interruption probabilities.

The preparation notebook exports a cleaned CSV. The modelling notebook uses the supplied modelling datasets and exports a predictions CSV.
