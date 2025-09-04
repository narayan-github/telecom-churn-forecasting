# 📊 Telecom Customer Churn & Revenue Forecasting

A comprehensive time series forecasting system that predicts customer growth, churn rates, and revenue trends using advanced machine learning models.

## 🎯 Project Overview

Built an end-to-end forecasting pipeline that transforms customer snapshot data into actionable business intelligence, achieving **4.43% MAPE accuracy** for strategic planning and customer retention optimization.

## 📈 Key Results

- **🏆 Best Model:** ARIMA(1,1,3) with 4.43% MAPE accuracy
- **📊 Forecast Horizon:** 12-month customer and revenue projections  
- **⚠️ Business Alert:** 18.1% customer decline forecast requiring immediate retention action
- **💰 Revenue Impact:** $415K monthly revenue projections

## 🛠️ Technical Approach

### Models Compared
- **ARIMA(1,1,3)** - Winner: 4.43% MAPE
- **LSTM Neural Network** - 5.34% MAPE  
- **Facebook Prophet** - 5.95% MAPE

### Feature Engineering
- **66+ Features** including lag variables, rolling statistics, and seasonal indicators
- Time series transformation from customer lifecycle data
- Business intelligence metrics (revenue per customer, growth rates)

### Tech Stack
```
Python | Pandas | NumPy | Matplotlib | Seaborn
Scikit-learn | Statsmodels | Prophet | TensorFlow
```

## 📊 Dashboard & Insights

Created executive dashboard featuring:
- ✅ Historical trends and future forecasts with confidence intervals
- ✅ Model performance comparison and accuracy metrics
- ✅ Revenue impact analysis and growth rate trends
- ✅ Strategic recommendations for customer retention

## 🚀 Business Impact

- **Early Warning System:** Detected customer decline trend 12 months ahead
- **Strategic Planning:** Enabled data-driven resource allocation decisions  
- **Retention Focus:** Identified peak churn periods and high-risk segments
- **Revenue Planning:** Provided accurate monthly revenue projections

## 📁 Repository Structure

```
├── Customer_Churn_Forecasting.ipynb    # Main analysis notebook
├── README.md                           # Project documentation  
├── requirements.txt                    # Python dependencies
└── data/                              # Dataset folder
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## 🔧 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/telecom-churn-forecasting.git
   cd telecom-churn-forecasting
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook Customer_Churn_Forecasting.ipynb
   ```

## 📊 Dataset

- **Source:** IBM Telco Customer Churn Dataset
- **Records:** 7,043 customers with 21 features
- **Time Range:** 72-month customer lifecycle analysis (2018-2024)
- **Target Variables:** Customer count, churn rates, revenue metrics

## 🎯 Key Features

- **Time Series Creation:** Converted customer snapshots to monthly business metrics
- **Multi-Model Pipeline:** Systematic comparison of statistical and ML approaches  
- **Business Intelligence:** Executive-ready dashboards and strategic recommendations
- **Production Ready:** Automated forecasting pipeline with monitoring capabilities

## 📈 Model Performance

| Model | MAE | RMSE | MAPE | Rank |
|-------|-----|------|------|------|
| ARIMA | 284.17 | 437.92 | **4.43%** | 🥇 |
| LSTM | 336.14 | **424.67** | 5.34% | 🥈 |
| Prophet | 374.26 | 527.05 | 5.95% | 🥉 |

## 💡 Key Insights

- **Market Maturation:** Growth transitioning from exponential to linear phase
- **Seasonal Patterns:** December peak for customer acquisition campaigns  
- **Pricing Pressure:** Average revenue per customer declining over time
- **Service Strategy:** Fiber adoption plateaued, requiring new value propositions

## 🔮 Future Enhancements

- [ ] Real-time data pipeline integration
- [ ] Customer segmentation forecasting
- [ ] Automated model retraining scheduler
- [ ] Interactive web dashboard deployment
- [ ] A/B testing framework for retention strategies

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **Star this repo if you found it helpful!** ⭐