# Bulty-Dolui-ML
Predicting NYC Traffic Volume and Time. A machine learning project that predicts traffic volume and congestion levels across NYC boroughs using features like borough, date, and time. Includes data preprocessing, EDA, regression and classification models (Linear Regression, Random Forest).

OBJECTIVES
Predict the traffic volume (Vol) at a given time and location.
Classify traffic conditions as High, Medium, or Low volume.
Understand the temporal and spatial patterns in NYC traffic data.

METHODOLOGY
Data Preprocessing:
Cleaned and standardized the dataset (handling missing values, encoding categorical features).
Extracted time-based features (year, month, day, hour, minute).
Exploratory Data Analysis (EDA):
Visualized traffic trends by borough and time of day.
Identified correlations among temporal and spatial features.
Modeling:
Built and compared Regression models (e.g., Linear Regression, Random Forest Regressor) for traffic volume prediction.
Implemented Classification models (e.g., Logistic Regression, Random Forest Classifier) for traffic level prediction.
Evaluated performance using metrics such as MAE, RMSE, R², Accuracy, and Precision.
Results & Insights:
Regression model accurately predicted traffic volumes with high R² scores.
Classification models achieved strong accuracy in identifying congestion levels.
Discovered clear peak-hour trends and borough-specific traffic behaviors.

TECHNOLOGIES USED
Python, Pandas, NumPy, Matplotlib, Seaborn
Scikit-learn (for modeling and evaluation)
Jupyter Notebook / Google Colab (for analysis and visualization)

DATASET
NYC Automated Traffic Volume Counts dataset (open public dataset).
Features include:
Boro, Yr, M, D, HH, MM, Street, fromSt, toSt, Vol

FUTURE ENHANCEMENTS
Incorporate weather and event data to improve prediction accuracy.
Deploy the model using Flask or Streamlit for real-time prediction.
