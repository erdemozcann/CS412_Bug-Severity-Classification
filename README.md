# Bug Severity Classification with Machine Learning

This project was developed for the CS412 Machine Learning course at Sabancı University. The goal of the project is to classify software bug reports into severity levels based on their textual summaries.

## Project Overview

Bug reports are important for software maintenance because they help development teams identify, prioritize, and fix issues. In this project, we built machine learning models to automatically predict the severity level of Mozilla Firefox bug reports using only their written summaries.

The task was treated as a multi-class text classification problem. Each bug report was assigned to one of the severity classes such as enhancement, minor, normal, major, blocker, or critical.

## Methods Used

The project includes several machine learning and NLP approaches:

- Text preprocessing
- Tokenization
- Stopword removal
- Lemmatization and stemming
- Sentence-BERT embeddings
- XGBoost
- Random Forest
- Support Vector Machine
- Ensemble learning with hard voting
- Hyperparameter tuning
- Model evaluation using public and private Kaggle scores

## Results

Several models were tested during the project. XGBoost achieved a strong public score but showed signs of overfitting on the private leaderboard. The ensemble model produced more balanced results, achieving consistent public and private scores.

## Files

- `project_code.ipynb`: Jupyter notebook containing the implementation
- `project_report.pdf`: Final project report
- `project_description.pdf`: Original course project description

## Technologies

- Python
- scikit-learn
- XGBoost
- Sentence-BERT
- NLTK
- Pandas
- NumPy
- Jupyter Notebook

## Key Learnings

This project provided hands-on experience in text classification, feature extraction, model selection, hyperparameter tuning, ensemble learning, and evaluating model generalization in a Kaggle-style competition environment.
