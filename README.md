# Retail Sales Analysis and Business Insights

## Project Overview
This project analyzes a retail sales dataset to understand sales performance, product demand, category-wise revenue, and monthly sales trends.

## Objectives
- Load and inspect retail sales data.
- Check missing values and duplicate records.
- Prepare the date column for time-based analysis.
- Calculate revenue, quantity sold, number of unique invoices, and average sales per row.
- Identify best-selling products and sales by category.
- Visualize category, product, and monthly sales.
- Summarize business insights based on the calculated results.

## Tools and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
Upload a file named **`RetailSales.csv`** when running the notebook. The notebook expects these columns:
`Invoice_ID`, `Customer_ID`, `Product_Name`, `Category`, `Quantity`, `Price`, `Total_Sales`, `Date`.

## How to Run
1. Open `Retail_Sales_Analysis.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. When prompted, upload `RetailSales.csv`.
4. Review the printed analysis and charts.

## Analysis Performed
1. Dataset preview, structure, descriptive statistics, and missing-value check.
2. Duplicate-row check and duplicate removal.
3. Date conversion.
4. Total revenue, total quantity sold, unique invoice count, and average sales calculation.
5. Product-wise quantity and category-wise sales analysis.
6. Category bar chart, product bar chart, and monthly sales line chart.
7. Business insight summary.

## Important Notes
- The current notebook uses the date format `%d-%m-%Y`. If the dates in your CSV use a different format, update the `pd.to_datetime` line accordingly.
- `Average Sales` is the mean of the `Total_Sales` column per dataset row, not necessarily average invoice value.
- `Total Orders` is calculated as the number of unique `Invoice_ID` values.
- The actual numeric findings should be taken from the notebook output after running it with the dataset. Do not add unverified values to the report.

## Conclusion
The project demonstrates a basic retail sales analytics workflow, from data loading and cleaning to analysis, visualization, and business interpretation.
