# Retail Sales Analytics: Exploratory Data Analysis

## Project Overview

This project performs exploratory data analysis on a real-world retail transaction dataset using Python. The analysis focuses on data quality assessment, sales performance, product-level trends, monthly revenue patterns, statistical analysis, visualization, and evidence-based business insights.

The project was developed as an individual academic Data Science project and structured using a professional, reproducible workflow.

## Problem Statement

Raw retail transaction data may contain missing values, duplicate records, cancelled transactions, administrative entries, and extreme observations. Without systematic data cleaning and exploratory analysis, it is difficult to understand product performance and revenue trends.

This project addresses the problem by cleaning and validating retail transaction data, calculating sales metrics, analyzing product and monthly trends, generating visualizations, and producing meaningful business recommendations.

## Objectives

- Load and inspect a large retail transaction dataset.
- Identify missing values, duplicate rows, and invalid records.
- Clean and validate the sales data.
- Calculate total revenue, average revenue, quantity, and transaction metrics.
- Analyze product performance using quantity and revenue.
- Study monthly revenue trends.
- Identify distributions, correlations, and potential outliers.
- Generate meaningful bar, line, pie, box, histogram, and heatmap visualizations.
- Communicate findings through business insights and recommendations.

## Dataset

The project uses the **Online Retail** dataset from the UCI Machine Learning Repository.

The dataset contains transaction-level records from a UK-based online retailer. The original data includes invoice information, product details, quantity, invoice date, unit price, customer information, and country.

### Dataset source

[UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset is not included in this repository because of its size. Download the Excel file from the official source and place it at:

```text
data/raw/Online Retail.xlsx
```

## Required Analysis Columns

The final analysis-ready data contains:

- `Date`
- `Product`
- `Quantity`
- `Revenue`

Revenue is calculated using:

```text
Revenue = Quantity × UnitPrice
```

## Methodology

```text
Raw Dataset
    ↓
Data Loading
    ↓
Data Understanding
    ↓
Data Quality Assessment
    ↓
Data Cleaning
    ↓
Feature Preparation
    ↓
Sales and Product Analysis
    ↓
Statistical Analysis
    ↓
Visualization
    ↓
Business Insights
    ↓
Recommendations
```

## Data Cleaning

The analysis includes:

- Missing-value inspection.
- Duplicate detection.
- Date validation.
- Quantity validation.
- Unit-price validation.
- Identification of cancellation-related transactions.
- Removal of exact duplicate rows.
- Exclusion of non-positive transactions from the primary positive-sales analysis.
- Separate treatment of postage and administrative entries.
- Investigation of extreme quantity and revenue observations.

The raw dataset is preserved separately from the cleaned analysis dataset.

## Key Results

- Original records: `541,909`
- Cleaned transaction records: `524,878`
- Cleaned dataset columns: `11`
- Total revenue: `10,642,110.80`
- Total quantity sold: `5,572,420`
- Unique products: `4,015`
- Unique invoices: `19,960`
- Average transaction-line revenue: `20.275`
- Median transaction-line revenue: `9.92`

### Product findings

- Highest-revenue typical physical product: `REGENCY CAKESTAND 3 TIER`
- Revenue generated: `174,156.54`
- Highest-quantity typical physical product: `WORLD WAR 2 GLIDERS ASSTD DESIGNS`
- Quantity sold: `54,951`
- Top-five physical-product contribution: `5.39%`
- Other-products contribution: `94.61%`

## Visualizations

The project includes:

- Top-product revenue bar chart.
- Monthly revenue line chart.
- Revenue contribution pie chart.
- Revenue distribution histogram.
- Revenue box plot for potential outliers.
- Correlation heatmap.
- KPI and statistical summary tables.

## Repository Structure

```text
retail-sales-analytics-eda/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│       └── README.md
│
├── notebooks/
│   └── Retail_Sales_Analytics_EDA.ipynb
│
├── visualizations/
│   ├── top_10_products_by_revenue.png
│   ├── monthly_revenue_trend.png
│   ├── revenue_contribution_pie_chart_final.png
│   ├── revenue_distribution_histogram.png
│   ├── revenue_boxplot.png
│   └── correlation_heatmap.png
│
├── screenshots/
│   ├── 01_raw_dataset_preview.png
│   ├── 02_cleaned_dataset_preview.png
│   ├── 03_cleaned_dataset_validation.png
│   └── visualizations/
│
├── documentation/
│   └── MinorProject_BinduBS.pdf
│
├── requirements.txt
│
└── README.md
```

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OpenPyXL

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/retail-sales-analytics-eda.git
cd retail-sales-analytics-eda
```

### 2. Download the dataset

Download `Online Retail.xlsx` from the UCI dataset source and place it at:

```text
data/raw/Online Retail.xlsx
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
python -m notebook
```

### 5. Open the notebook

Open:

```text
notebooks/Retail_Sales_Analytics_EDA.ipynb
```

Run the notebook cells in order.

## Limitations

- The dataset represents one historical online retailer.
- Customer-level analysis is limited because many customer IDs are missing.
- Profit, cost, discount, and inventory information are not available.
- Correlation does not imply causation.
- Some records represent cancellations, postage, adjustments, or unusual transactions.
- Outlier detection identifies statistical extremeness but does not prove that a record is incorrect.

## Future Scope

- Add customer segmentation.
- Add country-level sales analysis.
- Develop a Streamlit dashboard.
- Include profit and cost analysis.
- Add automated data-quality reports.
- Perform forecasting as a separate future project.

## Author

**Bindu BS**

Final-year Computer Science and Engineering Student

## License and Dataset Attribution

This project code and original explanations are provided for academic and portfolio purposes.

The dataset is provided by the UCI Machine Learning Repository. Please refer to the original dataset source and its licensing terms before redistributing the data.
