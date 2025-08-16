# 📈 Bitcoin Price Forecasting with Time Series Models  

This project presents a **comparative analysis of classical statistical models and deep learning** for forecasting the **daily closing price of Bitcoin (BTC)**.  

We implement and compare:  
- **ARIMA** (AutoRegressive Integrated Moving Average)  
- **SARIMA** (Seasonal ARIMA)  
- **Holt-Winters** Exponential Smoothing  
- **Facebook Prophet**  
- **LSTM Neural Networks**  

---

## 🔍 Project Overview  

- **Dataset**: *Top 10 Cryptocurrencies (03-2025)*  
- **Target**: Bitcoin closing price prediction  
- **Preprocessing**:  
  - Date conversion & sorting  
  - Daily frequency enforced  
  - Missing values forward-filled  
  - Train-test split (80% / 20%)  
- **Evaluation Metric**: RMSE (Root Mean Squared Error)  

---

## 🛠 Workflow  

```mermaid
graph TD;
    A[Load BTC Data] --> B[Preprocess Data];
    B --> C[Train-Test Split];
    C --> D[Train Models: ARIMA, SARIMA, Holt-Winters, Prophet, LSTM];
    D --> E[Predictions];
    E --> F[Evaluate with RMSE];
    F --> G[Compare Models];
```
| Model        | RMSE         | Remarks                                  |
| ------------ | ------------ | ---------------------------------------- |
| ARIMA        | 38,506.10    | Captures basic trend                     |
| SARIMA       | 35,256.36    | Accounts for seasonality                 |
| Holt-Winters | 38,669.19    | Handles trend + seasonality              |
| Prophet      | 73,173.92    | Poor with high volatility                |
| **LSTM**     | **2,518.38** | ⭐ Best accuracy, learns complex patterns |


🚀 How to Run
Google Colab

Run the notebook directly: 🔗 Colab Link

Steps:

Upload Top10_Cryptocurrencies_03_2025.csv

Run all cells

Compare forecast outputs & RMSE

Local Setup (Jupyter/VSCode)
```
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook TSA_PROJECT.ipynb
```
