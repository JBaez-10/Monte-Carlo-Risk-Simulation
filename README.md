# Monte-Carlo-Risk-Simulation
## Overview
#### This project uses Monte Carlo simulation to model stock price movements and evaluate investment risk. Using historical Tesla (TSLA) stock data, I calculated daily returns and estimated the average daily return and volatility to generate 10,000 simulated stock price paths over a one-year trading period.
#### This simulation analyzes the distribution of possible ending stock prices and estimates the probability of a loss and the 5th percentile downside price threshold.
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
#### Retrieved one year of historical Tesla (TSLA) stock price data using the yfinance library.
2. Daily Return Calculation
#### Calculated daily percentage returns using:
$R_t = \frac{P_t-P_{t-1}}{P_{t-1}}$
#### Where:
- $P_t$ = Current day's closing price
- $P_{t-1}$ = Previous day's closing price
3. Statistical Parameter Estimation
#### Calculated the historical mean daily return and standard deviation to estimate the expected return and daily volatility
4. Monte Carlo Simulation
#### Generated 10,000 independent stock price paths over 252 trading days.
## Simulation parameters:

| Parameter | Value |
| :--- | :--- |
| Row 1, Stock Ticker | Row 1, TSLA |
| Row 2, Initial Stock Price | Row 2, $100 |
| Row 2, Expected Daily Return | Row 2, 0.000945 |
| Row 2, Daily Volatility | Row 2, 0.027648 |
| Row 2, Simulation Paths | Row 2, 10,000 |
| Row 2, Trading Days | Row 2, 252 |

## Daily returns were randomly generated using a normal distribution:
$R_t \sim N(\mu,\sigma)$
## Stock prices were updated using:
$P_{t+1}=P_t(1+R_t)$
5. Risk Analysis
## Evaluated the simulation ending stock prices using:
- **Expected Ending Price**: Average of all simulated final stock prices.
- **Standard Deviation**: Measures the dispersion of simulated ending prices.
- **Probability of Loss**: Percentage of simulations ending below the initial $100 investment.
- **5th Percentile Value at Risk (VaR)**: The 5th percentile simulated ending price, representing a downside threshold.
## Results & Visualization
#### The simulation produces a visualization of 100 simulated stock price paths selected from the 10,000 generated paths. 
#### It also calculates the distribution of ending stock prices and provides statistical measures to evaluate potential downside risk.
## How to Run
1. Clone this repository:
   #### git clone https://github.com/JBaez-10/Monte-Carlo-Risk-Simulation.git
2. Navigate to the project directory:
   #### cd Monte-Carlo-Risk-Simulation
3. Install required libraries:
   #### pip install numpy pandas matplotlib yfinance
4. Open the Jupyter Notebook:
   #### jupyter notebook MC_Risk_Sim.ipynb
5. Run the notebook cells to execute the simulation

## Project Skills Demonstrated
- Monte Carlo Simulation
- Quantitative Analysis
- Statistical Modeling
- Financial Risk Analysis
- Historical Data Processing
- Data Visualization
- Python Programming
- Numerical Simulation
# Disclaimer: This project is intended for educational and analytical purposes only
