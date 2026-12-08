# chicago_pothole_resolution
Predicting how many days it takes the City of Chicago to fix a reported pothole, using 311 service request data. 
My role: Team lead and modeling lead. Built the linear regression baseline and the XGBoost model, presented the introduction and results, and demoed the interactive dashboard. 

Data: 
Source: Chicago Data Portal- 311 Service Requests (https://catalog.data.gov/dataset/311-service-requests-pot-holes-reported-historical)
Target: days from request creation to completion

Methods: 
Cleaning: Performed by teammate; removed duplicates and invalid dates, then calculated days to resolution. 
Feature engineering: one-hot encoded ward, police district, and community area
Modeling: Linear regression (baseline), XGBoost regressor
Evaluation: RMSE/ MAE/ R^2 on a held-out test set
Dashboard: interactive view of resolution times by ward and community area. 

Tools: Python, pandas, scikit-learn, XGBoost, Plotly/ streamlit/ dash. 

Team: John, Blaine, University of Texas at Arlington, ASDS 5302, Fall 2026.
