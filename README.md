# Climate_Temprature_EDA
# 🌍 Global Land Temperature Analysis (1900–2013)

A statistical exploration of 113 years of global land temperature records 
across 100+ countries, identifying warming trends, regional disparities, 
and climate anomalies using Python-based data analysis tools.

---

## Key Findings

- Global average land temperature rose by **+1.18°C** between 1900 and 2013
- **5 statistically significant anomaly years** detected using 2σ threshold — 
  majority post-1980
- **Asia** shows the steepest regional warming trajectory since 1980
- **Africa** records the highest absolute temperatures across all decades
- Seasonal patterns remain stable across decades, confirming the shift is 
  in baseline temperature, not seasonal variation

---

## Visualizations

| Chart | Description |
|---|---|
| `plot_global_trend.png` | Global average temperature trend 1900–2013 |
| `plot_top10_warming.png` | Top 10 most warmed countries |
| `plot_seasonal_heatmap.png` | Temperature by month and decade |
| `plot_anomalies.png` | Anomaly years flagged via 2σ detection |
| `plot_regional_comparison.png` | Asia vs Europe vs Africa temperature trends |

---

## Dataset

**Berkeley Earth Surface Temperature Dataset**  
Source: [Kaggle](https://www.kaggle.com/datasets/berkeleyearth/climate-change-earth-surface-temperature-data)  
File used: `GlobalLandTemperaturesByCity.csv`  
Records: 645,000+ rows | Countries: 100+ | Period: 1900–2013

---

## Tools & Libraries

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data wrangling and aggregation |
| Matplotlib | Chart generation |
| Seaborn | Heatmap visualization |
| NumPy | Statistical calculations |

---

## How to Run

1. Clone this repository
2. Download the dataset from Kaggle and place in the project folder
3. Open `climate_eda.ipynb` in Jupyter or Google Colab
4. Run all cells in order

---

## Author

**Atharva Chetan Lakade**  
B.E. Artificial Intelligence & Data Science — MET BKC, Nashik  
[GitHub](https://github.com/atharva939)
