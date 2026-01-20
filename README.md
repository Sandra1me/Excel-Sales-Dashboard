# Sales Dashboard (Excel)

<img width="1804" height="985" alt="dashboard" src="https://github.com/user-attachments/assets/913a2b92-b125-4256-a912-ee48be476906" />

This project is an interactive sales dashboard built in Microsoft Excel using pivot tables, slicers, and dynamic charts.

It is designed as a beginner-level project to practice data analysis and visualization skills.

## Project Overview

The dashboard is based on a simple sales dataset that includes:
- Date
- Product
- Category
- Seller
- Price
- Quantity
- Total Sale (calculated column)

The goal is to transform raw data into a visual and interactive dashboard that allows users to explore sales performance by category, seller, and month.

## Features

- Structured data table using Excel Tables
- Calculated column for total sales
- Pivot tables for:
  - Sales by category
  - Sales by seller
  - Sales by month and year
- Dynamic charts:
  - Column chart for categories
  - Bar chart for sellers
  - Line chart for monthly sales
- Interactive filters:
  - Slicers for Seller and Category
  - Timeline filter for Date (by month and year)

## How It Works

1. Raw sales data is stored in a structured Excel table.
2. A calculated column multiplies Price × Quantity to get Total Sale. 
3. Pivot tables summarize the data by category, seller, and date.
4. Pivot charts visualize each summary.
5. Slicers and a timeline control all charts at the same time, allowing interactive filtering.

<img width="1748" height="991" alt="filtered dashboard" src="https://github.com/user-attachments/assets/b7bbae00-7df9-41c6-93ec-c5014977e566" />

## Possible Improvements

- Add KPI cards (Total Sales, Average Sale, Top Product)
- Add a Top 5 Products chart
- Create a second version focused on inventory (stock in/out)
- Improve visual styling and consistency

## License

This project is for educational and portfolio purposes under the [MIT Licence](https://choosealicense.com/licenses/mit/).
Feel free to use it as inspiration, but not as a direct copy.
