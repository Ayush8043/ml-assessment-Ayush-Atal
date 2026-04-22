# 📊 Business Analysis Report

## 🎯 Scenario: Promotion Effectiveness at a Fashion Retail Chain

A fashion retailer operates across multiple store types and uses various promotional strategies. The goal is to determine the most effective promotion for each store to maximize items sold.

---

# 🔹 B1. Problem Formulation

## (a) Machine Learning Formulation

### Target Variable
- **items_sold** (number of items sold per store per month)

### Input Features
- Store: store_size, location_type, competition_density  
- Customer: footfall, demographics  
- Promotion: promotion_type  
- Time: month, festival, weekend  

### Type of Problem
- **Supervised Learning – Regression**

### Justification
- Target is continuous (items sold)
- Historical labeled data is available
- Goal is to predict quantity, not category

---

## (b) Why Items Sold is Better than Revenue

### Problem with Revenue
- Affected by pricing and discounts  
- High revenue ≠ high demand  

### Why Items Sold is Better
- Direct measure of demand  
- Reflects promotion effectiveness  
- Less distorted by pricing  

### Key Principle
Choose a target variable that directly aligns with the business objective.

---

## (c) Alternative Modelling Strategy

### Problem with Global Model
- Ignores regional differences  
- Assumes same behavior across all stores  

### Recommended Approach
- Location-based models (urban vs rural)  
- Cluster-based models  

### Justification
Different stores respond differently to promotions, so segmentation improves accuracy.

---

# 🔹 B2. Data and EDA Strategy

## (a) Data Joining and Dataset Design

### Joining Strategy
- Transactions + Store → store_id  
- Transactions + Promotion → store_id + date  
- Transactions + Calendar → date  

### Final Dataset Grain
One row = one store per day

### Aggregations
- Total items_sold per day  
- Promotion applied  
- Footfall, basket size  
- Festival/weekend flags  

### Why Aggregation
- Reduces noise  
- Aligns with business decisions  
- Improves model stability  

---

## (b) Exploratory Data Analysis

### 1. Promotion vs Sales
- Chart: Boxplot  
- Insight: Identify best promotions  
- Impact: Feature importance / selection  

### 2. Time Series Trend
- Chart: Line plot  
- Insight: Seasonality  
- Impact: Add time-based features  

### 3. Store Type vs Sales
- Chart: Bar chart  
- Insight: Store differences  
- Impact: Segmented models  

### 4. Correlation Heatmap
- Insight: Feature relationships  
- Impact: Remove redundant features  

### 5. Promotion vs No Promotion
- Insight: Baseline vs uplift  
- Impact: Measure promotion effectiveness  

---

## (c) Handling Imbalance (80% No Promotion)

### Problem
- Model biased toward no-promotion  

### Solutions
- Resampling (over/under sampling)  
- Create feature: is_promotion  
- Use model weighting  
- Evaluate separately for promotion cases  

---

# 🔹 B3. Model Evaluation and Deployment

## (a) Train-Test Split

### Strategy
- Time-based split (train on past, test on future)

### Why Not Random Split
- Causes data leakage  
- Unrealistic performance  

---

### Evaluation Metrics

#### RMSE
- Measures large errors  
Important for avoiding big forecasting mistakes  

#### MAE
- Measures average error  
Easy to interpret (units off by X items)  

#### R²
- Explains variance  
Measures model strength  

---

## (b) Explaining Model Decisions

### Scenario
- December → Loyalty Bonus  
- March → Flat Discount  

### Explanation
- December:
  - Festival season  
  - High engagement → loyalty works  

- March:
  - Lower demand  
  - Discounts drive sales  

### Method
- Use feature importance  
- Analyze seasonal features  
- Use SHAP (optional)

### Communication
Explain in simple business terms.

---

## (c) Deployment Strategy

### Step 1: Save Model
import joblib  
joblib.dump(model, 'model.pkl')

### Step 2: Monthly Prediction
- Load model  
- Apply preprocessing  
- Predict items_sold  

### Step 3: Recommendation
- Try all promotions  
- Select highest predicted sales  

### Step 4: Monitoring
Track:
- RMSE / MAE over time  
- Prediction vs actual  

### Step 5: Retraining
Trigger retraining when:
- Error increases  
- Business patterns change  

---

## 🚀 Final Conclusion

Machine learning enables:
- Better promotion decisions  
- Improved customer targeting  
- Increased sales performance  

Organizations leveraging these insights gain a strong competitive advantage.
