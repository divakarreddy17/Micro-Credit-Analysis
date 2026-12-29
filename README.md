# Micro Credit Analysis

I compared five models on 209,593 mobile credit records to see how well they identified the less common repayment outcome.

![Aggregate project results](figures/results.svg)

## What accuracy misses

The less common outcome accounts for 26,162 of 209,593 records (12.5%). In the saved 80/20 split, logistic regression missed all 5,297 label-0 cases despite about 87% accuracy. The decision tree recovered 2,967 of them. Random forest recovered 2,773 and achieved higher overall accuracy.

| Classifier | Correct label-0 predictions | Label-0 recall |
|---|---:|---:|
| Logistic regression | 0 | 0.0% |
| Decision tree | 2,967 | 56.0% |
| K-nearest neighbors | 938 | 17.7% |
| Random forest | 2,773 | 52.4% |

The notebook also fits a dense neural network. Its saved evaluation reports accuracy only, so it is omitted from the recall comparison.

## Reproduce locally

Open [the Python notebook](notebooks/micro_credit.ipynb). Use an authorized copy of the original CSV at `data/Data file.csv`, including its initial index column, binary label, mobile usage, recharge and borrowing features. In an isolated Python 3.11 environment run `python -m pip install -r requirements.txt` and `python -m jupyterlab` from the repository root.

## Interpretation

The original analysis transforms features before splitting and includes identifier-like columns. Treat the results as an exploratory exercise. Before any operational use, remove identifiers, fit preprocessing on training folds, split by subscriber and time, and evaluate errors across relevant groups. No lending decisions are supported by this demonstration.

## Data handling

Figures and summaries reflect the original recorded analysis. This repository contains source code and aggregate results only. Raw records and saved execution outputs are excluded. Run privately and review generated files before sharing.
