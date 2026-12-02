# Portfolio Quantitative Analysis | Historical Returns and Risk in Python

I used pandas to compare historical portfolio returns against the S&P/TSX 60. The notebook aligns daily returns, visualizes cumulative performance, and compares volatility, correlations, and risk-adjusted returns. It also constructs a custom portfolio for comparison over a shorter shared window.

## What I found

In the initial comparison, the saved notebook reports annualized volatility of **12.05%** for Algo 1 and **11.17%** for the S&P/TSX 60. Its reported annualized return-to-volatility ratios were **1.49** and **0.20**, respectively.

The later custom-portfolio comparison uses a shorter window. Compare results within each shared date window.

## Results chart

![Algo 1 and benchmark volatility](charts/verified-summary.svg)

Algo 1 showed higher annualized volatility than the benchmark in this window.

## How I checked it

I inspected the saved output for each metric and compared the named series within the same output. These figures come from the notebook outputs. The ratio uses annualized mean daily return divided by annualized volatility.

## What it supports

Use the analysis to explain how return, volatility, and benchmark choice affect historical comparisons.

[Analysis notebook](whale_analysis.ipynb) · [Source data](Resources/)
