# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

ML capstone: predict whether an Olist (Brazilian e-commerce) order will receive a **negative review (score 1 or 2)** using only information available **at order approval**. `EDA/README.md` is the project write-up (executive summary, results table, next steps); keep its numbers in sync with the notebook outputs when results change.

The current work is a single notebook, `EDA/notebooks/01_eda_and_baseline.ipynb` (EDA + logistic-regression baseline). The final project (README "Next steps") will add tree/boosting models, threshold tuning, historical seller-performance features, and validation across time periods and categories, compared against this baseline.

## Running

There is no package, build system, or test suite. Dependencies (pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter) are in `requirements.txt`.

```bash
pip install -r requirements.txt

# Run the notebook headlessly and save outputs in place
jupyter nbconvert --to notebook --execute --inplace EDA/notebooks/01_eda_and_baseline.ipynb
```

On first run, the notebook downloads the Kaggle Olist zip into `data/raw/` **relative to the kernel's working directory** (usually `EDA/notebooks/`, so `EDA/notebooks/data/raw/`) and skips the download when `olist_orders_dataset.csv` is already there. Don't commit the raw data.

## Notebook pipeline (things that span many cells)

- **One row per order.** Items, products, sellers, and payments are aggregated to order level (`item_features`, `payment_features`). When an order has several reviews, only the latest is kept (`latest_reviews`). Then everything is joined into `analysis_df`. The items and reviews joins are inner joins, so orders without items or reviews are dropped (about 97.9k orders remain, about 14.2% negative).
- **No leakage.** Do not use actual delivery dates, order status, review text, or review timestamps as features, because they're only known after approval. New features, such as seller history, must be computed only from orders that came *before* each order.
- **Time-based split.** `analysis_df` is sorted by `order_purchase_timestamp`, the earliest 80% is used for training and the newest 20% for testing. Don't replace this with a random split.
- **Modeling.** One `ColumnTransformer` handles preprocessing. Numeric columns get median imputation and scaling. Categorical columns get most-frequent imputation and `OneHotEncoder(handle_unknown="ignore", min_frequency=25)`. Both models are wrapped in a `Pipeline` together with that preprocessor. To add a model, add an entry to the `models` dict, and it gets the same fit/metrics loop. Feature lists are `model_features`, `categorical_features`, and `numeric_features` (derived automatically).
- **Evaluation.** PR-AUC (`average_precision_score`) is the primary metric because the classes are imbalanced. Accuracy, precision, recall, F1, ROC-AUC, and the confusion matrix are also reported. The dummy (prior) classifier is the floor. `RANDOM_STATE = 42`.
- Outliers are kept as valid purchases. Charts are only clipped at the 99th percentile for readability.
