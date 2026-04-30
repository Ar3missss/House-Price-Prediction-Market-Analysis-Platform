# House Price Prediction & Market Analysis

**Aryan Pathania (Ar3missss)**

An end-to-end regression pipeline to predict residential property prices using a real-world dataset of 21,000+ sales records from King County, WA. Covers data cleaning, feature engineering, exploratory data analysis, model benchmarking, and Tableau dashboard delivery.

---

## Dataset

King County House Sales — available on Kaggle  
*https://www.kaggle.com/datasets/harlfoxem/housesalesprediction*

---

## Objectives

- What does the price distribution look like across the dataset?
- Which features correlate most strongly with house price?
- How do location, size, and grade affect property value?
- Does waterfront access or view rating significantly impact price?
- How do older vs newer properties compare in price?
- Can we build a regression model that accurately predicts house prices?
- Which model performs best — Linear Regression, Decision Tree, or Gradient Boosting?
- How much does log-transformation and feature scaling improve model performance?

---

## Tech Stack

- **Language** — Python
- **Data** — Pandas, NumPy
- **Visualisation** — Matplotlib, Seaborn, Tableau
- **Modelling** — Scikit-learn
- **Notebook** — Jupyter


## Key Findings

- Price is heavily right-skewed — log-transformation was applied to the target variable to improve model performance
- `grade` and `sqft_living` are the strongest price predictors, followed by `sqft_above` and `bathrooms`
- Waterfront properties average ~3x the price of non-waterfront homes despite being a binary feature
- View rating shows a steep positive relationship with price — rating 4 properties average above $1M
- Newer properties (age < 5 years) command the highest average prices; price generally decreases with age
- Spring and early summer (April–July) see the highest sales volume and slightly elevated prices
- Log-transformation of the target reduced baseline RMSE by ~18% compared to training on raw price

---

## Results

| Model                               | RMSE       | R² Score |
|-------------------------------------|------------|----------|
| Linear Regression (Baseline)        | ~$202,000  | ~0.69    |
| Linear Regression (Log-transformed) | ~$166,000  | ~0.75    |
| Decision Tree                       | ~$175,000  | ~0.73    |
| **Gradient Boosting**               | **~$138,000** | **~0.84** |

Gradient Boosting achieved the lowest RMSE across all test splits and was selected as the final model.

---

## How to Run

1. Clone the repository
2. Download the dataset from Kaggle and place it in the `data/` folder
3. Create the output directory: `outputs/house/`
4. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

5. Launch the notebook

```bash
jupyter notebook house-price-prediction.ipynb
```

---

## Tableau Dashboard

Model outputs and aggregated price trend data were exported to Tableau for interactive visualisation.  
Dashboards cover:

- Regional price distribution across King County zip codes
- Grade vs price breakdown by property type
- Seasonal sale volume and average price trends
- Predicted vs actual price scatter for model output review

Tableau Public link — [Add link]

---

