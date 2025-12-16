# IMDB Movie Score Prediction

## Project Overview
This project focuses on predicting IMDB movie ratings using machine learning techniques applied to structured tabular data.  
The goal was to understand which factors most strongly influence movie ratings and to compare the performance of multiple predictive models.

The project covers the full data analysis workflow, from data cleaning and exploratory analysis to model training, evaluation, and interpretation.

---

## Dataset
- Over **5,000 movies**
- **28 features**, including:
  - Budget
  - Gross revenue
  - User reviews
  - Genres
  - Release year
  - Additional metadata

To ensure comparability across years, monetary variables were **normalized using GDP-based adjustments**.

---

## Methodology

### Data Preparation
- Cleaned missing and inconsistent values
- Normalized numerical features
- Adjusted budget-related features for inflation using GDP indices
- Performed exploratory data analysis (EDA) to understand feature distributions and relationships

### Models Evaluated
The following models were trained and compared:

- Lasso Regression  
- K-Nearest Neighbors (KNN)  
- Support Vector Regression (SVR)  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  

### Model Evaluation
- Applied **cross-validation**
- Performed **hyperparameter tuning**
- Compared models based on predictive performance
- Analyzed **feature importance** to interpret results

---

## Results
- **Gradient Boosting and XGBoost** achieved the best predictive performance
- Key predictors included:
  - Budget (after normalization)
  - Number of user reviews
  - Genre-related features
- Feature importance analysis provided interpretable insights into rating drivers

---

## Files in This Repository
- `Final_Project_IMDB.html` – Full project report with code, analysis, and visualizations  
- (Optional) `notebook.ipynb` – Jupyter notebook used for development  
- `README.md` – Project description

---

## How to View the Project
### Option 1 (Recommended)
View the full interactive report directly in your browser:

👉 **Live HTML Report:** *https://or163.github.io/imdb-movie-score-prediction/IMDB_Rating_prediction.html*

### Option 2
Download `IMDB_Rating_prediction.html` and open it locally in a browser.

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

---
