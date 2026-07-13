# AAPL Stock Market Analysis

Time-series analysis and feature engineering project analyzing 5 years of Apple Inc. (AAPL) historical stock data, completed as part of the AnalystLab Africa Data Analytics Internship (Batch B, Week 6).

## Dataset

5 years of daily AAPL stock data (1,255 trading days) sourced via Yahoo Finance, covering Open, High, Low, Close, and Volume.

## Techniques Applied

- Data cleaning and validation (missing values, data types)
- Date indexing and chronological sorting
- Daily price change and percentage change calculations
- 7-day and 30-day moving averages
- Monthly return calculations via resampling
- Rolling volatility (standard deviation of daily returns)

## Key Insights

- AAPL's closing price rose from about $140.85 to $313.02 over the 5-year period, an overall gain of roughly 122%
- April 2025 was the most volatile month recorded, with a volatility reading of 8.49
- Monthly returns ranged from -12.23% to 18.86%
- Trading volume showed periodic spikes consistent with earnings and major announcements

## Visualizations

- AAPL closing price trend
- Trading volume trend
- 7-day and 30-day moving averages
- Monthly returns

## Tools Used

Python, Pandas, NumPy, Matplotlib, Google Colab

## Files

- AAPL_Advanced_Python_Analysis.ipynb — full notebook with analysis and visualizations
- AAPL_Insight_Summary.docx — summary report of findings and recommendations
