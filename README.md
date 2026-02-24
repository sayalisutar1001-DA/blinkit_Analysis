Blinkit Analysis 📊

Project Overview

This project performs an exploratory data analysis (EDA) on Blinkit sales data to uncover insights about product categories, fat content preferences, outlet performance, and overall sales trends.
The analysis focuses on data cleaning, aggregation, and visualization to support business decision-making.

Dataset

The dataset contains information about:
Product details (category, fat content, visibility, price)
Sales figures
Outlet characteristics (type, size, location)

Objectives

Clean and preprocess raw data
Handle missing and inconsistent values
Analyze sales distribution across categories and outlets
Identify customer preferences (e.g., low-fat vs regular products)
Generate actionable insights using visualizations

Key Insights

Low-fat products contribute ~64% of total sales, indicating strong customer preference for healthier options
Regular products contribute ~35% of total sales
Duplicate category values (e.g., Low Fat, LF, low fat) were standardized for accurate analysis
Null values were identified and removed to improve data quality
Certain outlet types and locations outperform others in total sales

Tools & Libraries Used

Python 
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook

Project Structure

Blinkit_Analysis.ipynb   # Main analysis notebook
README.md               # Project documentation


Install required libraries:
pip install pandas numpy matplotlib seaborn

Open the notebook:

jupyter notebook Blinkit_Analysis.ipynb
Run cells sequentially to reproduce the analysis
Results & Visualizations

The notebook includes:

Sales distribution charts
Category-wise and outlet-wise comparisons
Summary statistics and insights

Conclusion

This analysis highlights customer purchasing behavior and outlet performance, providing valuable insights for inventory planning,
marketing strategies, and business optimization for Blinkit.
