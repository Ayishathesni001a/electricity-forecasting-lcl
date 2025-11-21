# 🔌 Household Electricity Forecasting  
### Real-World Time Series Forecasting with UK Smart Meter Data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ayishathesni001a/electricity-forecasting-lcl/blob/main/lcl_electricity_forecasting.ipynb)

> **Result**: **Random Forest** (MAE: **0.0398 kWh**) outperforms **N-BEATS** (MAE: 0.0670 kWh) by **40%** on half-hourly electricity forecasting.



---

## 🧠 Models Used
| Model | Type | Key Features |
|-------|------|-------------|
| **Random Forest** | Classical Machine Learning | - Engineered time features (hour, day of week, weekend, trend)<br>- Fast, interpretable, robust |
| **N-BEATS** | Deep Learning (Univariate) | - End-to-end forecasting<br>- No feature engineering<br>- Uses Darts library |

✅ **Insight**: For individual households with strong daily patterns, **well-engineered classical ML > deep learning**.

---

## ▶️ Try It Live
1. Click the **"Open In Colab"** badge above  
2. Run all cells → reproduce **full pipeline**: data → models → comparison  
3. View forecasts and metrics instantly

✅ No setup • ✅ Pre-cleaned data • ✅ Ready in 2 minutes

---

## 📊 Why This Matters
- **Real data**: Low Carbon London (LCL) smart meter dataset
- **Fair comparison**: Same household, same test period
- **Practical result**: Simpler models win when you understand the domain
- **Live demo**: Fully interactive for reviewers

---

> 🔒 *Raw data not included (license + size). Cleaned data loaded from Google Drive during Colab runtime.*
