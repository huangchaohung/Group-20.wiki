This section consists of all business questions for subgroup A. It demonstrates the segmentation of customers and subsequent investigation into customers' behaviour and preference across different segments (Question 1&3). Then it explores the key factors influencing customer engagement with our marketing campaigns (Question 2). 

## Question 1 & 3: How to effectively segment our customers based on their banking behavior and preferences? What are the unique characteristic in behavior and preferences across different customers?

## Data Preparation
### Feature Selection
The segmentation should be based on customer banking behavior and preference in banking services and products, so only relevant features including transaction history, recency, average amount and product ownership information are selected as the dataset for this section.

### Data Preprocessing
Clustering models are often based on Euclidean distance, so feature scaling matters to ensure the clustering is not dominated by particular features. Categorical values are binary so binary encoding are applied.

### Correlation Analysis
<img src="image/characteristic_corr.png" alt="Clustering correlation"/>
Results show low correlation for most features except a weak correlation between transaction frequency and recency. This weak correlation is due to the fact that more frequent transaction may indicate more recent account activity.

## Modeling
### Modeling Techniques Considered
For customer segmentation, an unsupervised clustering model should be adopted. K-means clustering, Gaussian mixture, mean-shift, DBSCAN are considered

### Detailed Description of the Chosen Models
- **K-means**: Partitions data into a set number of clusters by minimizing the distance between points and their cluster centroids..
- **Gaussian Mixture**: Models data as a mixture of several Gaussian distributions, each representing a cluster.
- **Mean Shift**: Iteratively shifts data points toward areas of high density to form clusters. 
- **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**: Groups data points that are close in space while marking points in sparse regions as noise.

### Parametric Tuning
<img src="image/elbow40.png" alt="Elbow Method to 40"/> 
<img src="image/elbow15.png" alt="Elbow Method to 15"/>
<img src="image/Kmeans_Silhouette_Score_Pattern.png" alt="Silhouette Score Pattern"/> 
To determine the number of clusters, elbow method and Silhouette score analysis are adopted. From the graphs, we decided to choose seven as the optimal number of cluster - not more because it is impractical to have too many clusters for a real banking campaign. 

## Evaluation
### Performance Metrics
<img src="image/Cluster_Model_Comparison.png" alt="Comparison of Clustering Models"/> 
The best Silhouette score is compared among the models with maximum seven clusters. K-means model is selected for its good performance and interpretability. 

### Limitations
The model is sensitive to noise and outliners. If fed with new dataset with more outliners, the clustering may not perform as well. 

## Analytical Findings and Recommandations

### Segment Profiles
<img src="image/Kmeans_PCA.png" alt="Cluster PCA_0"/>
Each segment is described by unique behaviors and preferences, leading to specific engagement needs and marketing opportunities.
<img src="image/Transaction_Frequency.png" alt="Cluster diagram_0"/>
<img src="image/Product_ownership.png" alt="Cluster diagram_1"/>
<img src="image/Transaction_Amount.png" alt="Cluster diagram_2"/>

### Segment 0: Moderate Transaction Frequency, High Housing Loan Ownership
- **Characteristics**: 
  - Moderate transaction frequency and amount
  - Low recency, indicating recent but infrequent interactions.
  - High ownership of housing loans with no securities or CD accounts.
- **Insight**: This segment predominantly holds housing loans, which suggests a strong preference for long-term financial commitments.

- **Needs and opportunities**:
  - **Financial Planning**: Assistance with managing or refinancing housing loans could meet this segment’s primary needs.
  - **Loyalty Programs**: Reduced fees on other services or discounted rates on additional loans may enhance engagement and retention.
  - **Cross-Selling Potential**: Customers comfortable with loans might respond well to bundled products like insurance or high-limit credit cards.

---

### Segment 1: Low Transaction Activity, Low Product Ownership, High Housing Loan Ownership
- **Characteristics**: 
  - Lower transaction frequency and amount.
  - Higher recency, indicating recent but sporadic engagement.
  - High ownership of housing loans but minimal engagement with other products.
- **Insight**: Customers in this segment primarily own housing loans but show minimal engagement with other products, signaling limited product interest.

- **Needs and opportunities**:
  - **Re-Engagement Campaigns**: Highlight benefits of digital banking services or products like savings accounts to re-engage this segment.
  - **Educational Content**: Financial literacy materials on savings and basic financial management can increase understanding and comfort with more products.
  - **Customized Loan Offers**: Additional loan products with flexible terms or refinancing options can appeal to this segment's need for financial security.

---

### Segment 2: Minimal Product Ownership and Transactions
- **Characteristics**: 
  - Very low transaction frequency and amount.
  - Low engagement across all products.
