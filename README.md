# Fake-news-detection-project
TruthGuard AI is a fake news detection system built with Python, NLP, TF-IDF, and Logistic Regression. It classifies news headlines as fake or real through an interactive Streamlit web application.
# TruthGuard AI 🛡️

TruthGuard AI is a machine learning-powered fake news detection system built using Python, NLP, and Logistic Regression. The project analyzes news headlines, preprocesses text, converts it into TF-IDF features, and predicts whether the news is likely to be fake or real.

## Features

* Fake vs Real news classification
* Text preprocessing and cleaning pipeline
* TF-IDF feature extraction
* Logistic Regression model training
* Performance evaluation with Accuracy, Precision, Recall, and F1-Score
* Confusion Matrix visualization
* Model artifact saving and loading
* Interactive Streamlit web application

## Tech Stack

* Python
* Pandas
* Scikit-learn
* NLTK
* Matplotlib
* Seaborn
* Joblib
* Streamlit

## Model Performance

The trained model achieves approximately **89% test accuracy** on the dataset, making it a strong educational demonstration of NLP-based text classification.

## How It Works

1. Load and merge fake and real news datasets.
2. Clean and preprocess news headlines.
3. Convert text into TF-IDF numerical features.
4. Train a Logistic Regression classifier.
5. Evaluate model performance.
6. Save trained artifacts for future predictions.
7. Predict whether user-provided news is fake or real through a Streamlit web interface.

## Project Structure

* Data Loading & Preprocessing
* Text Cleaning Pipeline
* TF-IDF Vectorization
* Model Training & Evaluation
* Model Persistence
* Streamlit Web Application

## Disclaimer

TruthGuard AI is designed for educational and academic purposes. It predicts based on textual patterns and does not perform real-time fact verification from internet sources.
