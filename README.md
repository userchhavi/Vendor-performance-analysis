# Vendor Performance Analysis

End-to-end analysis of vendor sales, purchasing and inventory using **SQL Server, Python and Power BI**.

<img width="1327" height="742" alt="Final_vendor_dashboard" src="https://github.com/user-attachments/assets/56e63afd-70e9-4f1d-819f-076d3e842c32" />


## Business problem
A beverage distributor wants to know which vendors and brands drive sales, how dependent purchasing is on a few vendors, where stock is moving slowly, and which brands could benefit from promotions or pricing changes.

## Tools and skills
- **SQL Server:** data storage and the vendor sales summary table
- **Python (pandas, NumPy, SciPy, Matplotlib, Seaborn):** cleaning, exploratory analysis, confidence intervals, hypothesis testing
- **Power BI:** KPI cards, charts and an interactive dashboard
- **Jupyter Notebook and VS Code**

## Questions answered
1. Which brands have low sales but high margins (promotion or pricing candidates)?
2. Which vendors and brands have the highest sales?
3. Which vendors contribute the most to total purchase dollars?
4. How dependent is procurement on the top vendors?
5. Does bulk purchasing reduce unit price, and where do savings level off?
6. Which vendors have low inventory turnover?
7. How much capital is locked in unsold inventory?
8. What are the 95% confidence intervals for profit margins of top and low vendors?
9. Is the profit margin difference between the two groups statistically significant?

## Key findings
- The **top 10 vendors account for 65.7%** of purchase dollars. Diageo North America alone is 16.3%.
- **Large orders cost about 72% less per unit** than small orders. Most of the saving comes from moving from small to medium orders.
- **198 brands** have low sales but high profit margins and are candidates for promotions.
- **33 of 119 vendors** have average stock turnover below 1, which points to excess stock.
- The top-sales group has a mean margin of **31.2%** versus **41.6%** for the low-sales group, and the 95% intervals do not overlap.
- Dashboard totals: sales **$441.41M**, purchases **$307.34M**, gross profit **$134.07M**, unsold capital **$2.71M**.

## Files in this repository
- Vendor_performance_analysis.ipynb: main analysis in Python
- get_vendor_summary.ipynb: builds the vendor summary table from SQL Server
- VendorperformanceReport_CHHAVI.pdf: Power BI dashboard report
- Final_vendor_dashboard.png: dashboard screenshot

## How to reproduce
1. Load the purchase, sales and inventory data into SQL Server (database inventory).
2. Update the server name in the connection string at the top of each notebook (YOURSERVER).
3. Run get_vendor_summary.ipynb to create the vendor_sales_summary table.
4. Run Vendor_performance_analysis.ipynb for the analysis. The Power BI dashboard was built on the same table.

## Credits
Dataset and project outline follow the "Vendor Performance Data Analytics" tutorial by Tech Classes. I carried out the analysis, wrote the interpretations and recommendations, and designed the Power BI dashboard.

## Limitations
- The profit margin card shows the simple average of product margins (38.7%). Gross profit divided by sales is about 30.4%.
- The two groups in the significance test are based on sales dollars per record, not on whole vendors.

## Author
**Chhavi**
Linkedin Profile Link - https://www.linkedin.com/in/chhavi-chhavi-79ba7b268/