- **Insight**: These customers may be new or minimally engaged, showing little interest in existing financial products, which suggests potential for relationship-building.

- **Needs and opportunities**:
  - **Onboarding to Basic Products**: Introducing entry-level accounts, such as basic savings or debit card products, to build initial relationships.
  - **Financial Literacy Campaigns**: Resources on budgeting, saving, and basic financial services to increase comfort and drive initial engagement.
  - **Incentives for Engagement**: Offer introductory incentives like waived fees or cashback to encourage use of more bank services.

---

### Segment 3: Moderate Transaction Frequency, Strong Product Ownership
- **Characteristics**: 
  - Moderate transaction frequency with significant securities account ownership.
  - Likely more financially savvy and interested in investment products.
- **Insight**: Customers in this segment exhibit a strong interest in investment-related products, demonstrating greater financial literacy and a preference for wealth management.

- **Needs and opportunities**:
  - **Investment Products**: This group may be interested in additional options like mutual funds, retirement accounts, or brokerage services.
  - **Wealth Management**: Advisory services to help diversify and grow their portfolio.
  - **Advanced Educational Content**: Seminars or online courses on investment strategies and market trends could increase loyalty.

---

### Segment 4: High Transaction Frequency and Amount, Limited Loan Engagement
- **Characteristics**: 
  - Highest transaction frequency and amount.
  - Limited ownership of housing loans.
- **Insight**: These customers prefer products offering liquidity and rewards rather than debt-based offerings, indicating a higher focus on active financial management.

- **Needs and opportunities**:
  - **Premium Banking Services**: Offering VIP banking services, relationship managers, and exclusive perks for high-activity customers.
  - **Reward Programs**: Incentives like cashback or fee discounts to acknowledge their high activity.
  - **Cross-Sell Loan Products**: Products such as personal loans or lines of credit to support liquidity management.

---

### Segment 5: High CD Account Ownership, Balanced in Housing Loans and Transaction Frequency
- **Characteristics**: 
  - High ownership of low-risk CD accounts, indicating a preference for stable investments.
  - Balanced engagement in housing loans and moderate transaction frequency.
- **Insight**: Customers in this segment prefer secure, low-risk products, indicating a focus on stability and long-term savings.

- **Needs and opportunities**:
  - **Low-Risk Investment Products**: Fixed deposits, government bonds, and retirement accounts tailored to their risk tolerance.
  - **Savings and Investment Advice**: Advice on diversifying with low-risk products to maintain engagement.
  - **Loyalty Programs**: Benefits for CD account holders to increase long-term commitment.

---

### Segment 6: Loan-Focused, Moderate Engagement
- **Characteristics**: 
  - Low to moderate transaction frequency, moderate transaction amounts.
  - High focus on loans with limited activity across other products.
- **Insight**: These customers are primarily oriented around loans, with limited engagement in other products, suggesting a preference for borrowing over saving or investing.

- **Needs and opportunities**:
  - **Specialized Loan Products**: Tailored offers that suit their loan-heavy profile, such as refinancing or bundling options.
  - **Engagement Strategies**: Targeted outreach to maintain engagement through personalized loan services.

---

## Real-time Customer Segmmentation
We also made a working prototype of a real-time customer segmentation function that takes in customer's banking behavior and preferences to classify the belonging segment. The prediction is trained by a gradient boost model and is highly accurate under train-test split. 
<img src="image/real_time_segmentation_confusion.png" alt="Real-time segmentaion"/>

