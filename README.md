# Financial Fraud Detection with Spark

End-to-end distributed machine learning pipeline for detecting fraudulent financial transactions using the PaySim dataset (6.3M+ rows). The project builds a Spark-based ETL and feature engineering workflow, trains two classification models, and produces evaluation plots and metrics.

## Highlights

- Distributed data processing with Hadoop + Spark and Hive integration
- Feature engineering for categorical and numeric transaction signals
- Two trained models: Random Forest and Gradient Boosted Trees
- Persisted models and generated evaluation plots/metrics

## Project Structure

- [project.ipynb](project.ipynb) - Main notebook with the full pipeline
- [ProjectReport.tex](ProjectReport.tex) - Full project report (LaTeX source)
- [dataset/](dataset/) - PaySim CSV dataset
- [models/](models/) - Saved Spark ML models and pipelines
- [output/](output/) - Generated plots and metrics

## Dataset

- PaySim synthetic financial dataset
- 6,362,620 transactions, 11 features
- Extreme class imbalance (about 99.87% normal vs 0.13% fraud)

Source: https://www.kaggle.com/datasets/ealaxi/paysim1

## Requirements

This notebook was built for a Linux-based Spark cluster environment:

- Java 8
- Hadoop 2.6.5
- Spark 2.4.8 (Hadoop 2.6 build)
- Hive 1.2.2
- Python 3.7 with:
  - pyspark, findspark, pandas, numpy
  - matplotlib, seaborn, scikit-learn

## How to Run

1) Place the PaySim CSV in [dataset/](dataset/) as:
   - `PS_20174392719_1491204439457_log.csv`
2) Update the path configuration in [project.ipynb](project.ipynb) (Cell 2):
   - `HOME_DIR` and `PROJECT_DIR`
   - `HDFS_BASE_PATH` and derived HDFS paths
3) Start Spark with Hive support and run the notebook top to bottom.
4) Outputs are written to:
   - Plots: [output/plots/](output/plots/)
   - Metrics: [output/metrics/](output/metrics/)
   - Models: [models/](models/)

## Outputs

- Model summary and evaluation artifacts in [output/metrics/](output/metrics/)
- Visualizations in [output/plots/](output/plots/)
- Saved ML pipelines in [models/](models/)

## Notes

- The notebook assumes HDFS paths and Spark/Hive integration.
- If running locally or on Windows, adjust the path configuration and Spark setup accordingly.

## Report

For methodology details, results, and figures, see [ProjectReport.tex](ProjectReport.tex).