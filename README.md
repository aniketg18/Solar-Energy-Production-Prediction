# ☀️ Solar Energy Production Prediction

## 📌 Overview
This project focuses on predicting annual solar energy production using machine learning techniques. The goal is to analyze key factors affecting energy output and build predictive models for accurate estimation.

---

## 🎯 Objective
- Predict annual solar energy production (kWh)
- Identify key factors influencing energy output
- Build and evaluate multiple machine learning models

---

## 📊 Dataset
- The dataset contains information about solar installations, including:
  - PV System Size (kWac)
  - Developer
  - County
  - Metering Method
  - Estimated Annual Energy Production

---

## 🔍 Exploratory Data Analysis (EDA)
- Analyzed data distribution, missing values, and duplicates
- Visualized relationships using:
  - Scatter plots
  - Correlation heatmap
  - Pairplots
- Identified a strong correlation between PV system size and energy production

---

## 🛠️ Data Preprocessing
- Removed irrelevant and high-missing-value features
- Handled missing values:
  - Developer → filled with "Unknown"
  - Metering Method → filled with most frequent value
- Reduced feature complexity by grouping less frequent categories
- Applied One-Hot Encoding for categorical variables
- Converted boolean values to numeric format

---

## 🤖 Model Building
Models implemented:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor

---

## ⚙️ Model Optimization
- Applied **Cross-Validation (5-Fold)** to evaluate model stability and generalization
- Performed **Hyperparameter Tuning (GridSearchCV)** on Random Forest:
  - Optimized parameters like `n_estimators`, `max_depth`, and `min_samples_split`
- Compared tuned and baseline model performance

---

## 📈 Model Evaluation
Evaluation metrics used:
- R² Score
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

### Key Results:
- Linear Regression achieved highest performance (R² ≈ 0.9998)
- Random Forest performed well but did not outperform Linear Regression
- XGBoost showed comparatively lower performance

---

## 🔍 Key Observations
- Strong linear relationship between PV System Size and energy production
- Model performance is highly influenced by a dominant feature
- Cross-validation confirmed model consistency across folds

---

## 🧠 Feature Importance
- PV System Size is the most influential feature
- Other features like Developer and County contribute minimally

---

## 🚀 Future Improvements
- Incorporate external factors such as weather data and panel efficiency
- Improve feature diversity to reduce dependency on a single feature
- Perform deeper model diagnostics and residual analysis

---

## 🧰 Tools & Libraries
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## 📌 Conclusion
This project demonstrates how machine learning can be used to predict solar energy production. While high accuracy is achieved, further improvements are needed to enhance model robustness and real-world applicability.

---

## 👤 Author
Aniket Gaikwad
