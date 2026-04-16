# Trader Performance vs Market Sentiment Analysis

## Overview
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts trader behavior and performance on Hyperliquid. The goal is to uncover patterns that can inform smarter trading strategies.

## Data Sources
- **Fear & Greed Index**: Daily sentiment classification and score (Feb 2018 – May 2025)
- **Hyperliquid Trader Data**: 149,251 trades from 25 accounts (May 2023 – May 2025)

## Methodology
1. **Data Cleaning**: Dropped null rows, parsed custom timestamps, aligned datasets by date.
2. **Feature Engineering**: Created daily per-trader metrics: total PnL, win rate, trade count, average trade size, long/short ratio.
3. **Sentiment Grouping**: Mapped 5 sentiment categories (Extreme Fear → Extreme Greed) into broad `Fear` and `Greed` buckets.
4. **Segmentation**: Classified traders by frequency (Frequent vs Infrequent) and consistency (Consistent vs Inconsistent PnL).
5. **Analysis**: Compared performance and behavior across sentiment regimes using visualizations and summary statistics.

## Key Insights

| Insight | Evidence |
|---------|----------|
| **1. Fear days yield higher average PnL but with higher volatility** | Avg PnL Fear: $5,326 vs Greed: $3,363; Median Fear: $90 vs Greed: $267. Fear has a few massive winners. |
| **2. Traders are more active and aggressive during Fear** | Avg trades/day: 88 (Fear) vs 68 (Greed); Trade size: $7,354 vs $6,145; Long bias: 2.26 vs 1.58. |
| **3. Consistent + Frequent traders dominate Fear days** | Frequent & Consistent traders average **$22,754** daily PnL on Fear days — nearly 5x any other segment. |
| **4. On Greed days, consistent but infrequent trading wins** | Infrequent & Consistent traders lead Greed days with **$8,052** avg daily PnL. Overtrading in euphoria erodes edge. |

## Strategy Recommendations

1. **"Fear-Day Hunter" Rule (for Consistent Traders)**
   - During Extreme Fear or Fear days, consistent traders should increase trade frequency. Market panic creates outsized opportunities for disciplined strategies.

2. **"Greed-Day Cool-Down" Rule (for All Traders)**
   - During Greed days, reduce position sizes and avoid overtrading. The data shows lower average PnL and narrower edge, even for top performers.

## Files
- `sentiment_trader_analysis.ipynb` – Full analysis notebook (Python)
- `chart1_pnl_fear_vs_greed.png` – PnL & Win Rate comparison
- `chart2_behavior_fear_vs_greed.png` – Behavior metrics by sentiment
- `chart3_sentiment_vs_pnl.png` – Sentiment score vs PnL scatter
- `chart4_segment_performance.png` – Segment performance heatmaps

## How to Run
1. Clone this repository.
2. Install dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`.
3. Place `fear_greed_index.csv` and `historical_data.csv` in the same directory as the notebook.
4. Run the notebook cells in order.

*Note: The datasets are not included in this repo per the assignment guidelines. They can be obtained from the provided Google Drive links.*