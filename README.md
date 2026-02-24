# Vectorised Backtesting For Systematic Trading.

This notebook focuses on building trading signals and implementing a fully vectorised backtest in Python.

It emphasises accurate signal generation and backtesting rather than performance maximisation.

---

## Objective

- Construct trading signals using exponential moving averages.  
- Implement a backtest using vectorised pandas and NumPy operations.  
- Avoid explicit loops or iterative trade simulation.  
- Apply proper return calculations and eliminate lookahead bias.  

This project emphasises clean implementation and methodological clarity.

---

## Strategy Overview

- Fast EMA: 16-day.  
- Slow EMA: 64-day.  
- Long (+1) when fast EMA > slow EMA.  
- Short (−1) when fast EMA < slow EMA.  

Signals are generated through vectorised comparisons of the two EMAs.

---

## Backtesting Framework

- Daily log returns are computed from price data.  
- Trading signals are shifted by forward one period to remove lookahead bias.  
- Strategy returns = shifted signal × market returns.  
- Cumulative performance derived from exponentiated cumulative log returns.  
- Drawdowns calculated using rolling cumulative maximum.  

All calculations are implemented using pandas vectorisation.
