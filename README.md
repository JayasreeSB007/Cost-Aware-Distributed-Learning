
# Cost-Aware Distributed Learning and Adaptive Model Retraining

## Project Overview

This Big Data project proposes a cost-aware adaptive retraining strategy for Distributed Random Forests using Apache Spark. The objective is to jointly minimize prediction loss, computational cost, and communication overhead while avoiding unnecessary model retraining.

## Dataset

- Dataset: Credit Card Transactions Fraud Detection (Sparkov)
- Total transactions: 1,852,394
- Initial training records: 370,478
- Streaming records: 1,481,916
- Dataset: [Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection)

## Methodology

1. Distributed data preprocessing and feature engineering
2. Chronological streaming simulation
3. Class-weighted Distributed Random Forest training
4. Cost-sensitive prediction loss measurement
5. ADWIN concept drift detection
6. Computational and communication cost monitoring
7. Cost-aware adaptive retraining decision-making

## Technologies Used

- Python
- Apache Spark (PySpark 3.5.3)
- Spark MLlib
- River (ADWIN)
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## Review 1 Results

| Metric | Result |
|---|---:|
| Accuracy | 99.105% |
| Fraud Precision | 29.11% |
| Fraud Recall | 86.25% |
| Fraud F1-score | 0.4353 |
| ROC-AUC | 0.9778 |
| Average Precision | 0.7530 |
| Initial Training Time | 163.46 seconds |
| Reference CPU Consumption | 186.59 CPU-seconds |
| Reference Shuffle I/O | 104.11 MiB |
| Transactions Monitored | 100,000 |
| Retraining Triggers | 0 |
| Cumulative Normalized Cost | 2.414748 |

## Repository Structure

- Review1_CreditCard_Fraud.ipynb: Implementation notebook
- figures/: Experimental visualizations
- results/: Experimental results in CSV format
- experiment_config.json: Experimental configuration
- requirements.txt: Software dependencies

## Execution Instructions

1. Open the notebook in Google Colab.
2. Select a CPU runtime.
3. Run Cells 1–17 sequentially.
4. The dataset is downloaded automatically using KaggleHub.

## Current Status

Review 1 implementation is completed, including preliminary cost-aware retraining decision tests.

Full-stream adaptive retraining, candidate model validation, baseline comparisons, and sensitivity analysis are planned for Review 2.

## Limitations

The current experiment uses local Spark execution and simulated credit card transactions. Spark shuffle I/O is used as a proxy for communication overhead. Preliminary evaluation covers five streaming batches.
