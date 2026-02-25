Portfolio Optimization with MPT & Black-Litterman 📈
This project explores the intersection of financial theory and data science by optimizing a portfolio of high-cap Indian stocks. Using historical data from yfinance, I implemented the Efficient Frontier and the Black-Litterman model to find the optimal balance between risk and reward.

Project Overview
The goal was to move beyond "gut feeling" investing and use quantitative models to build a diversified portfolio. I analyzed five major assets: RELIANCE, TCS, HDFCBANK, INFY, and ITC.

Key Features
Mean-Variance Optimization: Identified the "Max Sharpe Ratio" portfolio to maximize excess return per unit of volatility.

Black-Litterman Integration: Blended market capitalization data with custom "investor views" to produce more stable and personalized asset allocations.

Monte Carlo Simulation: Ran 100,000 iterations to visualize the risk-return spectrum and validate the robustness of the optimized results.

Performance Metrics: Achieved an expected annual return of 17.0% with a Sharpe Ratio of 0.98.

Tech Stack
Language: Python

Libraries: Pandas, NumPy, yfinance

Optimization: PyPortfolioOpt

Data Source: Yahoo Finance API

Insights
Diversification works: The optimized portfolio significantly improved risk-adjusted returns compared to holding any single asset.

Views Matter: The Black-Litterman model proved that incorporating market caps and specific outlooks prevents the "extreme" weights often found in standard mean-variance models.

Note: This is a technical project for analytical purposes and does not constitute financial advice.

ps: hope a recruiter (or a fund manager) sees this.
