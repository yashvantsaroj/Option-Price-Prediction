# Prediction of NIFTY 50 Option Prices Using Machine Learning and Deep Learning Techniques

## Overview

This project focuses on predicting NIFTY 50 option prices using Machine Learning and Deep Learning techniques. Traditional pricing models such as the Black-Scholes model often fail to capture real-world market volatility and sequential price behavior. To address this limitation, multiple ML and DL models were implemented and compared.

The project evaluates:
- Black-Scholes Model
- Random Forest
- XGBoost
- Artificial Neural Network (ANN)
- Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)

Among all models, LSTM achieved the best prediction accuracy for option price forecasting.

---

## Objectives

- Predict NIFTY 50 option prices using AI-based models
- Compare ML/DL models with the Black-Scholes baseline
- Analyze sequential market behavior and volatility patterns
- Improve prediction accuracy for financial forecasting and risk management

---

## Dataset

Historical NIFTY 50 option chain data was collected from the NSE India website.

### Features Used
- Underlying Price
- Strike Price
- Implied Volatility (IV)
- Open Interest
- Trading Volume
- Time-to-Expiry
- Moneyness

---

## Data Preprocessing

- Removed missing and inconsistent values
- Applied Min-Max Scaling
- Created train-test split (80:20)
- Generated sequential inputs for RNN and LSTM models

---

## Machine Learning Models

### Random Forest
- Ensemble learning using multiple decision trees
- Captures nonlinear financial relationships
- Reduces overfitting using bagging

### XGBoost
- Gradient boosting framework
- Performs intelligent error correction
- Highly efficient for structured financial datasets

---

## Deep Learning Models

### ANN (Artificial Neural Network)
- Learns nonlinear mappings using dense hidden layers

### RNN (Recurrent Neural Network)
- Captures sequential dependencies in market data

### LSTM (Long Short-Term Memory)
- Handles long-term dependencies effectively
- Uses Forget, Input, and Output gates
- Best-performing model in this project

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- XGBoost
- Matplotlib
- Google Colab

---

## Performance Comparison

| Model | MAE | RMSE | R² Score |
|------|------|------|------|
| Black-Scholes | 36.96 | 68.97 | 0.9938 |
| Random Forest | 18.13 | 32.04 | 0.9987 |
| XGBoost | 13.88 | 34.71 | 0.9984 |
| ANN | 19.30 | 32.56 | 0.9986 |
| RNN | 11.95 | 20.77 | 0.99951 |
| LSTM | 10.83 | 19.04 | 0.99959 |

---

## Key Results

- Deep Learning models outperformed traditional Black-Scholes pricing
- LSTM achieved the highest prediction accuracy
- Sequential learning improved volatility pattern understanding
- AI-based models handled dynamic market conditions more effectively

---

## Future Improvements

- Transformer-based financial forecasting
- Real-time prediction using live NSE APIs
- Sentiment analysis using financial news and social media
- Automated trading support systems

---

## Author

Yashvant Saroj  
B.Tech in Artificial Intelligence and Data Science  
Indian Institute of Technology (IIT) Patna

---
