# Monte-Carlo-Risk-Simulation
## Overview
### This project uses Monte Carlo simulation to model stock price movements and evaluate investment risk. Using historical Tesla (TSLA) stock data, I calculated daily returns and estimated the average daily return and volatility to generate 10,000 simulated stock price paths over a one-year trading period.
### This simulation analyzes the distribution of possible ending stock prices and estimates the probability of a loss and the 5th percentile downside price threshold.
## Objectives
- Retrieve historical stock market data using Python.
- Calculate historical daily returns.
- Estimate expected daily returns and volatility.
- Generate 10,000 simulated stock price paths.
- Visualize potential stock price movements.
- Evaluate potential investment risk using statistical measures.
## Language & Libraries
- Python - Programming and simulation development
- Numpy - Random number generation and statistical calculations
- Pandas - Historical stock data processing and return calculations
- Matplotlib - Data visulization
- yfinance - Historical stock market data retrieval
## Methodology
1. Historical Data Collection
### Retrieved one year of historical Tesla (TSLA) stock price data using the yfinance library.
2. Daily Return Calculation
### Calculated daily percentage returns using:
$R_t = \frac{P_t-P_{t-1}}{P_{t-1}}$
### Where:
- $P_t$ = Current day's closing price
- $P_{t-1}$ = Previous day's closing price
3. Statistical Parameter Estimation
### Calculated the historical mean daily return and standard deviation to estimate the expected return and daily volatility
4. Monte Carlo Simulation
### Generated 10,000 independent stock price paths over 252 trading days.
#### Simulation parameters:
\begin{table}[ht]
    \centering
    \label{tab:two_col}
    \begin{tabular}{|l|l|}
        \hline
        \textbf{Parameter} & \textbf{Value} \\ \hline
        Row 1, Stock Ticker     & Row 1, TSLA     \\ \hline
        Row 2, Initial Stock Price     & Row 2, $100     \\ \hline
    \end{tabular}
\end{table}

