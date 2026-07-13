# Bitcoin Historical Analysis (2012-2024)

Exploratory data analysis of Bitcoin's historical price data, built from minute-level trading records spanning over a decade, from late 2011 to 2024.

## 📊 About the project

This project explores Bitcoin's price evolution and volatility over time, aiming to answer questions like:

- How has Bitcoin's price evolved since 2012?
- Which year had the highest volatility?
- What were the biggest single-day gains and losses?
- How is Bitcoin's daily return distributed?
- How has trading volume changed year over year?

## 🗂️ Dataset

- **Source:** [Bitcoin Historical Data](https://www.kaggle.com/datasets/mczielinski/bitcoin-historical-data) — Kaggle
- **Granularity:** 1-minute intervals
- **Period:** December 2011 to present
- **Main columns:**
  | Column | Description |
  |---|---|
  | `Timestamp` | Unix timestamp |
  | `Open` | Opening price |
  | `High` | Highest price in the interval |
  | `Low` | Lowest price in the interval |
  | `Close` | Closing price |
  | `Volume` | Trading volume |

## 🛠️ Tech stack

- Python
- Pandas
- Matplotlib
- Seaborn

## 📈 Analysis steps

1. **Data cleaning** — timestamp conversion, removal of zero-volume rows
2. **Resampling** — minute-level data aggregated into daily candles (Open/High/Low/Close/Volume)
3. **Exploratory analysis** — yearly returns, volatility, all-time high, biggest single-day moves
4. **Visualizations:**
   - Bitcoin price over time (log scale)
   - Yearly volatility comparison
   - Daily return distribution
   - Trading volume by year

## 🔍 Key insights

> Fill in this section after running the notebook, with your actual results (e.g. year with highest volatility, all-time high price and date, biggest single-day gain/loss, etc.)

## 🚀 How to run

```bash
# Clone the repository
git clone https://github.com/your-username/bitcoin-historical-2012-2024.git

# Install dependencies
pip install pandas matplotlib seaborn

# Run the notebook
jupyter notebook bitcoin_historical_analysis.ipynb
```

## 📁 Repository structure

```
bitcoin-historical-2012-2024/
├── bitcoin_historical_analysis.ipynb
├── README.md
└── images/
    ├── preco_bitcoin_log.png
    ├── volatilidade_por_ano.png
    ├── distribuicao_retornos.png
    └── volume_por_ano.png
```

## 👤 Author

**Lessa**
Data Science student — FIAP

---

*Project developed for study and portfolio purposes.*
