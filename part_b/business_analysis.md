# B1. Problem Formulation  8 marks

## (a) ML Problem Definition
In this problem, the goal is to predict how many items will be sold in a store under a given promotion.

The target variable is : items_sold, which represents the number of items sold in a store during a specific time period (for example, a month).

The input features can include:

Store-related features like store_size, location_type, and competition_density
Promotion-related features like promotion_type
Time-based features like month, year, is_weekend, and is_festival
Any historical sales or footfall data if available

This is a supervised learning regression problem because we are predicting a continuous numerical value (items_sold). The model will learn from past data and try to estimate future sales based on similar conditions.

## (b) Why items_sold is better than revenue
Although the company is currently using total revenue, I think items_sold is a better target variable for this problem.

Revenue can be misleading because it depends on pricing, discounts, and product mix. For example, if a store runs a heavy discount, the number of items sold may increase, but revenue per item may decrease. So revenue does not always reflect the true impact of a promotion.

On the other hand, items_sold directly measures customer response and demand, which is exactly what we want to optimize.

This highlights an important principle in machine learning:
the target variable should align with the actual business objective.
If we choose the wrong target, even a good model can give misleading results.

## (c) Better approach than one global model
Using a single model for all 50 stores might not work well because stores in different locations behave very differently.Instead of using a single global model, a better approach is to use a segmented or hierarchical modelling strategy.

A better approach would be:

Either build separate models for urban, semi-urban, and rural stores
Or include interaction features like (promotion_type x location_type)

This is because customer behavior, purchasing power, and promotion effectiveness can vary a lot across regions. A single model may average out these differences and miss important patterns


# B2. Data and EDA Strategy

## (a) Data joining and dataset design
The data comes in four tables: transactions, store attributes, promotion details, and calendar.

I would join them as follows:

Join transactions with store attributes using store_id
Join transactions with promotion data using promotion_type or promotion ID
Join transactions with calendar using transaction_date

After joining, I would aggregate the data to:

One row = one store per month

Before modelling, I would perform aggregations such as:

Total items_sold per store per month
Assign the promotion used in that month
Add calendar features like weekend and festival indicators

This level of aggregation matches the business decision, since promotions are planned monthly.

## (b) EDA Strategy
Before building any model, I would explore the data using the following analyses:

1. Promotion vs Sales

Plot: Boxplot or bar chart of items_sold by promotion_type
Purpose: To see which promotions perform better on average
Impact: Helps understand which promotions are generally effective

2. Location vs Sales

Plot: Compare sales across urban, semi-urban, and rural stores
Purpose: To check how location affects performance
Impact: Helps decide whether segmentation is needed

3. Time Trends

Plot: Line chart of sales over time
Purpose: To identify seasonality or trends
Impact: Justifies using features like month or festival flags

4. Correlation Analysis

Plot: Heatmap of numerical features
Purpose: To identify relationships between variables
Impact: Helps in feature selection and avoiding redundant features

## (c) Imbalance issue (80% no promotion)

This imbalance can cause the model to learn mostly from non-promotion data and underperform in predicting the impact of promotions.

To address this:
- Use stratified sampling or balanced training sets
- Assign higher importance (weights) to promotional data
- Perform separate analysis for promotional vs non-promotional periods

This ensures the model learns meaningful patterns related to promotions.


# B3. Model Evaluation and Deployment

## (a) Train-test split and evaluation
Since the data is time-based, I would not use a random split.

Instead:

Train on earlier data (e.g., first 2.5 years)
Test on recent data (e.g., last 6 months)

A random split would mix past and future data, which leads to data leakage and unrealistic performance.

For evaluation, I would use:

RMSE : penalizes large errors more
MAE :  gives average prediction error

In this business context:

RMSE helps identify large prediction mistakes
MAE helps understand average error in number of items sold

## (b) Explaining different recommendations

If the model recommends different promotions for the same store in different months, I would use feature importance to understand why.

For example:

In December, is_festival and month may have higher importance ,  leading to a loyalty-based promotion
In March, demand may be lower , discount-based promotion may work better

To explain this to the marketing team, I would:

Show feature importance charts
Compare key features across months
Explain how seasonality affects decisions

This makes the model more interpretable and builds trust.

## (c) Deployment process
For deployment, I would follow these steps:

1. Save the model

Save the trained pipeline using joblib or pickle

2. Monthly prediction

Collect new data for all stores
Apply the same preprocessing steps
Generate predictions for each promotion

Every month :-
New data -> Preprocessing -> Model -> Prediction -> Recommendation 

3. Recommendation

Choose the promotion that gives highest predicted items_sold for each store

4. Monitoring

Track RMSE and MAE over time
Monitor changes in data distribution (data drift)
Compare predicted vs actual values

5. Retraining

Retrain periodically (e.g., every few months)
Retrain when performance drops

occasionally :-
Old + New data -> Retrain model -> Replace old model






