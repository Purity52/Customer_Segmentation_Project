# Customer_Segmentation_Project
#### Project Overview
This project applies customer segmentation techniques on a retail dataset to uncover patterns in customer behavior. Using unsupervised learning methods, the goal is to analyze customer demographics and spending patterns to identify distinct customer groups. These insights can help businesses design targeted marketing strategies and improve decision-making.


#### Project Workflow
#### 🧹 Data Exploration & Cleaning

- Count unique values per column and list the top 10 most frequent values in categorical fields
- Check for zero or negative values in numeric columns
- Create new categorical features from numeric data (using conditional statements)
- Rename selected columns for clarity

#### 🏗️ Feature Engineering
- Scale numeric columns (to ensure equal contribution in models)
- Compute average income in relation to gender
- Calculate max, min, and mean for numeric columns per group
- Create new ratio features (e.g., income-to-age)
- Add flags and calculate averages for specific conditions
- Compute correlations between numeric features

#### 📊 Exploratory Data Analysis (EDA)

- Identify which gender has a higher average spending score
- Create a pivot table by age group and gender for average spending
- Visualize relationships with plots:
- Scatter plot: Annual Income vs Spending Score
- Boxplot: Spending score grouped by age bins

#### 🔎 Dimensionality Reduction

- Apply PCA on standardized income and spending features
- Plot explained variance ratio
- Create scatter plot of PCA components
- Apply t-SNE to visualize nonlinear customer structures

#### Key Learning Outcomes

- Acquired hands-on experience in data cleaning and preprocessing
- Learned practical approaches for handling missing values and outliers
- Applied feature engineering techniques to convert raw data into meaningful categories
- Prepared and structured data for effective customer segmentation analysis

#### Project Significance

Understanding customer behavior is vital for any business that wants to grow and remain competitive. By segmenting customers into groups with shared characteristics, companies can:

- Run marketing campaigns that are more focused and cost-effective
- Offer personalized experiences that boost satisfaction and loyalty
- Adjust products and services to meet the needs of different customer groups

Through this project, I was able to apply unsupervised learning techniques to retail data and show how raw information can be turned into practical insights that support smarter business decisions.
