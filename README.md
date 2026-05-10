# Data Extraction and Transformation with Python and working with DummyJSON API Endpoints
## Overview
This project shows how to use Python (inside Jupyter notebooks in VS Code) to:
# Part 1
- Generate synthetic JSON data with [Mockaroo](https://mockaroo.com).
- Host JSON files on GitHub and fetch them.
- Convert JSON into structured DataFrames with pandas.
- Save results as CSV files.
# Dataset Used
The file `RETAIL_SALES_MOCK_DATA.json` contains synthetic retail transactions with fields such as:
- `order_id`
- `customer_name`
- `age`
- `product_category`
- `gender`
- `product_name`
- `quantity`
- `unit_price`
- `city`
- `purchase_date`
# Part 2
- Extract live data from DummyJSON API endpoints (`products` and `carts`).
- Send requests to live API endpoints using the `requests` library.
- Extract JSON responses from the DummyJSON API.
- Convert nested JSON data into structured DataFrames with pandas.
- Save the results as CSV files for further analysis.
# Endpoints Used
- **Products** → [https://dummyjson.com/products](https://dummyjson.com/products)  
- **Carts** → [https://dummyjson.com/carts](https://dummyjson.com/carts)  

The project is organized into two Jupyter notebooks:
- **retail_sales_mock.ipynb** → Synthetic retail sales dataset from Mockaroo.
- **dummy_JSON.ipynb** → Live API data from DummyJSON (products and carts).
