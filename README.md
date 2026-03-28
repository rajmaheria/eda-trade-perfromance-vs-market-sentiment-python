# 📊 Trade Performance vs Market Sentiment

> Analyzing how the **Fear & Greed Index** influences trader behavior, P&L, and win rates — across sentiment classifications.

---

## 🧠 Project Overview

This project explores the relationship between **crypto market sentiment** (measured via the Fear & Greed Index) and **trader performance** (P&L, win rate, trade frequency). The goal is to uncover actionable patterns: when do traders profit most? Does sentiment drive behavior? Who are the consistent winners?

---

## 📁 Dataset

| File | Description |
|---|---|
| `historical_data.csv` | Trade-level data including account ID, trade side (BUY/SELL), size in USD, closed P&L, and timestamps |
| `fear_greed_index.csv` | Daily Fear & Greed Index with sentiment classification (e.g., Fear, Greed, Extreme Greed) |

---

## 🔧 Tech Stack

- **Python 3**
- `pandas` — data manipulation & merging
- `numpy` — numerical operations
- `matplotlib` & `seaborn` — visualization

---

## 🗂️ Project Structure

```
├── trade_performance_vs_market_sentiment.ipynb   # Main analysis notebook
├── historical_data.csv                           # Trade history dataset
├── fear_greed_index.csv                          # Sentiment index dataset
└── README.md
```

---

## ⚙️ How It Works

### Part 1 — Data Preparation
- Load and inspect both datasets
- Handle missing values and duplicates
- Convert timestamps to a unified `key_date` format
- Merge trade data with sentiment data on date
- Rename columns for consistency
- Compute key metrics: P&L per trader, win rate, avg trade size, trades per day, long/short ratio

### Part 2 — Analysis
- **Sentiment vs Performance**: Group by sentiment classification to compare total P&L, win rate, and loss patterns
- **Sentiment vs Behavior**: Examine trade frequency, avg trade size, and long/short bias per sentiment
- **Trader Segmentation**:
  - High vs Low leverage traders
  - Frequent vs Infrequent traders
  - Consistent winners vs inconsistent traders

### Part 3 — Actionable Insights
- Visualize P&L, win rate, and trade frequency across sentiment classifications

---

## 📈 Key Findings

1. **Fear = Higher P&L** — Traders generated more profit during periods of market fear compared to greed.
2. **Win Rate > Trade Volume** — A higher number of trades doesn't guarantee more profit; win rate is the stronger predictor.
3. **Buy Fear, Avoid Greed** — Consistent with Warren Buffett's principle, the data shows that trades made during fear sentiment outperform those made during extreme greed.

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/trade-performance-vs-sentiment.git
cd trade-performance-vs-sentiment

# Install dependencies
pip install pandas numpy matplotlib seaborn

# Launch the notebook
jupyter notebook trade_performance_vs_market_sentiment.ipynb
```

---

## 📌 Notes

- Trades with missing sentiment data are dropped during the merge step.
- The Fear & Greed Index uses Unix timestamps in seconds; trade timestamps are in milliseconds — both are normalized to date before merging.

---

## 👤 Author

**Raj Kamal Maheria**

- 🔗 LinkedIn: [www.linkedin.com/in/raj-kamal-maheria](https://www.linkedin.com/in/raj-kamal-maheria)
- 📧 Email: [raj.maheria@gmail.com](mailto:raj.maheria@gmail.com)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
