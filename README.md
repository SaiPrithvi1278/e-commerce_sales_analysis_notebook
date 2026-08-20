# Day 8 – E-commerce Sales Analysis

## Project Overview

This project analyzes an e-commerce sales dataset using **Python and Pandas**. The notebook performs the operations required in the Day 8 assignment, including data selection, filtering, sorting, grouping, aggregation, and extraction of business insights.

## Assignment Work Covered

- Load the e-commerce CSV dataset into a Pandas DataFrame
- Inspect rows, columns, data types, and missing values
- Select specific columns and rows
- Filter orders using multiple conditions
- Sort orders by sales and quantity
- Calculate:
  - Total sales
  - Average sales per order
  - Highest sales
  - Lowest sales
  - Total quantity sold
  - Number of orders
- Analyze sales by:
  - Category
  - City
  - Product
  - Payment method
- Identify top-performing products and categories
- Analyze discount levels and ratings
- Perform combined category/payment and city/category analysis
- Write meaningful observations from the results

## Files

```text
Day8_Ecommerce_Sales_Analysis/
│
├── Day8_Ecommerce_Sales_Analysis.ipynb
├── Day8_Ecommerce_Sales_Dataset.csv
├── day-8_practise.ipynb
└── README.md
```

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab / Jupyter Notebook

## Dataset

The dataset contains 100 e-commerce orders with information such as order date, customer, city, region, category, product, quantity, unit price, discount, total sales, rating, and payment method.

## How to Run

### Google Colab

1. Open `Day8_Ecommerce_Sales_Analysis.ipynb` in Google Colab.
2. Upload `Day8_Ecommerce_Sales_Dataset.csv` to the Colab session.
3. Run the notebook cells from top to bottom.

### Jupyter Notebook

Keep the CSV file in the same directory as the notebook and run:

```bash
jupyter notebook Day8_Ecommerce_Sales_Analysis.ipynb
```

## Key Results from the Provided Dataset

- **Total Sales:** ₹447,262.95
- **Average Sales per Order:** ₹4,472.63
- **Highest Order Sales:** ₹13,995.00
- **Lowest Order Sales:** ₹449.10
- **Total Quantity Sold:** 294 units
- **Number of Orders:** 100
- **Top Category by Sales:** Sports
- **Top Product by Sales:** Coffee Maker
- **Top City by Sales:** Hyderabad
- **Highest-Sales Payment Method:** Credit Card

## Note

This notebook is focused only on the practical assignment work. It does not include separate theoretical definitions of Pandas functions or concepts.
