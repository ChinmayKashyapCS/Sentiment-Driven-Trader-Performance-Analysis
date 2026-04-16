# Trader Performance vs Market Sentiment

## How to Run
1. Install dependencies:
   pip install pandas matplotlib seaborn numpy

2. Run:
   analysis.ipynb

## What I Did
- Cleaned and merged sentiment + trading data
- Created metrics (PnL, win rate, trade size, frequency)
- Segmented traders (frequency, profitability, size)
- Compared behavior across sentiment regimes

## Key Insights
- Extreme Greed → highest profits
- Fear → lower performance
- High-frequency traders benefit in bullish sentiment
- Large trades perform better in strong markets

## Strategies
- Reduce exposure during Fear
- Use aggressive strategies in Extreme Greed with caution