# Deep-Sea Neural Networks

I used TensorFlow and Keras to study how network depth, early stopping, activation functions, batch size, and regularization affect mission interruption predictions. The final network achieved **0.7503 F1 on the held-out test set**. I then trained it on all labelled missions and generated predictions for 2,124 missions whose outcomes were hidden.

- Training experiments, learning curves, model selection, and evaluation. [Neural-network report](deep-sea-neural-networks.ipynb)
- Predicted classes and interruption probabilities for the hidden missions. [Hidden mission predictions](asrc_missions_hidden_predictions.csv)

## How I trained and evaluated the networks

1. **Prepared the inputs.** I split 6,371 labelled missions into 4,076 training rows, 1,020 validation rows, and 1,275 reserved test rows. I fitted the preprocessor on the training split for the experiments. It scaled numeric features, one-hot encoded unordered categories, kept maintenance grades in order, and passed the binary firmware flag through. Each mission became a numeric row with 17 features.
2. **Established a baseline and compared depth.** A sigmoid output with no hidden layer gave a logistic regression equivalent. Adding an eight-unit ReLU layer raised validation F1 from 0.6252 to 0.7218. I then compared one, two, and three hidden layers at roughly the same parameter count. The two-layer model had the lowest validation loss, while the one-layer model had the highest F1 among those three.
3. **Diagnosed training behaviour.** Early stopping cut the three-layer ReLU run from 150 to 22 epochs and restored the same checkpoint as the full run. In a separate comparison, `tanh` produced a lower validation loss than ReLU. I also compared batch sizes 16, 64, and 256 by epoch and by optimizer updates, since smaller batches make more updates per pass through the training data.
4. **Compared regularization and locked the final model.** I tested L2 penalties and dropout separately and together. I selected three 64-unit ReLU layers with L2 at 0.0001 and dropout at 0.50 after each hidden layer. The original validation run reached 0.3810 loss and 0.7556 F1 at epoch 82. I kept that training duration for the final model. A later run reached a similar validation loss at epoch 134, illustrating how the best checkpoint can vary even with a fixed seed.

## Held-out test results

I fitted a fresh preprocessor and trained the locked network for 82 epochs on all 5,096 development rows. The table uses the saved evaluation output in section 2.8 of the notebook. Some figures in the written discussion differ from that output.

| Metric | Neural network | Saved random forest baseline |
| --- | ---: | ---: |
| Precision | 0.8413 | 0.8100 |
| Recall | 0.6771 | 0.6265 |
| F1 | 0.7503 | 0.7065 |
| ROC AUC | 0.8861 | 0.8797 |

The neural network gained 4.38 percentage points in F1 on the shared test split. It identified 281 of 415 interruptions, missed 134, and flagged 53 completed surveys as interruptions.

## Hidden prediction CSV

After testing, I fitted a fresh preprocessor and trained a new copy of the locked network on all 6,371 labelled missions. The export contains one row per hidden mission in the original input order.

| Column | Meaning |
| --- | --- |
| `mission_id` | Unique ID from the hidden mission data |
| `predicted_class` | `1` when the predicted interruption probability exceeds 0.5, and `0` otherwise |
| `predicted_probability` | Model estimate for class `1`, saved without rounding |

The notebook validator checked the column names and order, row count, unique IDs, original input order, probability bounds, and agreement between probabilities and predicted classes.

## Overall mission interruption probabilities

| Predicted outcome | Missions | Share of predictions |
| --- | ---: | ---: |
| Survey completed (class `0`) | 1,519 | 71.52% |
| Survey interrupted (class `1`) | 605 | 28.48% |

The mean predicted interruption probability was **33.47%** and the median was **15.21%**. The estimates ranged from **1.77% to 99.9975%**. The table gives the share of missions assigned to each class after applying the threshold. The hidden outcomes were unavailable, so performance was measured on the labelled holdout.
