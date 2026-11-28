# AQHI_ONTARIO
## Deep Learning-Based Forecasting of the Air Quality Health Index (AQHI) in Toronto
**One-hour-ahead forecasting with LSTM, GRU, and CNN-LSTM models**

This capstone develops and evaluates a deep-learning framework for forecasting the Air Quality Health Index (AQHI) one hour ahead for downtown Toronto, Ontario, using historical hourly pollutant and meteorological observations from 2020–2025.

> **Scope:** Historical out-of-sample evaluation for one Toronto monitoring station. This is a research prototype, not a validated real-time public-health warning system.

### Highlights
- One-hour-ahead AQHI forecasting
- Comparison of LSTM, GRU, and CNN-LSTM
- 24-hour lookback sequences with 69 predictors per timestep
- Persistence baseline comparison
- Continuous AQHI regression and Ontario risk-category evaluation
- Seven-notebook reproducible workflow

### Results
| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| **GRU** | **0.0730** | **0.1103** | **0.9842** |
| CNN-LSTM | 0.0992 | 0.1430 | 0.9735 |
| LSTM | 0.1703 | 0.2151 | 0.9400 |
| Persistence baseline | 0.2699 | 0.4020 | 0.7907 |

**GRU AQHI risk-category accuracy: 96.57%.**

### Data Sources
- Air Quality Ontario: NO, NO₂, NOx, O₃, and PM₂.₅ at Toronto Downtown.
- Environment and Climate Change Canada: temperature, dew point, relative humidity, and station pressure at Toronto City.

### Workflow
1. Data acquisition
2. Data cleaning and integration
3. AQHI target construction and validation
4. Feature engineering and sequence construction
5. LSTM, GRU, and CNN-LSTM training
6. Independent time-series trend and seasonality analysis
7. Final model evaluation and reproducibility

### Technology
Python · Jupyter Notebook · TensorFlow/Keras · pandas · NumPy · scikit-learn · Matplotlib · Deep Learning · Time-Series Forecasting

### Repository Structure
```text
AQHI_ONTARIO/
├── README.md
├── requirements.txt
├── docs/
│   ├── AQHI_Toronto_Capstone_Report.pdf
│   └── AQHI_Toronto_Capstone_Presentation.pptx
├── notebooks/       # Add the seven project notebooks here
├── data/
│   ├── raw/         # Source data (check redistribution terms)
│   └── processed/
├── models/           # Saved models, if shared
└── results/
    ├── figures/
    └── metrics/
```

### Limitations
- Single monitoring station and Toronto context
- Historical test window only; no real-time deployment
- Operational validation, additional stations, and external evaluation are needed before public-health use

### Documentation
- [Capstone Report](docs/AQHI_Toronto_Capstone_Report.pdf)
- [Capstone Presentation](docs/AQHI_Toronto_Capstone_Presentation.pptx)

### Author
**Tiwalade Modupe Usman** · Post Graduate Diploma in Artificial Intelligence and Machine Learning · CIMT · 2026

Keywords: AQHI forecasting, air quality, Toronto, deep learning, LSTM, GRU, CNN-LSTM, time-series forecasting, environmental data science
