Primetrade.ai – Data Science Intern Assignment

## Objective
Analyze how Bitcoin market sentiment (Fear/Greed) influences trader behavior and profitability on Hyperliquid, and derive actionable trading strategies.

## Methodology

### Data Preparation
• Loaded sentiment and trade history datasets  
• Cleaned timestamps and aligned both at daily level  
• Removed missing/duplicate records  
• Aggregated trades into daily trader-level metrics

### Features Created
• daily_pnl – daily profit/loss per account  
• trades_per_day – trading frequency  
• win_rate – fraction of profitable trades  
• avg_trade_size – average USD size  
• long_ratio – long/short bias  
• sentiment – fear/greed regime  

### Segmentation
Traders grouped into:
• High vs Low activity  
• Big vs Small size  
• Consistent winners vs Inconsistent traders  

---

## Key Insights

1. Consistent traders remain profitable across all regimes (+3.6k to +5.5k avg daily PnL).
2. Inconsistent traders suffer severe losses during Greed periods (−14k avg daily PnL), suggesting overconfidence and overtrading.
3. Fear regimes encourage more cautious behavior and improved outcomes for weaker traders.
4. Trade frequency and long bias increase significantly during Greed days.

---

## Strategy Recommendations

• Reduce leverage and trade frequency for weaker traders during Greed regimes  
• Allocate higher capital to historically consistent traders  
• Use sentiment as a regime filter to dynamically adjust risk  

---

## Outputs
Charts → outputs/figures  
Tables → outputs/tables  

---

## How to Run

python -m venv venv  
venv\Scripts\activate  
pip install -r requirements.txt  
jupyter notebook  

Run notebook.ipynb top to bottom
