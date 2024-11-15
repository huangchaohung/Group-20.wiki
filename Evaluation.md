## Evaluation of Model Performance Against Business Objectives
The models were evaluated to ensure they meet the business objectives of increasing customer engagement and conversion rates. Key performance metrics used for evaluation include:

- **Accuracy**: Provides an overall measure of correct predictions.
- **F1 Score**: Used as a balanced metric to evaluate both precision and recall, especially important given the potential class imbalance.
- **Recall**: Measures the ability of the model to capture all true positive cases, ensuring maximum reach in marketing campaigns.
- **Precision**: Indicates the proportion of correct positive predictions, which is essential to reduce false positives in targeted recommendations.

These metrics demonstrated that the chosen models, particularly those using SMOTE for class balance, effectively aligned with business objectives, showing improvements in engagement and conversion predictions.

## Model Comparison and Insights
A **Grid Search with Cross-Validation** was employed to optimize model parameters, and the **Standard Scaling** and **Pipeline** setup ensured consistent preprocessing across model training and testing.

- **Gradient Boosting Model**: Exhibited high F1 and accuracy scores, making it suitable for balanced performance.
- **Random Forest**: Provided strong precision and recall scores, with feature interpretability aiding in customer segmentation insights.

## Limitations of the Current Approach
- **Class Imbalance**: While SMOTE helps balance classes, it may introduce synthetic data noise, potentially impacting model robustness.
- **Dependence on Static Features**: The models might underperform if customer behaviors change frequently, as they rely on historical data without time-series analysis.

## Suggestions for Model Improvements
- **Implement Real-Time Model Updates**: Dynamic updates based on new customer data could improve accuracy.
- **Incorporate Additional Data**: Time-based features could be added for a temporal perspective on customer behaviors.

## Code Snippet for Model Evaluation

```python
from sklearn.metrics import accuracy_score, f1_score, recall_score, precision_score
from imblearn.over_sampling import SMOTE

def model_pipeline(X, y, model, param_grid=None):
    smote = SMOTE(random_state=3101)
    X_resampled, y_resampled = smote.fit_resample(X, y)
    
    # Define pipeline and grid search for parameter tuning
    pipeline = Pipeline([('scaler', StandardScaler()), ('model', model)])
    if param_grid:
        grid_search = GridSearchCV(pipeline, param_grid, cv=10, scoring='accuracy')
        grid_search.fit(X_resampled, y_resampled)
        best_pipeline = grid_search.best_estimator_
    else:
        best_pipeline = pipeline.fit(X_resampled, y_resampled)

    # Metrics on test data
    y_pred = best_pipeline.predict(X_test)
    metrics = {
        "accuracy": accuracy_score(y_test, y_pred),
        "f1 Score": f1_score(y_test, y_pred, average="macro"),
        "recall": recall_score(y_test, y_pred, average="macro"),
        "precision": precision_score(y_test, y_pred, average="macro"),
    }
    return metrics
```
### Further Analysis and Visuals
For a more detailed evaluation, please refer to the [Model Evaluation Section in the Notebook]([link/to/notebook](https://github.com/huangchaohung/Group-20/edit/main/project_wiki.md)).