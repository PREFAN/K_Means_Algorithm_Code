# K_Means_Algorithm_Code
Customer Segmentation using K-Means Clustering

This project applies K-Means Clustering, an unsupervised machine learning algorithm, to segment mall customers based on their Annual Income and Spending Score. The goal is to identify distinct customer groups that can help businesses better understand customer behavior and support targeted marketing strategies.

Project Overview

Customer segmentation is an important business analytics technique used to group customers with similar purchasing behavior. In this project, the Mall Customers dataset is analyzed and clustered into meaningful segments using K-Means Clustering.

The analysis includes:

Data loading and exploration
Feature selection for clustering
Data scaling using StandardScaler
Determining the optimal number of clusters using the Elbow Method
Applying K-Means Clustering
Visualizing customer segments
Interpreting cluster characteristics
Features
Exploratory Data Analysis (EDA)
View dataset structure, summary statistics, and dimensions
Inspect data types and missing values
Feature Selection
Uses:
Annual Income (k$)
Spending Score (1-100)
Data Preprocessing
Standardizes features with StandardScaler to improve clustering performance
Elbow Method
Identifies the optimal number of clusters by plotting inertia values for k = 1 to 10
K-Means Clustering
Segments customers into 5 clusters based on purchasing behavior
Cluster Visualization
Scatter plot showing customer groups with color-coded clusters
Cluster Analysis
Displays average Age, Annual Income, and Spending Score for each cluster
Technologies Used
Python
Pandas – data loading and analysis
NumPy – numerical operations
Scikit-learn
StandardScaler
KMeans
Matplotlib – plotting
Seaborn – data visualization support
Dataset
File: Mall_Customers.csv
The dataset contains customer information such as:
Customer ID
Gender
Age
Annual Income (k$)
Spending Score (1-100)
Workflow
Load and inspect the mall customer dataset
Select income and spending score as clustering features
Scale the features for balanced clustering
Use the Elbow Method to determine the best value of k
Train the K-Means model with the chosen number of clusters
Assign cluster labels to customers
Visualize the customer segments
Analyze average characteristics of each segment
Business Value

This project can help businesses:

Identify high-value customers
Detect low-spending or budget-conscious groups
Design targeted marketing campaigns
Improve customer relationship management
Support data-driven business decisions
Example Output
Elbow Method Plot to determine the optimal number of clusters
Cluster Scatter Plot showing customer segments
Cluster Summary Table with average customer attributes per segment
