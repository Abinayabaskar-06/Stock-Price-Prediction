# Stock-Price-Prediction
Stock-Price-Prediction
# 📈 Stock Price Prediction using Linear Regression

This project predicts future stock prices based on historical closing prices using a **Linear Regression** model. It is a beginner-friendly machine learning project that demonstrates time series forecasting without requiring deep learning libraries like TensorFlow.

## 🎯 Objective

To forecast the next day's closing price of a stock using the past 60 days of closing prices. The model is trained on historical data from **Apple Inc. (AAPL)**.

## 📊 Dataset

- **Source:** Yahoo Finance (`yfinance` library)
- **Ticker:** AAPL (Apple Inc.)
- **Date Range:** January 1, 2020 – January 1, 2025
- **Feature Used:** Closing Price (`Close`)

## 🛠️ Technologies & Libraries

- Python 3.11
- pandas – data manipulation
- numpy – numerical operations
- matplotlib – visualization
- scikit-learn – scaling, Linear Regression, evaluation
- yfinance – downloading stock data

## 🧠 Methodology

1. **Data Collection** – Download historical stock data using `yfinance`.
2. **Preprocessing** – Scale prices to [0,1] range using `MinMaxScaler`.
3. **Sequence Creation** – Create input sequences of 60 consecutive days to predict the 61st day's price.
4. **Train-Test Split** – 80% training, 20% testing (without shuffling to preserve time order).
5. **Model Training** – Train a Linear Regression model on the training sequences.
6. **Prediction** – Predict prices on the test set and inverse transform to original scale.
7. **Evaluation** – Compute Root Mean Square Error (RMSE).
8. **Visualization** – Plot actual vs predicted prices.

## 📈 Results

- **RMSE (Root Mean Square Error):** `$3.01`
- The predicted prices closely follow the actual trend, though minor lags occur during sudden price changes.

![Prediction Plot](output.png)

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/baranisri-06/Stock_price_pro.git
