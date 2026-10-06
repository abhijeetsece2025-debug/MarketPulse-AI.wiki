# 📈 MarketPulse AI

## Stock Market Trend Analysis Using Bayesian Regression

> **An AI-Based Approach for Stock Market Trend Analysis, Prediction, Uncertainty Analysis and Visualization**

---

## 🚀 Live Application

**Try MarketPulse AI online:**

👉 [Open MarketPulse AI](https://marketpulse-ai-2tfo.onrender.com/)

The application can be accessed through a web browser on a **computer, Android phone, or iPhone** without installing Python or any development software.

---

## 📌 Project Overview

**MarketPulse AI** is an AI-based stock market analysis and prediction system designed to study historical stock-price data and estimate future stock-price trends using **Bayesian Regression**.

The system collects historical market data, calculates technical indicators, processes the data using Python, applies a Bayesian prediction model, and presents the results through an interactive web interface.

Unlike a simple point prediction system, the Bayesian approach also provides **prediction uncertainty**, helping users understand that a predicted stock price is an estimate rather than a guaranteed future value.

---

## 🎯 Objectives

The main objectives of MarketPulse AI are:

- 📊 Analyze historical stock-market data.
- 📈 Identify stock-price trends and patterns.
- 🧮 Calculate important technical indicators.
- 🤖 Apply Bayesian Regression for stock-price prediction.
- 📉 Analyze prediction errors using MAE, MSE and RMSE.
- 📐 Represent prediction uncertainty using Bayesian intervals.
- 📰 Provide relevant company and market news.
- 🌐 Provide an easy-to-use web-based interface.
- 📱 Make the application accessible from mobile phones and computers.

---

## ⭐ Key Features

| Feature | Description |
|---|---|
| 📊 Historical Data | Retrieves historical stock-market data using `yfinance` |
| 📈 Technical Indicators | Calculates SMA, EMA, RSI, MACD, ATR and other indicators |
| 🤖 Bayesian Regression | Uses Bayesian statistical modelling for prediction |
| 🔮 Price Prediction | Estimates future stock-price trends |
| 📐 Uncertainty Analysis | Provides uncertainty information with predictions |
| 📉 Error Analysis | Supports MAE, MSE and RMSE evaluation |
| 📊 Visualization | Displays stock prices, indicators and prediction results |
| 📰 News Analysis | Provides relevant company/market news |
| 🌐 Web Application | Accessible through a standard web browser |
| 📱 Mobile Access | Can be accessed from Android and iOS devices |

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────┐
                    │        User          │
                    │   PC / Android / iOS │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Web Interface      │
                    │    HTML / CSS / JS   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │       FastAPI        │
                    │     Backend API      │
                    └──────────┬───────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
      ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
      │ Market Data │  │ Technical   │  │    News     │
      │  yfinance   │  │ Indicators  │  │   Analysis  │
      └──────┬──────┘  └──────┬──────┘  └─────────────┘
             │                 │
             └────────┬────────┘
                      ▼
             ┌──────────────────┐
             │ Bayesian         │
             │ Regression Model │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Prediction +     │
             │ Uncertainty      │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Charts & Results │
             └──────────────────┘
```

---

## 🔄 System Workflow

The complete workflow of MarketPulse AI is organized into the following stages:

```text
┌──────────────────────────┐
│      User Input          │
│   Enter Stock Symbol     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│    Market Data           │
│  NSE / BSE via yfinance  │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   Data Preprocessing     │
│ Cleaning & Preparation   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Technical Indicators     │
│ SMA / EMA / RSI / MACD   │
│ ATR / Momentum / Volume  │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   Feature Preparation    │
│   Model Input Features   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   Bayesian Regression    │
│     Model Training       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   Price Prediction       │
│ Future Stock Trend       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Uncertainty Estimation   │
│ Prediction Intervals     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   Error Analysis         │
│ MAE / MSE / RMSE         │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Visualization & Results  │
│ Charts / Indicators /    │
│ Prediction / News        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│      User Interface      │
│  Final Analysis Display  │
└──────────────────────────┘
```

### Workflow Description

**1. User Input**  
The user enters the stock symbol that needs to be analyzed.

**2. Market Data Collection**  
Historical stock-market data is collected using `yfinance`.

**3. Data Preprocessing**  
The collected data is cleaned, converted into suitable numerical formats, and prepared for further analysis.

**4. Technical Indicator Calculation**  
Technical indicators such as SMA, EMA, RSI, MACD, ATR, Momentum, Stochastic %K, Relative Volume and price-range measures are calculated.

**5. Feature Preparation**  
The calculated indicators are organized into model input features for Bayesian Regression.

**6. Bayesian Regression**  
The Bayesian model is trained using historical stock-price data and selected technical indicators.

**7. Price Prediction**  
The trained model estimates the future stock-price trend.

**8. Uncertainty Estimation**  
Bayesian prediction provides uncertainty information along with the estimated price.

**9. Prediction Error Analysis**  
The model performance is evaluated using MAE, MSE and RMSE.

**10. Visualization and Results**  
The application displays stock-price charts, technical indicators, prediction results, uncertainty information and relevant news.

**11. User Interface**  
The final analysis is presented through the MarketPulse AI web interface, which can be accessed from computers and mobile devices.

---

## 🧠 Bayesian Regression

Bayesian Regression is used to estimate the relationship between stock-market features and stock prices while also representing uncertainty in the model parameters and predictions.

The general regression relationship can be represented as:

```text
y = α + βX + ε
```

where:

- `y` = stock price
- `α` = intercept
- `β` = regression coefficients
- `X` = input features
- `ε` = error/noise

The Bayesian approach estimates distributions for the model parameters instead of relying only on single fixed values.

This allows MarketPulse AI to provide both:

**Predicted Price**

and

**Prediction Uncertainty**

---

## 📊 Technical Indicators

MarketPulse AI processes several technical indicators to analyze stock behaviour.

### Moving Averages

- SMA 20
- SMA 50
- EMA 20
- EMA 50

### Momentum Indicators

- RSI 14
- MACD
- MACD Signal
- MACD Histogram
- Momentum

### Volatility Indicators

- Volatility 20
- ATR 14
- Price Range
- Range Percentage

### Volume Indicators

- Relative Volume
- Volume-based features

### Stochastic Analysis

- Stochastic %K

These indicators are used as features for analysing market behaviour and supporting the Bayesian prediction process.

---

## 📈 Prediction and Visualization

The application presents prediction results using graphical visualizations.

The graphs can be used to compare:

- Historical stock prices
- Predicted stock prices
- Prediction uncertainty
- Market trends
- Technical indicators
- Prediction errors

The visual representation helps users understand the behaviour of the model more easily than numerical results alone.

---

## 📉 Prediction Error Analysis

Prediction error analysis evaluates the difference between actual and predicted stock prices.

The major evaluation metrics include:

### Mean Absolute Error — MAE

Measures the average absolute difference between actual and predicted values.

### Mean Squared Error — MSE

Measures the average squared prediction error.

### Root Mean Squared Error — RMSE

Represents the square root of MSE and provides an error measure in the same unit as the stock price.

A lower error value generally indicates smaller prediction errors.

Error analysis can also help identify periods where prediction performance decreases, particularly during sudden market movements or periods of high volatility.

---

## 📰 Market and Company News

MarketPulse AI also supports news analysis to provide additional information related to companies and financial markets.

News information can help users understand external events that may influence stock-market behaviour.

Possible future event-aware extensions include:

- RBI policy announcements
- Union Budget
- Elections
- Quarterly earnings
- Major economic events

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API |
| Pandas | Data processing |
| NumPy | Numerical computation |
| PyMC | Bayesian modelling |
| ArviZ | Bayesian analysis |
| Scikit-learn | Machine-learning utilities |
| yfinance | Historical market data |
| TA | Technical indicators |
| HTML | Web interface |
| CSS | User-interface styling |
| JavaScript | Frontend interaction |
| Plotly / Matplotlib | Data visualization |
| Render | Cloud deployment |

---

## 📂 Project Structure

```text
MarketPulse-AI/
│
├── api.py
├── app.py
├── bayesian_stock.py
├── combined_loader.py
├── data_loader.py
├── indicators.py
├── news.py
├── prediction.py
├── stock_chart.py
├── yahoo_loader.py
│
├── index.html
├── script.js
├── style.css
│
├── requirements.txt
│
└── Data/
    ├── BhavCopy_BSE.csv
    ├── bse_data.csv
    ├── nse_data.csv
    └── NSE_Stocks.csv
```

---

## 🌐 Deployment

MarketPulse AI is deployed as a web application and can be accessed remotely.

### Live Application

👉 **https://marketpulse-ai-2tfo.onrender.com/**

The application can be accessed using:

- 💻 Desktop computers
- 💻 Laptops
- 📱 Android smartphones
- 📱 iPhones
- 🌐 Modern web browsers

---

## 📱 Mobile Access

Users do not need to install Python or any development environment.

Simply open the live application in a mobile browser:

**https://marketpulse-ai-2tfo.onrender.com/**

On supported browsers, the website can also be added to the phone's home screen for quick access.

---

## 🔐 Application Access

MarketPulse AI is designed as a publicly accessible web application.

Users only need:

1. An internet connection.
2. A modern web browser.
3. The MarketPulse AI application URL.

No local installation of Python, FastAPI, PyMC, or other development tools is required for normal users.

---

## 👥 How to Use MarketPulse AI

### Step 1 — Open the Application

Visit:

**https://marketpulse-ai-2tfo.onrender.com/**

### Step 2 — Enter a Stock Symbol

Enter a supported stock symbol such as:

```text
RELIANCE.NS
```

or another supported NSE/BSE symbol.

### Step 3 — Start the Analysis

Submit the stock symbol through the application interface.

### Step 4 — View the Results

The application processes the available market information and displays the analysis.

Users can view:

- Stock-price information
- Technical indicators
- Bayesian prediction
- Prediction uncertainty
- Charts
- News information

### Step 5 — Interpret the Prediction

The predicted value should be interpreted as an **estimated result generated by the model**, not as a guaranteed future stock price.

---

## 🔮 Future Enhancements

Future versions of MarketPulse AI can include:

- Event-aware Bayesian modelling
- Real-time market monitoring
- Improved feature engineering
- Additional machine-learning models
- Sentiment analysis from financial news
- Portfolio-level risk analysis
- Automated market alerts
- More advanced uncertainty visualization
- Additional NSE and BSE datasets
- Improved mobile-responsive interface
- Integration of major economic events
- RBI policy event analysis
- Union Budget event analysis
- Election-related market analysis
- Quarterly earnings impact analysis

---

## ⚠️ Disclaimer

MarketPulse AI is an academic/project-based stock-market analysis and prediction system.

The predictions generated by the system are **estimates based on historical data and model assumptions**. They should not be considered guaranteed future prices or financial advice.

Users should perform their own research and consider appropriate financial risks before making investment decisions.

---

## 👨‍💻 Project Information

| Details | Information |
|---|---|
| Project Name | MarketPulse AI |
| Project Title | Stock Market Trend Analysis Using Bayesian Regression |
| Project Type | AI-Based Stock Market Analysis and Prediction |
| Academic Year | 2026 |
| Developed By | Abhijeet S. |

---

## 🔗 Project Links

### 🌐 Live Application

https://marketpulse-ai-2tfo.onrender.com/

### 💻 GitHub Repository

https://github.com/abhijeetsece2025-debug/MarketPulse-AI

### 📚 Project Documentation

GitHub Wiki

---

## ⭐ Project Summary

**MarketPulse AI** combines historical stock-market data, technical indicators, Bayesian Regression, uncertainty analysis, visualization and market news into a single web-based platform.

The project demonstrates how Bayesian statistical modelling can be applied to stock-market trend analysis while emphasizing the importance of **prediction uncertainty and responsible interpretation of AI-generated financial predictions**.

---

# 📈 MarketPulse AI

### Analyze • Predict • Understand Uncertainty

**© 2026 MarketPulse AI — Academic Project**