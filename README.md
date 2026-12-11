# Car Price Prediction with Machine Learning
**Oasis Infobyte SIP — Data Science, Task 3**

Predicts the selling price of a used car from its brand, age, mileage, fuel type, transmission and more.

## Dataset
CarDekho used-car data from Kaggle ("Vehicle dataset from cardekho"). Download the CSV and place it next to the notebook (set `DATA_FILE` in section 2).

## What the notebook does
1. Data cleaning: nulls, duplicates, inconsistent categories (e.g. `Petrol` vs `petrol `)
2. Feature engineering: `car_age` from year, `brand` from car name
3. EDA: price distribution, price vs fuel type (box plot), price vs car age (scatter)
4. One-Hot Encoding of categorical variables + correlation heatmap
5. 80/20 train/test split
6. Models: Linear Regression, Random Forest, Gradient Boosting
7. Metrics: MAE, RMSE, R²
8. Feature-importance chart for the best model

## Tech stack
Python, pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Car_Price_Prediction.ipynb
```

## Results
Add your results table and screenshots here after running the notebook.
