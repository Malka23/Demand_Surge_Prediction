# 🚖 Demand Surge Prediction for Ride-Hailing

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![LightGBM](https://img.shields.io/badge/LightGBM-Gradient_Boosting-9ACD32?style=flat-square)
![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial-4CAF50?style=flat-square)
![Folium](https://img.shields.io/badge/Folium-Heatmaps-77B829?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn)

> A spatiotemporal machine learning system that **forecasts ride-hailing demand surges in 30-minute intervals** across city zones — combining weather, event, and historical trip data to enable proactive driver positioning and dynamic pricing.

---

## 🧠 About the Project

In ride-hailing, demand surges are costly when unpredicted — passengers wait too long, drivers miss earnings, and pricing algorithms react too late. This project builds a **30-minute lookahead regression model** using LightGBM that predicts demand across city zones by fusing:

- **Historical trip logs** (33,362 trips across Hyderabad zones)
- **Weather conditions** (temperature, rainfall, humidity, wind)
- **City events** (concerts, sports — attendance & importance score)
- **Temporal patterns** (hour, weekday, rush hour, weekend flags)

The output includes zone-level surge predictions and interactive geospatial heatmaps.

---

## ✨ Features

- 🕐 **30-min Interval Forecasting** — Demand predicted at T+30 for each city zone
- 🗺️ **Geospatial Demand Heatmaps** — Zone × Hour and Zone × Weekday surge maps
- ⚡ **LightGBM Model** — Handles categorical features natively; fast on tabular data
- 🔁 **Walk-Forward Validation** — Time-series split prevents data leakage
- 🌧️ **Weather + Event Features** — Rain and event presence incorporated as demand drivers
- 📊 **Feature Importance Analysis** — Identifies top demand predictors (hour > day > demand_multiplier)
- 🚦 **Demand Cluster Labels** — Zones classified as High / Medium / Low / Surge Demand

---

## 🛠️ Tech Stack

| Category | Tool / Library |
|----------|---------------|
| Language | Python |
| Data Manipulation | Pandas, NumPy |
| Geospatial Processing | GeoPandas |
| Machine Learning | LightGBM, scikit-learn |
| Visualization | Matplotlib, Seaborn, Folium |
| Model Export | Joblib (`.pkl`) |

---

## 📁 Project Structure

```
demand_surge_prediction/
│
├── Demand_Surge_Prediction_for_Ride_Hailing.ipynb   # Full ML pipeline
├── demand_model_lgb.pkl                              # Trained LightGBM model
├── demand_prediction_model.txt                       # Model summary & config
└── Report_Demand_Surge_Prediction_for_Ride-Hailing.pdf
```

---

## ⚙️ ML Pipeline

```
Trip Logs + Weather Data + Event Calendar
              ↓
  Resample into 30-minute time bins
              ↓
  Spatial Mapping → City Zones (GeoPandas)
              ↓
  Feature Engineering
  (hour, weekday, is_weekend, is_rush_hour,
   temp, rainfall, is_event, lag features T-30/T-60/T-1440)
              ↓
  EDA → Demand Cluster Analysis (K-Means)
              ↓
  LightGBM Regressor
  (Walk-forward time-series validation)
              ↓
  Predictions + Heatmap Visualization
```

---

## 📊 Model Performance

| Metric | Value |
|--------|-------|
| MAE (Mean Absolute Error) | **1.11** |
| RMSE (Root Mean Square Error) | **1.41** |
| R² Score | **0.26** |
| Training Samples | 26,689 |
| Total Trips | 33,362 |
| Features Used | 14 |

> The R² of 0.26 reflects the inherent difficulty of demand forecasting — demand spikes are rare, short-lived, and influenced by unpredictable factors. The low MAE of 1.11 trips/bin indicates the model tracks baseline demand patterns well.

---

## 🔬 Feature Importance

Top drivers of ride-hailing demand (from LightGBM):

| Rank | Feature | Importance Score |
|------|---------|-----------------|
| 1 | `hour` | 10,408 |
| 2 | `day` | 9,979 |
| 3 | `demand_multiplier` | 5,588 |
| 4 | `weekday` | 4,563 |
| 5 | `base_demand` | 853 |
| 6 | `is_weekend` | 103 |

**Key insight:** Time of day and day of month dominate — confirming that temporal patterns are the strongest demand signals, ahead of weather and events.

---

## 🗺️ EDA Highlights

**Top High-Demand Zones (Hyderabad)**
Gachibowli, Secunderabad, Charminar, Ameerpet, Jubilee Hills, HITEC City

**Demand Cluster Distribution**
| Cluster | Count |
|---------|-------|
| High Demand | ~6,800 |
| Medium Demand | ~6,100 |
| Low Demand | ~2,000 |
| Surge Demand | ~450 |

**Zone × Hour Heatmap** — Peak surge hours: 10–13 and 17–22 across most zones

**Zone × Weekday Heatmap** — Weekday demand is more intense than weekends in commercial zones

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/demand_surge_prediction.git
cd demand_surge_prediction

# 2. Install dependencies
pip install pandas numpy geopandas lightgbm scikit-learn matplotlib seaborn folium joblib

# 3. Open the notebook
jupyter notebook Demand_Surge_Prediction_for_Ride_Hailing.ipynb
```

---

## 💡 Business Impact

| Stakeholder | Benefit |
|-------------|---------|
| 🚗 Drivers | Pre-position in surge zones before demand spikes |
| 👤 Passengers | Reduced wait times during peak hours |
| 🏢 Platform | Optimized dynamic pricing and supply-demand balance |
| 📍 City Zones | Identify chronically underserved areas |

---

## 🔮 Future Improvements

- 🧠 Add lag features (T-30, T-60, T-1440) for richer temporal context
- 🌐 Integrate real-time OpenWeatherMap API for live weather inputs
- 🗺️ Switch to H3 hexagonal grid (Uber's H3) for finer spatial resolution
- 📱 Build a Streamlit dashboard for real-time surge zone visualization
- 🔁 Deploy with a Celery + Redis scheduler for automated weekly retraining

---

## 🙋‍♂️ Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

⭐ **If you found this project helpful, please give it a star!**
