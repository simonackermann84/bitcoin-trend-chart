# Bitcoin Long-Term Trend Analysis

## Overview
This project provides an automated, data-driven analysis of Bitcoin's historical price development, long-term trends, and performance across halving cycles.
The objective is to put short-term price movements into a long-term perspective and to investigate recurring patterns in Bitcoin's historical price development.

## Charts
### Bitcoin long-term trend
The historical Bitcoin price is displayed on a logarithmic scale together with mathematical trend models fitted to historical price data. This allows the long-term price development and deviations from the underlying trends to be visualized.
### Bitcoin weekly MACD/price and model deviation
### Bitcoin relative price development after halvings
The price development following each Bitcoin halving is compared by normalizing the Bitcoin price to its respective value at the time of the halving.
The horizontal axis represents the number of weeks since the halving, while the vertical axis represents the relative price development on a logarithmic scale. This enables a direct comparison of the magnitude and timing of price movements across different halving cycles.
### Bitcoin price over 4-year time ranges
### Bitcoin Fibonacci resistance levels according to last bull market

## Data Source
Historical Bitcoin price data is sourced from [Bitcoinity](https://data.bitcoinity.org/markets/price/all/USD?c=e&t=l).
Daily price values in USD are calculated by averaging the available exchange price data.

## Automated Updates
The entire data processing, analysis, plotting, and website deployment workflow is automated using GitHub Actions:
1. Retrieve the latest historical Bitcoin price data.
2. Process and update the underlying dataset.
3. Perform mathematical trend fitting and halving cycle analysis.
4. Generate updated charts using Python and Matplotlib.
5. Publish the results via GitHub Pages.
The workflow is scheduled to run daily without manual intervention.

## Technologies
- Python
- NumPy
- SciPy
- Pandas
- Matplotlib
- GitHub Actions
- GitHub Pages

## Disclaimer
This project is intended for informational, analytical, and educational purposes only. The mathematical models describe historical price behavior and should not be interpreted as reliable predictions of future Bitcoin prices. Nothing presented constitutes financial or investment advice.
