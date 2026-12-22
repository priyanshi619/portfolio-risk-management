# Portfolio Risk Management and Optimisation

 1. Project Overview

This project develops a Python-based Portfolio Risk Management System to analyse financial market risks, evaluate portfolio performance, and identify optimal investment allocations.

The project uses historical stock market data from five major Indian companies listed on the NSE.

 2. Stocks Selected

- Reliance Industries (RELIANCE.NS)
- Tata Consultancy Services (TCS.NS)
- HDFC Bank (HDFCBANK.NS)
- Infosys (INFY.NS)
- ITC Limited (ITC.NS)

 3. Methodology

 A. Value at Risk (VaR)
Three approaches are used:
- Historical VaR
- Parametric VaR
- Monte Carlo VaR

 B. VaR Backtesting
The accuracy of the VaR model is evaluated using:
- Kupiec Proportion of Failures Test
- Christoffersen Independence Test

 C. Portfolio Optimisation
The project compares:
- Equal-weighted portfolio
- Optimised portfolio

Performance is evaluated using:
- Expected Annual Return
- Annual Portfolio Risk
- Sharpe Ratio

 D. Risk Management Dashboard
A visual dashboard summarises portfolio allocation, portfolio performance, VaR comparisons, and backtesting results.

 4. Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib
- SciPy
- Yahoo Finance (yfinance)

 5. Key Findings

- The VaR backtesting period contained 487 observations.
- There were 31 VaR breaches.
- The actual breach rate was 6.37%, compared with the expected 5%.
- The Kupiec test did not reject the null hypothesis.
- The Christoffersen test found no significant evidence of breach dependence.
- Portfolio optimisation was compared against an equal-weighted investment strategy.

 6. Conclusion

This project demonstrates how statistical risk measurement, backtesting techniques, and portfolio optimisation can be combined to support investment risk analysis and portfolio management.

The dashboard provides a consolidated visual representation of the analysis and its results.
