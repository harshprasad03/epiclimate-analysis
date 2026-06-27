# Climate–Disease Lag Analysis in India

A comprehensive data science and statistical modelling project that investigates how climate variables influence the spread of major epidemic diseases across India.

The project analyzes district-level surveillance data from **791 districts** spanning **2009–2022** to identify delayed (lagged) effects of climate variables on disease outbreaks using epidemiological time-series modelling and spatial analysis.

---

## Project Overview

Climate plays a significant role in the transmission of infectious diseases, but its effects often appear weeks or months after exposure.

This project investigates these delayed relationships using:

- Time-series analysis
- Cross-Correlation Function (CCF)
- Negative Binomial Regression
- Distributed Lag Analysis
- Spatial Statistics
- Mixed Effects Models

The objective is to identify climate-driven disease patterns that can contribute to future early warning systems.

---

## Dataset

**Source**

EpiClim Dataset

Contains:

- Weekly disease surveillance records
- Climate observations
- 791 districts
- 36 Indian States and Union Territories
- Years: **2009–2022**

Diseases studied:

- Dengue
- Malaria
- Diarrhea
- Cholera
- Chikungunya

Climate Variables:

- Temperature
- Precipitation
- Leaf Area Index (LAI)

---

## Project Structure

```
climate_lag_project/

│
├── data/
│
├── notebooks/
│ ├── 01_data_cleaning.ipynb
│ ├── 02_time_series_analysis.ipynb
│ ├── 03_negative_binomial_models.ipynb
│ ├── 04_distributed_lag_analysis.ipynb
│ ├── 05_spatial_analysis.ipynb
│ ├── 06_model_validation.ipynb
│ └── ...
│
├── outputs/
│
├── report/
│
├── requirements.txt
│
└── README.md
```

---

## Methodology

The analysis pipeline consists of:

### Data Preprocessing

- Missing value handling
- Disease harmonization
- Monthly aggregation
- Outlier removal
- Feature engineering

### Exploratory Analysis

- Monthly seasonality
- STL decomposition
- Stationarity testing
  - Augmented Dickey-Fuller (ADF)
  - KPSS

### Time-Series Analysis

- Cross Correlation Function (CCF)
- Lag analysis (0–6 months)
- False Discovery Rate (FDR) correction

### Statistical Modelling

- Negative Binomial Regression
- Distributed Lag Analysis
- Lag-response curves

### Spatial Analysis

- District disease burden mapping
- Moran's I Spatial Autocorrelation
- Climate-zone comparison
- Mixed Effects Models

### Model Validation

- Residual diagnostics
- Sensitivity analysis
- Leave-One-Year-Out Cross Validation
- Train/Test evaluation

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- SciPy
- Statsmodels
- GeoPandas
- Matplotlib
- Seaborn
- Libpysal
- ESDA

---

## Key Results

### National-Level Findings

- Precipitation was the strongest climate predictor.
- Significant positive associations were found for:
  - Dengue
  - Chikungunya
  - Diarrhea
- Temperature showed disease-specific delayed effects.
- Semi-arid regions exhibited the longest climate-to-disease lag.

### Spatial Findings

- Disease burden varied substantially across Indian districts.
- No significant spatial clustering of optimal lag values was observed.

### Validation

- Dengue demonstrated the strongest predictive performance.
- Climate variables alone were insufficient for reliable outbreak prediction, indicating the need for additional demographic and epidemiological features.

---

## Sample Visualizations

You can include screenshots such as:

- Monthly Disease Trends
- Disease Seasonality Heatmap
- Forest Plot of Regression Coefficients
- Lag Response Curves
- India Disease Burden Map
- Climate Zone Comparison
- Mixed Effects Model Results

Store them in:

```
images/
```

Example:

```markdown
## Results

### Disease Seasonality

![Seasonality](images/seasonality.png)

---

### Lag Response Curves

![Lag Curves](images/lag_response.png)

---

### India Disease Burden

![Disease Map](images/disease_map.png)
```

---

## Future Improvements

- Full Distributed Lag Nonlinear Models (DLNM)
- Population-adjusted incidence analysis
- Integration of socioeconomic variables
- Machine learning-based forecasting
- Deep learning approaches for outbreak prediction
- Real-time climate-based early warning systems

---

## Author

**Harsh Prasad**

M.Sc. Data Science

Vellore Institute of Technology (VIT)

---

## Citation

If you use this repository for research or academic work, please cite the accompanying report.
