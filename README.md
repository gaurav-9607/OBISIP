Customer Segmentation Analysis

Project Overview

This project performs customer segmentation using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering on an online retail dataset.

Dataset

- Dataset: Online Retail.csv
- Original records: 541,909
- Records after removing missing CustomerID values: 406,829
- Records after removing duplicates: 401,604

Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Data Cleaning and Preparation

- Removed records with missing CustomerID values.
- Removed duplicate records.
- Converted InvoiceDate into datetime format.
- Calculated TotalAmount using Quantity × UnitPrice.

Analysis Performed

- Calculated Recency, Frequency, and Monetary values.
- Applied StandardScaler to scale RFM metrics.
- Used the Elbow Method to select the number of clusters.
- Applied K-Means clustering with 3 clusters.
- Visualized customer segments.
- Calculated customer counts and average RFM values for each cluster.

Business Recommendation

The company should use targeted marketing strategies for each customer segment to increase repeat purchases, strengthen customer relationships, and maximize revenue.

Project Files

- Customer_Segmentation_Analysis.ipynb
- Online Retail.csv
- Online Retail.xlsx
- README.md
