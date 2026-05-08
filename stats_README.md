# Statistical Analysis Projects — EMSE 6765 📊

> A collection of statistical analysis projects completed for EMSE 6765 — Data Analysis for Engineers and Scientists at George Washington University. Analyses were performed using Minitab and Microsoft Excel.

---

## Academic Context

| | |
|---|---|
| **Institution** | George Washington University — School of Engineering and Applied Sciences |
| **Course** | EMSE 6765 — Data Analysis for Engineers and Scientists |
| **Term** | Fall 2025 |
| **Author** | Mimosa Chapananga |
| **Tools Used** | Minitab, Microsoft Excel |

---

## Projects

### 1. Principal Component Analysis — U.S. City Quality of Life 🏙️

**File:** `Principal_Component_Analysis_Project_Mimosa.pdf`

Applies PCA to summarize nine quality-of-life dimensions across major U.S. metropolitan areas, identifying the key underlying components that differentiate cities.

**Dataset:** Nine quality-of-life ratings per U.S. city — Climate, Housing, Health Care, Crime, Transportation, Education, Arts, Recreation, Economics

**Key Results:**
- Three principal components retained (Kaiser's Rule + Scree Plot), explaining **64% of total variance**
- **PC1** — Overall quality-of-life index (health care, education, arts vs. crime and housing)
- **PC2** — Community & social conditions vs. economic/recreational strength
- **PC3** — Climate–economy trade-off
- Bartlett's sphericity test confirmed PCA was appropriate for the dataset

---

### 2. Fuel Economy Analysis — Multiple Linear Regression 🚗

**File:** `Updated_Report_Mimosa_Chapananga_Regression_Analysis.pdf`

Multiple linear regression analysis predicting vehicle fuel efficiency (log MPG) from vehicle characteristics, with full diagnostic validation and forecasting.

**Dataset:** 105 vehicle observations (2005–2017) — MPG, weight, horsepower, displacement, acceleration, model year

**Final Model:**
```
log(MPG) = 40.2 − 0.000146·weight − 4.157·accel − 0.01914·year + 0.002068·(accel × year)
```

**Key Results:**
- R² = 89.65%, Adjusted R² = 89.23%
- Acceleration × Year interaction term was significant (p < 0.001)
- All regression assumptions met: normality (p > 0.25), homoscedasticity, independence (Durbin–Watson = 1.97)
- Predicted MPG = 35.07 for a specified vehicle with 95% prediction interval [29.92, 47.97]

---

## Repository Structure

```
statistical-analysis-emse6765/
├── Principal_Component_Analysis_Project_Mimosa.pdf
├── Updated_Report_Mimosa_Chapananga_Regression_Analysis.pdf
└── README.md
```

---

## Acknowledgements

Projects completed as part of EMSE 6765 — Data Analysis for Engineers and Scientists at George Washington University, Fall 2025.
