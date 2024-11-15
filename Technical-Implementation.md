## Repository Structure
```
Group-20/
    ├── data/
    │   ├── email_data/
    │   │   ├── email_a.csv
    │   │   ├── email_a_features.json
    │   │   ├── email_b.csv
    │   │   ├── email_b_features.json
    │   │   └── mutually_exclusive.txt
    │   ├── Bank_Personal_Loan_Modelling.csv
    │   ├── Churn_Modelling.csv
    │   ├── Combined_dataset.csv
    │   ├── digital_marketing_campaign_dataset.csv
    │   ├── features.json
    │   ├── reviews_for_classification.csv
    │   ├── test.csv
    │   ├── test_Data.csv
    │   ├── train.csv
    │   └── train_data.csv
    ├── group_A/
    │   ├── DSA3101 BQ3/
    │   │   └── predict_customer_churn.py
    │   ├── models/
    │   │   └── real_time_segmentation.pkl
    │   ├── segmentation_analysis/
    │   │   ├── balance.py
    │   │   ├── campaign_data_analysis.py
    │   │   ├── campaign_model_evaluation.py
    │   │   ├── characteristic_visualization.py
    │   │   ├── clustering_modeling.py
    │   │   ├── data_prep.py
    │   │   ├── real_time_evaluation.py
    │   │   ├── segment_corr.py
    │   │   └── segmentation_analysis.py
    │   ├── templates/
    │   │   ├── home.html
    │   │   └── style.css
    │   ├── Bonus qn 2 Real-Time Segmentation.ipynb
    │   ├── Bonus qn 3 Predict Customer Churn.ipynb
    │   ├── Draft Answer.docx
    │   ├── bonus_question1.2.py
    │   ├── bonus_question1.py
    │   ├── dashboard_main.py
    │   ├── draft description.docx
    │   └── segmentation with campaign numerical.ipynb
    ├── group_B/
    │   ├── DSA3101_Q1/
    │   │   ├── recommendation_models/
    │   │   │   ├── cd_account_xgb_classifier_0.pkl
    │   │   │   ├── contact_encoder.pkl
    │   │   │   ├── default_encoder.pkl
    │   │   │   ├── education_encoder.pkl
    │   │   │   ├── features.json
    │   │   │   ├── job_encoder.pkl
    │   │   │   ├── loan_xgb_classifier_0.pkl
    │   │   │   ├── martial_encoder.pkl
    │   │   │   ├── month_encoder.pkl
    │   │   │   ├── poutcome_encoder.pkl
    │   │   │   ├── scaler.pkl
    │   │   │   ├── securities_xgb_classifier_0.pkl
    │   │   │   └── term_deposit_xgb_classifier_0.pkl
    │   │   ├── .DS_Store
    │   │   ├── Recommendation_System_notebook.ipynb
    │   │   └── recommendation_system.py
    │   ├── DSA3101_Q2/
    │   │   ├── sample_email_json/
    │   │   │   ├── email_a_initial.csv
    │   │   │   ├── email_a_initial_features.json
    │   │   │   └── email_b_initial_features.json
    │   │   ├── dynamic_email.py
    │   │   └── email_campaign_adjustment_final.ipynb
    │   ├── DSA3101_Q3/
    │   │   ├── data/
    │   │   │   ├── .DS_Store
    │   │   │   └── digital_marketing_campaign_dataset.csv
    │   │   ├── Models/
    │   │   │   ├── .DS_Store
    │   │   │   ├── gradient_boosting_model_Email.pkl
    │   │   │   ├── gradient_boosting_model_PPC.pkl
    │   │   │   ├── gradient_boosting_model_Referral.pkl
    │   │   │   ├── gradient_boosting_model_SEO.pkl
    │   │   │   ├── gradient_boosting_model_Social Media.pkl
    │   │   │   ├── linear_regression_model_Email.pkl
    │   │   │   ├── linear_regression_model_PPC.pkl
    │   │   │   ├── linear_regression_model_Referral.pkl
    │   │   │   ├── linear_regression_model_SEO.pkl
    │   │   │   ├── linear_regression_model_Social Media.pkl
    │   │   │   ├── random_forest_model_Email.pkl
    │   │   │   ├── random_forest_model_PPC.pkl
    │   │   │   ├── random_forest_model_Referral.pkl
    │   │   │   ├── random_forest_model_SEO.pkl
    │   │   │   ├── random_forest_model_Social Media.pkl
    │   │   │   └── random_forest_model_overall.pkl
    │   │   ├── .DS_Store
    │   │   ├── DSA3101_q3.ipynb
    │   │   └── roi.py
    │   ├── synthetic_data_model/
    │   │   ├── cd_account_random_forest_0.pkl
    │   │   └── securities_random_forest_0.pkl
    │   ├── .DS_Store
    │   ├── Email_Campaign_Adjustment.ipynb
    │   ├── ROI.ipynb
    │   └── product_synthetic_generation.ipynb
    ├── image/
    │   ├── Cluster_Model_Comparison.png
    │   ├── CustomerChurnGradientBoostingModelEvaluation.png
    │   ├── Gradient Boosting_confusion.png
    │   ├── KNN_confusion.png
    │   ├── Kmeans_PCA.png
    │   ├── Kmeans_Silhouette_Score_pattern.png
    │   ├── Logistic Regression_confusion.png
    │   ├── PredictCustomerRentention_ShorterVer.png
    │   ├── Production_ownership.png
    │   ├── Random Forest_confutsion.png
    │   ├── Recency.png
    │   ├── SVM_confusion.png
    │   ├── Transaction_Amount.png
    │   ├── Transaction_Frequency.png
    │   ├── campaign_feature_importance.png
    │   ├── characteristic_corr.png
    │   ├── churn_risk_histogram.png
    │   ├── confusion.png
    │   ├── duration_against_subscription.png
    │   ├── elbow15.png
    │   ├── elbow40.png
    │   ├── feature_importance.png
    │   ├── name_ROC.png
    │   ├── num_corr.png
    │   ├── num_distribution.png
    │   ├── poutcome_summary_table.png
    │   ├── predict_customer_churn_high_risk_customers.png
    │   ├── real_time_segmentation_confusion.png
    │   ├── real_time_segmentation_importance.png
    │   └── shap_summary.png
    ├── src/
    │   ├── recommendation_models/
    │   │   ├── cd_account_xgb_classifier_0.pkl
    │   │   ├── contact_encoder.pkl
    │   │   ├── default_encoder.pkl
    │   │   ├── education_encoder.pkl
    │   │   ├── features.json
    │   │   ├── job_encoder.pkl
    │   │   ├── loan_xgb_classifier_0.pkl
    │   │   ├── martial_encoder.pkl
    │   │   ├── month_encoder.pkl
    │   │   ├── poutcome_encoder.pkl
    │   │   ├── scaler.pkl
    │   │   ├── securities_encoder.pkl
    │   │   ├── securities_xgb_classifier_0.pkl
    │   │   ├── term_deposit_encoder.pkl
    │   │   ├── term_deposit_gradient_boosting_0.pkl
    │   │   └── term_deposit_xgb_classifier_0.pkl
    │   ├── roi_models/
    │   │   └── random_forest_model_overall.pkl
    │   ├── segmentation_models/
    │   │   └── real_time_segmentation.pkl
    │   ├── static/
    │   │   ├── app.js
    │   │   └── style.css
    │   ├── templates/
    │   │   ├── base.html
    │   │   ├── campaign.html
    │   │   ├── dashboard.html
    │   │   ├── dynamic_email.html
    │   │   ├── dynamic_email_result.html
    │   │   ├── home.html
    │   │   ├── predict.html
    │   │   ├── recommendation.html
    │   │   ├── result.html
    │   │   └── roi.html
    │   ├── .DS_Store
    │   ├── __init__.py
    │   ├── dynamic_email.py
    │   ├── main.py
    │   ├── predict_customer_churn.py
    │   ├── recommendation_system.py
    │   └── roi.py
    ├── .DS_Store
    ├── .Rhistory
    ├── Dockerfile
    ├── README.md
    ├── data_dictionary.xlsx
    ├── email_marketing_campaigns_with_demographics.csv
    ├── project_wiki.md
    └── requirements.txt
```


## Setup Instructions
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/huangchaohung/Group-20.git
   cd Group-20
   ```

2. **Install Python Dependencies**:  
   This project uses Python 3.11+. It's recommended to set up a virtual environment:
   ```bash
   python3 -m venv env
   source env/bin/activate  # On Windows use `env\Scripts\activate`
   pip install -r requirements.txt
   ```

3. **Run the Project**:  
   Once dependencies are installed, you can execute the primary scripts using:
   ```bash
   python main.py
   ```

## Dependency Management
- ﻿Flask==3.0.3
- Werkzeug==3.1.3
- pandas==2.2.2
- numpy==2.1.0
- scikit-learn==1.5.1
- matplotlib==3.9.2
- xgboost==2.1.2

## Code Style Guide Adherence
- Follows PEP8 and internal coding standards.