We recommand the incorporation of this feature to give more customised services and campaigns. For further insights and visualizations, refer to the dashboard in the **[Jupyter Notebook](https://github.com/huangchaohung/Group-20/blob/main/src/main.py)**.

## Question 2: What are the key factors influencing customer engagement with our marketing campaigns?

## Data Preparation
### Feature Selection
All features related with campaigns are included, including both the banking behavior, product perferences above and the demographics of customers, and records of last campaign the bank conducted. The target predicting value is the 'y'-whether the customer engage in this campaign by subscribing to the term deposit.

### Data Preprocessing
Categorical columns with multiple possible values are preprocessed with one-hot encoding. Numberical columns are scaled for models that is sensitive to feature scales such as KNN while not applied for tree-based models. 

### Data Imbalance Treatment
The data is highly imbalanced with 1:5 NO to YES rate. Hence we applied SMOTE (Synthetic Minority Over-sampling Technique) to improve the performance of classifiers by balancing the class distribution. It is a technique used to address class imbalance by generating synthetic samples for the minority class. It works by selecting a minority class sample, finding its nearest neighbors, and creating new synthetic instances by interpolating between the original sample and its neighbors.

### Correlation Analysis
<img src="image/num_corr.png" alt="Classifier correlation"/>
In addition to the correlation in question 1&3, results show low correlation for most features except a moderate correlation between nunmber of days from last campaign and whether there is last campaign. This moderate correlation is due to the fact that only if there is a previous campaign, the number of days from that campaign can be positive.

## Modeling
### Modeling Techniques Considered
This is a supervised learning task that train a classifier to predict whether the campaign is going to be successful on certain customer. Models including Logistic Regression, Random Forest, Gradient Boosting, K-Nearest Neighbour and Support Vector Machine are considered. 

### Detailed Description of the Chosen Models
- **Logistic Regression**: A linear model for binary classification that predicts probabilities using the logistic function.
- **Random Forest**: An ensemble method that creates multiple decision trees and combines their predictions to reduce overfitting and improve accuracy.
- **Gradient Boosting**: An ensemble technique that builds models sequentially to correct errors from previous models, improving accuracy.
- **K-Nearest Neighbour**: A non-parametric classifier that assigns a data point to the majority class of its nearest neighbors.
- **Support Vector Machine**: A classification algorithm that finds the hyperplane that maximizes the margin between classes.

## Evaluation
### Performance Metrics
To evaluate the models' performance, the basic metrics including accuracy, precision, recall are examined, yet the difference among models is minimal due to the very imbalanced data - these metrics are misleadingly high since they may be high for the majority class but poor for the minority class. Hence the confusion matrix with true positive rate as well as the roc-auc score and curve are the major component to evaluate the chosen models. 

<img src="image/confusion.png" alt="Confusion"/>

The finally selected best performer is the gradient boost model. It has the highest accuracy, precision, recall, f1-score, and performance the best in the confusion matrix and the roc-auc score. 

<img src="image/name_ROC.png" alt="ROC"/>

## Analytical Findings

### Key Engagement Factors

<img src="image/campaign_feature_importance.png" alt="Campaign feature importance"/>

### 1. **Duration of Previous Contact**
   - **Explanation**: The duration of the contact between previous campaigns (measured in days) plays a crucial role in determining the effectiveness of future engagements. A shorter time frame between contacts typically results in higher engagement.
   - **Insights**: 
     - Longer durations between contacts may indicate diminished engagement due to customers forgetting or losing interest.
     - Follow-ups conducted within a shorter time frame (closer to the initial contact) tend to yield higher conversion rates, suggesting that timely follow-ups keep customers engaged and more likely to act.
   - **Implication**: 
     - The bank should consider optimizing the timing between follow-ups to ensure customers feel valued and are more likely to convert. Shortening the interval between communications, especially after initial contacts, can be beneficial.

### 2. **Outcome of Previous Contact (poutcome_success)**
   - **Explanation**: The outcome of past interactions with customers, particularly whether the previous campaign resulted in success (e.g., subscription or product adoption), significantly influences future engagement. Here is a table showing success rate:

<img src="image/poutcome_summary_table.png" alt="Poutcome table"/>

   - **Insights**: 
     - Customers who responded positively to previous campaigns (e.g., subscribing to a term deposit or engaging with an offer) are more likely to engage in subsequent campaigns.
     - Successful outcomes create a sense of trust and satisfaction, which leads to increased likelihood of continued interaction.
   - **Implication**: 
     - By analyzing past successful outcomes, the bank can replicate successful elements in future campaigns (such as the type of offer, timing, and customer segment). Additionally, customers who had positive past experiences may be ideal candidates for more personalized or advanced offers.

## Recommandation of metrics for tracking campaign effectiveness over time

To measure and optimize campaign effectiveness over time, we propose the following key metrics:

- **Conversion Rate**: Percentage of customers who take the desired action (e.g., subscription, product purchase). High conversion rates indicate effective messaging and targeting, while low rates suggest areas for improvement.
  
- **Engagement Rate by Cluster**: Evaluates response rates within specific segments (e.g., age groups, product holders). Tracking engagement across clusters allows us to identify which groups are most responsive to different types of campaigns.

- **Follow-Up Success Rate**: Measures the impact of re-engagement efforts on customers who were previously contacted. This metric helps evaluate the success of follow-up strategies and the effectiveness of maintaining ongoing communication with high-value customers.

- **Campaign ROI**: Calculating ROI for each campaign provides insights into the financial return on marketing investments, enabling the bank to allocate resources more effectively.

- **Churn Rate Reduction**: Reduction in churn rate among engaged customers demonstrates the long-term impact of effective campaigns, highlighting successful retention strategies.
