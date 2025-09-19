***Fraud Detection Prediction App***

***Overview***
This project is a machine learning-powered application that predicts whether a financial transaction is fraudulent or not. The application is built with Streamlit, providing a user-friendly interface to input transaction details and receive an instant prediction. The core of the application is a pre-trained machine learning model saved as a .pkl file.

***Dataset***
The model used in this project was trained on a large-scale financial transaction dataset sourced from Kaggle. The dataset contains a variety of transaction features, including type, amount, and account balances before and after the transaction.

Dataset Link: https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download

***File Structure***
The project directory contains the following files:

AIML Dataset.csv: The raw dataset used for training the model.

analysis_model.ipynb: A Jupyter Notebook containing the data analysis and model training steps.

fraud_detection.py: The Python script for the Streamlit web application.

fraud_detection_pipleine.pkl: The pre-trained machine learning model and its associated data processing pipeline, saved using joblib.

.gitignore: A file that specifies intentionally untracked files that Git should ignore.

Running the Application
To run the application, ensure you have the required libraries installed. It is recommended to use a virtual environment.

Install the necessary libraries:

pip install streamlit pandas joblib

Run the Streamlit application from your terminal:

streamlit run fraud_detection.py

The application will open in your default web browser. You can enter transaction details into the form and click the "Predict" button to see the model's prediction.

Model Details
The model takes the following features as input to make a prediction:

type: The type of transaction (e.g., 'PAYMENT', 'TRANSFER').

amount: The transaction amount.

oldbalanceOrg: The sender's old balance.

newbalanceOrig: The sender's new balance.

oldbalanceDest: The receiver's old balance.

newbalanceDest: The receiver's new balance.

The output prediction is a binary value:

1 indicates a fraudulent transaction.

0 indicates a non-fraudulent transaction.