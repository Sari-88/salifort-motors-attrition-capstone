# Salifort Motors: predicting employee attrition

A classification study on HR data: which employees are likely to leave, and what pushes them out.

## The question

Salifort Motors' HR team collected data on its employees but did not know what to do with it. Two questions: what makes people leave, and can we flag who is at risk before they go? This notebook builds a model that ranks likely leavers and identifies the factors behind the decision, then turns both into retention recommendations.

## The data

`HR_capstone_dataset.csv`: 14,999 rows and 10 columns covering satisfaction level, last evaluation score, project count, average monthly hours, years at the company, work accidents, promotion in the last five years, department, salary band, and the target column `left`.

This is the public HR dataset used in the Google Advanced Data Analytics course, with Salifort Motors as the fictional client. It is not real company data.

## Approach

Worked through the PACE framework (Plan, Analyse, Construct, Execute).

- **Cleaning**: checked for missing values (none), removed 3,008 duplicate rows, leaving 11,991, and inspected tenure for outliers with the IQR rule. The target is imbalanced: 10,000 stayed (83.4%), 1,991 left (16.6%).
- **Exploratory analysis**: boxplots of satisfaction, evaluation, hours and project count against leaving, plus a correlation heatmap of the numeric columns.
- **Preparation**: salary treated as ordinal (low, medium, high), department one-hot encoded, 80/20 train/test split.
- **Models**: logistic regression and random forest, both with `class_weight='balanced'` because leavers are the minority class and missing them is the expensive error.

## Results

| Model | Accuracy | Recall | F1 |
| --- | --- | --- | --- |
| Logistic regression | 78.37% | 83.79% | 56.42% |
| Random forest | 97.83% | 88.78% | 93.19% |

Recall is the metric that matters here: a false negative is an employee who leaves when the model said they would stay. The random forest was stronger on every metric and is the model the recommendations rest on.

## What drives attrition

Feature importance from the random forest:

| Feature | Importance |
| --- | --- |
| Satisfaction level | 0.278 |
| Years at the company | 0.256 |
| Number of projects | 0.150 |
| Average monthly hours | 0.146 |
| Last evaluation score | 0.129 |

Read with the exploratory charts, the pattern is low satisfaction, stagnation in the middle years of tenure, and workload at both extremes: too few projects and too many.

## Recommendations

- Cap project loads at four to five at a time; both very low and very high loads sit with leavers.
- Restructure pay for the lowest bands, where satisfaction alone did not keep people.
- Run retention conversations at the three-to-five year mark, where the tenure risk concentrates.
- Next step: use the model to flag at-risk employees for HR follow-up, and run qualitative surveys in sales, technical and support to find the local causes behind the numbers.

## An honest caveat on that 97.83%

That accuracy is high for an attrition problem, and satisfaction alone carries 28% of the model's weight. Satisfaction is often recorded close to the moment someone leaves, which makes it close to a leak of the answer the model is trying to predict. The right way to read this work: the model ranks risk well and the drivers are credible, but it is not near-perfect prediction. A production version would need a satisfaction measure captured well before any exit, and validation on a fresh period.

## Tools

Python 3, pandas, numpy, scikit-learn (LogisticRegression, RandomForestClassifier, train/test split, classification metrics), matplotlib, seaborn. The notebook is saved with all outputs and charts.

## About this project

This is the capstone for the Google Advanced Data Analytics Professional Certificate (completed June 2026), not client work. The dataset is public.

Sari Humadi
