# Customer Segmentation Project – Mall_Customers Dataset

## Overview

This notebook provides a comprehensive workflow for segmenting mall customers using unsupervised learning techniques. It covers data exploration, preprocessing, feature engineering, visualization, dimensionality reduction, clustering, and interpretation of results.

## Workflow Steps

### 1. Data Exploration
- The dataset is loaded and its structure, column types, and missing values are examined.
- Key statistics (mean, median, quartiles) are calculated for numeric columns.

### 2. Feature Engineering
- Age and income are categorized into groups (e.g., Young, Adult, Senior; Low, Middle, High Income).
- The notebook checks for negative or zero values, ensuring data quality.
- Categorical and ratio features (e.g., income-to-age) are created to enrich analysis.

### 3. Aggregation & Group Analysis
- Average income and spending are computed by gender and age category.
- Spending scores are compared across age groups and genders using pivot tables.

### 4. Visualization
- Age distribution and average spending by gender are visualized.
- Relationships between income, spending, and age categories are explored with scatter and boxplots.
- Correlation heatmap highlights relationships between numeric features.

### 5. Dimensionality Reduction
- Numeric features are scaled for analysis.
- Principal Component Analysis (PCA) reduces dimensionality and visualizes explained variance.
- t-SNE provides a 2D embedding, revealing clusters in customer behavior.

### 6. Clustering
- The optimal number of clusters is determined using the elbow method and silhouette scores. Cluster assignments are visualized.
- Hierarchical clustering and cluster comparisons are performed.
- Each cluster’s average age, income, and spending score are reported.
- The effect of different random states on cluster assignments is tested.

### 7. Export
- The final dataset, including cluster labels, is saved as `customer_with_clusters.csv`.

## Key Findings

- The analysis reveals distinct customer segments based on age, income, and spending score. For example, clusters may represent high-income/high-spending customers versus low-income/low-spending ones.
- Gender and age categories show differences in average spending scores, with some groups spending more than others.
- The correlation heatmap highlights which numeric features are most related, guiding further analysis.
- t-SNE and PCA both reveal clusters, but t-SNE shows clearer separation, indicating strong local structure in the data.
- The elbow and silhouette methods suggest the best number of clusters for segmenting customers, improving marketing targeting.
- Each cluster’s average age, income, and spending score help understand the characteristics of different customer segments.
- Some clusters are much smaller than others, which may indicate niche customer groups.

## Recommendations

- **Targeted Marketing:** Use identified clusters to tailor marketing strategies for each segment, such as offering premium services to high-income/high-spending customers and loyalty programs to frequent spenders.

- **Customer Retention:** Focus retention efforts on clusters with high spending scores but lower income, as they may be more sensitive to pricing and promotions.
