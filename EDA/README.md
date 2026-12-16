# Predicting Customer Dissatisfaction in E-Commerce

**Author:** Satya Yella

## Executive summary

This capstone investigates whether information available when an e-commerce order is approved can help predict whether the customer will later submit a negative review. Exploratory analysis of the Olist Brazilian e-commerce dataset found that longer estimated delivery windows and some product categories were associated with higher negative-review rates. A logistic-regression model provided a transparent initial baseline but showed only modest predictive performance, leaving clear opportunities for improvement in the final project.

## Rationale

Negative customer experiences can lead to lost customers, support costs, poor public reviews, and damage to an e-commerce company's reputation. If high-risk orders can be identified before delivery, business teams could prioritize communication, monitor fulfillment, or investigate seller and product issues. The goal is not only to predict dissatisfaction but also to provide understandable evidence that nontechnical teams can act on.

## Research Question

Can information available when an e-commerce order is approved help predict whether the customer will later leave a negative review?

A review score of 1 or 2 is classified as negative.

## Data Sources

The project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). It contains approximately 100,000 anonymized orders and includes:

- Order and purchase timestamps
- Product category, price, size, and weight
- Freight charges
- Customer and seller locations
- Payment type and installments
- Estimated delivery dates
- Customer review scores

The notebook downloads the public dataset automatically. Review text, actual delivery dates, and final order status are excluded from the model because they are not known when an order is approved.

## Methodology

The analysis:

1. Examines missing values, duplicates, and numeric outliers.
2. Combines the source tables into one order-level dataset.
3. Engineers features such as estimated delivery days, freight-to-product-value ratio, order size, purchase time, and whether the customer and seller are in the same state.
4. Uses concise visualizations to study review scores, delivery estimates, freight burden, product categories, and numeric correlations.
5. Uses the earliest 80% of orders for training and the newest 20% for testing.
6. Compares logistic regression with a dummy majority-class baseline.

Precision-recall AUC is the primary evaluation metric because negative reviews are the minority class. Precision, recall, F1 score, ROC-AUC, accuracy, and the confusion matrix are also reported.

## Results

The cleaned order-level dataset contains **97,917 orders**, and approximately **14.2%** received a negative review.

Key exploratory findings:

- Orders estimated within 15 days had a negative-review rate of approximately **10.9%**.
- Orders estimated in 31-60 days had a rate of approximately **15.9%**.
- Orders estimated above 60 days had a higher rate, but this was a small group.
- Office furniture had the highest negative-review rate among product categories with at least 500 orders.
- Freight burden showed only a small relationship with negative reviews by itself.
- Large order and freight values were retained because they appeared to be valid purchases; charts were limited to the 99th percentile for readability.

Baseline results on the time-based test set:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Dummy majority baseline | 0.894 | 0.000 | 0.000 | 0.000 | 0.500 | 0.106 |
| Logistic regression | 0.780 | 0.168 | 0.272 | 0.208 | 0.585 | 0.172 |

The dummy model appears accurate only because it predicts every order as non-negative. Logistic regression improves precision-recall AUC and detects some dissatisfied customers, but the result is modest and is not ready for deployment. It provides a clear benchmark for evaluating stronger models in Module 24.

## Next steps

- Compare decision trees, random forests, and gradient boosting with logistic regression.
- Tune the classification threshold using the business cost of missed dissatisfied customers and false alerts.
- Add historical seller-performance features without using future information.
- Validate the final model across multiple time periods and product categories.

## Outline of project

- [Initial EDA and baseline model](notebooks/01_eda_and_baseline.ipynb)

## Contact and Further Information

For questions about this analysis, contact the project author through the repository where this project is published.
