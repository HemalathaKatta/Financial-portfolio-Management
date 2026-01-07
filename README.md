## Financial Portfolio Management Using Machine Learning

Optimizing Asset Allocation Through Data-Driven Insights and Advanced Techniques

Project Objective

The primary objective of this project is to create an intelligent, adaptive, and data-driven portfolio management system. It aims to optimize asset allocation dynamically to maximize returns while minimizing risks. This system leverages machine learning, Natural Language Processing (NLP), and advanced financial metrics to make informed investment decisions based on market data and sentiment analysis.

Key Features

* Stock Return Prediction: Utilizes Random Forest Regression and LSTM (Long Short-Term Memory) networks to predict future returns based on historical data.
* Sentiment Analysis: Integrates VADER (for short text) and BERT (for complex context) to analyze financial news and social media, improving decision-making.
* Portfolio Optimization: Uses Mean-Variance Optimization and the Sharpe Ratio to find the optimal asset mix.
* Risk Management: Evaluates risk using metrics like Sortino Ratio, Maximum Drawdown (MDD), and Conditional Value-at-Risk (CVaR).
* Dynamic Rebalancing: Implements Reinforcement Learning (Q-Learning) to continuously adjust asset allocation based on changing market conditions.

## Methodology & Workflow

The project follows a structured workflow:

1. Data Collection:
* Source: Yahoo Finance (yfinance).
* Assets: Apple (AAPL), Microsoft (MSFT), Google (GOOG), and Amazon (AMZN).
* Period: December 13, 2023, to December 13, 2024.
* Data Points: Daily Adjusted Closing Prices.


2. Data Preprocessing:
* Computed Daily Returns using the formula: (Price Today - Price Yesterday) / Price Yesterday.
* Shifted returns by one day to align features (today) with targets (tomorrow).
* Split data into 80% Training and 20% Testing sets.


3. Machine Learning Models:
* Random Forest Regression: Chosen for its robustness to non-linear relationships and interpretability.
* LSTM: Implemented for time-series forecasting enhancements.
* Q-Learning: A model-free Reinforcement Learning algorithm used to maximize cumulative rewards (profits).


4. Optimization Engine:
* Utilizes the cvxpy library to maximize expected returns while minimizing risk (covariance matrix).
* Constraints: Sum of weights = 1; No short-selling allowed.



## Risk Management

We focus on controlling portfolio variance and tail risk. Key visualizations and metrics include:

* Efficient Frontier: Visualizes the trade-off between risk and return.
* CVaR Heatmap: Visualizes how different asset allocations affect tail risk (red indicates higher risk).
* Maximum Drawdown (MDD): Measures the largest peak-to-trough decline.

## Future Enhancements

* Expanded Assets: Incorporating bonds, cryptocurrencies, and real estate.
* Advanced RL: Implementing Deep Q-Networks (DQN) or Actor-Critic methods.
* Quantum Computing: Exploring quantum algorithms for faster portfolio optimization.
* DeFi Integration: Connecting with decentralized lending markets and yield farming.
