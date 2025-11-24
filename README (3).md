
# Task 7 – Basic Sales Summary Using SQLite + Python

## Files Included
- `sales_data.db` — SQLite database with sample sales table
- `task7_script.py` — Python script that connects to DB, runs SQL, prints summary, and generates bar chart
- `sales_chart.png` — Output chart

## How to Run
1. Install required packages:
   ```
   pip install pandas matplotlib
   ```
2. Run the script:
   ```
   python task7_script.py
   ```

## SQL Used
```
SELECT product,
       SUM(quantity) AS total_qty,
       SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
```

## Output
- Printed table of product-wise quantity & revenue
- Bar chart saved as `sales_chart.png`

