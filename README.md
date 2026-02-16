
# ETL Process for Amazon Sales Dataset

## Introduction
This document outlines the Extract, Transform, Load (ETL) process performed on the Amazon Sales dataset. The primary goal is to clean, standardize, and restructure the raw sales data into more manageable and normalized entities (products, customers, and reviews) for further analysis.

## Data Source
The raw data is sourced from the Kaggle dataset named `amazon-sales-dataset` by karkavelrajaj, specifically from the file `amazon.csv` located at `/kaggle/input/amazon-sales-dataset/amazon.csv`.

## ETL Steps

### 1. Extraction
The `amazon.csv` file was loaded into a pandas DataFrame using the `path` variable obtained from KaggleHub.

### 2. Transformation
This phase involved several data cleaning and enhancement steps:

*   **Handling Missing Values**: Rows with missing values in the `rating_count` column were identified and dropped, as there were only a few such instances.
*   **Removing Duplicate Rows**: The DataFrame was checked for and had no duplicate rows to remove.
*   **Standardizing Column Names**: All column names were converted to lowercase and spaces were replaced with underscores for consistency (e.g., `product_name` instead of `Product Name`).
*   **Converting Data Types**:
    *   `discounted_price` and `actual_price`: Cleaned by removing '₹' and ',' characters, then converted to `float`.
    *   `discount_percentage`: Cleaned by removing '%' character, converted to `float`, and divided by 100 to represent as a proportion.
    *   `rating`: Non-numeric values (e.g., 'No rating yet', '|') were replaced with `NaN`, then converted to `float`.
    *   `rating_count`: Commas were removed, then converted to `float`.
*   **Creating Derived Columns**:
    *   `margin`: Calculated as `actual_price - discounted_price`.
    *   `price_segment`: Categorized based on `actual_price` into 'High-End' ( > 1000), 'Mid-Range' (100-1000), and 'Budget' ( < 100).
*   **Unnesting and Splitting Data**: The `user_id`, `user_name`, `review_id`, `review_title`, and `review_content` columns, which contained comma-separated values representing multiple entries per row, were split into lists. After ensuring consistent list lengths by cleaning residual characters and handling inconsistencies, the data was unnested using `explode()` to create one row per review. This allowed the creation of three distinct DataFrames:
    *   `products`: Contains unique product information.
    *   `customers`: Contains unique customer information (user_id and user_name).
    *   `reviews`: Contains individual review details, linked to products and customers via `product_id` and `user_id`.

### 3. Loading
The transformed and split DataFrames (`products`, `customers`, and `reviews`) were saved as separate CSV files in the `output/` directory.

## Data Validation
Record counts were compared at various stages of the ETL process. Specifically, the total records in the unnested DataFrame, and the unique counts for products, customers, and reviews were validated to ensure data integrity and correct splitting.

## Output Files
The following files are generated in the `output/` directory:

*   `products.csv`: Contains processed and normalized product information.
*   `customers.csv`: Contains unique customer IDs and names.
*   `reviews.csv`: Contains individual review details, including review ID, associated product and user IDs, review title, and content.
