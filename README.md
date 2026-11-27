
# Online Retail Data Analysis Project

## Data Scientist – Module 2 | Module-End Assignment

## 1. Project Overview

This project focuses on analyzing an Online Retail dataset to understand customer purchasing behavior, sales trends, and product performance.

The dataset contains information about customer transactions, product descriptions, quantities, unit prices, invoice dates, and countries.

Using Python libraries such as NumPy, Pandas, Matplotlib, and Seaborn, this project performs data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and data visualization to generate meaningful business insights.

## 2. Project Objectives

- Clean and preprocess real-world retail data.
- Handle missing values, duplicate records, and invalid data.
- Perform Exploratory Data Analysis (EDA).
- Create new features for better analysis.
- Analyze customer behavior and sales performance.
- Perform statistical analysis.
- Visualize sales trends using different charts.
- Generate actionable business insights.

## 3. Dataset Information

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset includes the following columns:

| Column Name | Description |
|---|---|
| InvoiceNo | Invoice number |
| StockCode | Product code |
| Description | Product description |
| Quantity | Quantity purchased |
| InvoiceDate | Date and time of purchase |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

## 4. Technologies and Tools Used

- Python

- NumPy
  
- Pandas
  
- Matplotlib
  
- Seaborn
  
- OpenPyXL
  
- Jupyter Notebook
  
- VS Code
  
- Git and GitHub

## 5. Project Workflow

### Task 1 – Data Import & Setup

- Import the dataset using Pandas
  
- Explore the dataset using head(), tail(), shape, and columns.
  
- Convert InvoiceDate into datetime format.

### Task 2 – Data Cleaning

- Handle missing CustomerID values.
  
- Remove duplicate records.
  
- Remove invalid negative quantities.
  
- Remove invalid or zero unit prices.

### Task 3 – Feature Engineering

- Create TotalPrice = Quantity × UnitPrice.
  
- Extract Year, Month, Day, and Hour from InvoiceDate.
  
- Create Customer Segment categories.
  
- Create Order Size categories.
  
- Classify Day Type (Weekday or Weekend).

### Task 4 – Data Exploration

- Perform descriptive statistical analysis.
  
- Analyze unique values and category distributions.
  
- Explore sales by country, month, and product.
  
- Use value_counts(), unique(), and groupby().

### Task 5 – Data Wrangling

- Aggregate sales data using groupby().
  
- Identify top customers.
  
- Identify top-performing countries.
  
- Sort and restructure the data for analysis.

### Task 6 – Statistical Analysis

Calculate the following statistical measures:

- Mean
  
- Median
  
- Mode
  
- Standard Deviation
  
- Variance
  
- Percentiles

Analyze Quantity, UnitPrice, and TotalPrice.

### Task 7 – Data Visualization

Create at least 8 visualizations using Matplotlib and Seaborn.

**Matplotlib:**

1. Line Chart

2. Bar Chart

3. Histogram

4. Box Plot

**Seaborn:**

5. Count Plot

6. Violin Plot

7. Heatmap

8. Pair Plot

### Task 8 – Business Insights

**Analyze the dataset to identify:**

- Top-performing country.
  
- Best sales month.
  
- Peak sales time.
  
- Customer purchasing behavior.
  
- High-value customers.
  
- Best-selling products.

Generate meaningful business recommendations based on the analysis.

### Task 9 – GitHub Implementation

- Create a structured project repository.
  
- Upload Python notebooks and project files.
  
- Maintain version control using Git.
  
- Publish the project on GitHub.

## 6. Project Folder Structure

Online_Retail_Analysis/
│
├── data/
│   ├── Online Retail.xlsx
│   └── cleaned_online_retail.csv
│
├── notebooks/
│   └── online_retail_analysis.ipynb
│
├── visualizations/
│   ├── monthly_sales.png
│   ├── country_sales.png
│   ├── sales_histogram.png
│   ├── sales_boxplot.png
│   ├── count_plot.png
│   ├── violin_plot.png
│   ├── correlation_heatmap.png
│   └── pair_plot.png
│
├── README.md
│
└── requirements.txt

## 7. Installation and Setup

### Step 1: Clone the Repository

git clone <your-github-repository-link>

### Step 2: Navigate to the Project Folder

cd Online_Retail_Analysis

### Step 3: Install Required Libraries

pip install -r requirements.txt

### Step 4: Open Jupyter Notebook

jupyter notebook

### Step 5: Run the Project

Open `online_retail_analysis.ipynb` and execute the cells step by step.

## 8. Requirements

The following Python libraries are required:

numpy

pandas

matplotlib

seaborn

openpyxl

jupyter

notebook

## 9. Expected Business Outcomes

**This project helps businesses:**

- Understand customer purchasing patterns.
  
- Identify high-revenue countries.
  
- Discover top-selling products.
  
- Analyze monthly and hourly sales trends.
  
- Identify valuable customers.
  
- Improve inventory and sales planning.
  
- Make data-driven business decisions.

## 10. Conclusion

The Online Retail Data Analysis project demonstrates how Python can be used to transform raw retail transaction data into meaningful business insights.

Through data cleaning, feature engineering, statistical analysis, and visualization, this project helps identify sales trends, customer behavior, and product performance.

The analysis supports better business decision-making and demonstrates practical data analysis skills using Python.

**11. Author:** Kiruthika.S

**Project:** Online Retail Data Analysis

**Course:** Data Scientist

**Module:** 2

**Assignment:** Module-End Assignment

**Tools:** Python, NumPy, Pandas, Matplotlib, Seaborn

