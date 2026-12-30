Customer Segmentation Using K-Means Clustering
Project Overview
Customer Segmentation is a Machine Learning project that uses the K-Means Clustering Algorithm to group customers based on their annual income and spending behaviour.

The main objective of this project is to identify different customer segments and understand their purchasing patterns. These insights can help businesses improve their marketing strategies and customer engagement.

Objective
Understand and implement the K-Means Clustering algorithm.
Analyze customer data using Exploratory Data Analysis (EDA).
Identify customer groups based on Annual Income and Spending Score.
Apply feature scaling to improve clustering performance.
Determine the optimal number of clusters using the Elbow Method.
Evaluate clustering performance using the Silhouette Score.
Visualize and interpret customer segments.
Dataset Information
Dataset Name: Mall Customer Segmentation Data
Dataset File: Mall_Customers.csv
Dataset Source: Kaggle

Dataset Link:
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

Dataset Features
Column Name	Description
CustomerID	Unique customer identification number
Gender	Gender of the customer
Age	Age of the customer
Annual Income (k$)	Customer's annual income
Spending Score (1-100)	Spending score assigned to the customer
Technologies Used
Python
Jupyter Notebook / Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Project Workflow
1. Data Loading
Imported the required Python libraries.
Loaded the Mall Customer Segmentation dataset using Pandas.
Displayed the first five records.
2. Exploratory Data Analysis (EDA)
Checked dataset shape and information.
Analyzed missing values and duplicate records.
Generated descriptive statistics.
Studied Annual Income and Spending Score distributions.
Created histograms and box plots for data visualization.
3. Feature Selection
Selected the following features for customer segmentation:

Annual Income (k$)
Spending Score (1-100)
4. Feature Scaling
Applied feature scaling to standardize the selected features before clustering.

5. Elbow Method
Used the Elbow Method to identify a suitable number of clusters by analyzing the Within-Cluster Sum of Squares (WCSS).

6. K-Means Clustering
Trained the K-Means Clustering algorithm.
Grouped customers into different clusters.
Assigned cluster labels to customers.
7. Data Visualization
Created scatter plots to visualize customer groups and their cluster centroids.

8. Model Evaluation
Used the Silhouette Score to evaluate how well the customers were grouped into clusters.

9. Customer Segment Interpretation
Analyzed the identified customer groups based on their annual income and spending behaviour.

Expected Customer Segments
The clustering analysis helps identify customer categories such as:

Customer Segment	Annual Income	Spending Score
High Income - High Spending	High	High
High Income - Low Spending	High	Low
Low Income - High Spending	Low	High
Low Income - Low Spending	Low	Low
Moderate Customers	Moderate	Moderate
Note: These are general interpretations of customer segments, not verified cluster results.

Project Structure
ML-Skill/
│
└── Week-3-Customer-Segmentation/
    │
    ├── Week3_Customer_Segmentation.ipynb
    ├── Mall_Customers.csv
    └── README.md
How to Run the Project
Clone the repository:
git clone <your-github-repository-url>
Navigate to the project folder:
cd ML-Skill/Week-3-Customer-Segmentation
Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
Open Jupyter Notebook:
jupyter notebook
Open Week3_Customer_Segmentation.ipynb.

Run all cells to execute the customer segmentation analysis.
