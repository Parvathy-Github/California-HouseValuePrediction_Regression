# === Create README.md ===
readme = """# California Housing Price Prediction using Regression Models

## Project Overview
Predict median house value (MedHouseVal) for California block groups using multiple regression models:
Linear Regression, Decision Tree, Random Forest, Gradient Boosting, and SVR. 
Workflow: data loading, EDA, scaling (StandardScaler for LR & SVR), model training, evaluation, 5-fold CV, and tuning.

## Dataset
Source: sklearn.datasets.fetch_california_housing  
Samples: 20,640  
Features (X): MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude  
Target (y): MedHouseVal (in $100k units)

## Preprocessing & EDA
- No missing values; all features numeric
- Distributions: many right-skewed features (AveRooms, AveBedrms, Population, AveOccup)
- Boxplots show genuine outliers (kept)
- Scaling: StandardScaler applied via Pipelines for LR and SVR only (tree models are scale-invariant)

## Models
- LinearRegression (with StandardScaler)
- DecisionTreeRegressor
- RandomForestRegressor
- GradientBoostingRegressor
- SVR (with StandardScaler)

## Metrics
Evaluated with MSE, MAE, R² on 80/20 train/test + 5-fold CV.

## Results (your run)
Baseline (test set):
- RandomForest:   R² ≈ 0.805,  MSE ≈ 0.255, MAE ≈ 0.328
- GradientBoosting: R² ≈ 0.776, MSE ≈ 0.294, MAE ≈ 0.372
- SVR:            R² ≈ 0.728,  MSE ≈ 0.357, MAE ≈ 0.399
- DecisionTree:   R² ≈ 0.622,  MSE ≈ 0.495, MAE ≈ 0.455
- LinearRegression: R² ≈ 0.576, MSE ≈ 0.556, MAE ≈ 0.533

Cross-validation (5-fold, mean R²): RF ≈ 0.810, GB ≈ 0.788, SVR ≈ 0.742, DT ≈ 0.616, LR ≈ 0.601

Tuning:
- Best RF params: n_estimators=200, max_depth=None, min_samples_split=2, min_samples_leaf=2  
  Tuned RF: R²=0.8061, MSE=0.2540, MAE=0.3259
- Best GB params (example): n_estimators=200, learning_rate=0.05, max_depth=3, subsample=0.8  
  Tuned GB: R²=0.8270, MSE=0.2266, MAE=0.3180

## Conclusion
The tuned Gradient Boosting Regressor achieved the best performance (R²≈0.827), 
outperforming Random Forest and other models. Tree-based ensembles capture non-linear relationships 
and are robust to skew/outliers present in this dataset.

## How to Run
pip install scikit-learn pandas matplotlib seaborn  
Open `california_housing_regression.ipynb` in Colab or Jupyter and run cells.

## Files
- california_housing_regression.ipynb (notebook)
- README.md (this file)
- requirements.txt (minimal dependencies)
"""
with open("README.md", "w", encoding="utf-8") as f:
    f.write(readme)

# === Minimal requirements (pin if you prefer exact versions) ===
reqs = """pandas
scikit-learn
matplotlib
seaborn
"""
with open("requirements.txt", "w", encoding="utf-8") as f:
    f.write(reqs)

print("README.md and requirements.txt written to current folder.")
