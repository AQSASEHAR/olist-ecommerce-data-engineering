# Olist E-Commerce Data Engineering Project

An end-to-end data engineering and analytics project built using **Microsoft Fabric, PySpark, Delta Lake, Power BI, and the Medallion Architecture**.

This project transforms the Brazilian Olist e-commerce dataset into clean, validated, business-ready analytical data and interactive Power BI dashboards.

## Project Overview

The goal of this project is to build an end-to-end batch data engineering solution that demonstrates how raw e-commerce data can be ingested, transformed, modeled, validated, and used for business analytics.

The solution follows the Medallion Architecture:

- **Bronze:** Raw data ingestion.
- **Silver:** Data cleaning and transformation.
- **Gold:** Business-ready analytical tables and dimensional modeling.

The complete workflow is orchestrated through a Microsoft Fabric Data Pipeline.

## Architecture

```text
             Olist Brazilian E-Commerce Dataset
                          |
                          v
                Microsoft Fabric Lakehouse
                          |
                          v
                  BRONZE LAYER
                Raw CSV Ingestion
                          |
                          v
                  SILVER LAYER
             Cleaning and Transformation
                          |
                          v
                   GOLD LAYER
              Business Analytics Tables
                          |
                          v
                  STAR SCHEMA
              Dimensions and Facts
                          |
                          v
                Power BI Semantic Model
                          |
                          v
                 Power BI Dashboards
```

A separate data quality notebook validates the analytical and dimensional tables. The Fabric pipeline orchestrates the notebooks sequentially.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Fabric | Data engineering platform |
| Fabric Lakehouse | Data storage |
| PySpark | Data transformation |
| Delta Lake | Table storage |
| Fabric Notebooks | Data processing |
| Fabric Data Pipeline | Workflow orchestration |
| Power BI | Data visualization and reporting |
| DAX | Analytical measures |
| GitHub | Project documentation and version control |

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains historical Brazilian e-commerce transactions and related information, including customers, orders, products, sellers, payments, reviews, and geolocation.

It consists of nine CSV files.

The dataset is historical, covering approximately 2016–2018. It does not represent live transaction data.

## Data Engineering Workflow

### 1. Bronze Layer — Raw Ingestion

Notebook: `NB_01_Bronze_Ingestion`

- Ingested all nine source CSV files into Microsoft Fabric Lakehouse.
- Loaded data using PySpark.
- Added source-file metadata.
- Added ingestion timestamps.
- Stored the data as Delta tables.

| Bronze Table | Rows |
|---|---:|
| bronze_olist_customers_dataset | 99,441 |
| bronze_olist_geolocation_dataset | 1,000,163 |
| bronze_olist_order_items_dataset | 112,650 |
| bronze_olist_order_payments_dataset | 103,886 |
| bronze_olist_order_reviews_dataset | 99,224 |
| bronze_olist_orders_dataset | 99,441 |
| bronze_olist_products_dataset | 32,951 |
| bronze_olist_sellers_dataset | 3,095 |
| bronze_product_category_name_translation | 71 |

**Total Bronze records: 1,550,922**

### 2. Silver Layer — Data Cleaning and Transformation

Notebook: `NB_02_Silver_Transformation`

Applied data cleaning and quality preparation, including:

- Trimmed whitespace from string columns.
- Removed exact duplicate records.
- Handled missing review comments and product categories.
- Added indicators for originally missing review comments and product categories.
- Preserved important missing timestamps and product measurements rather than inventing values.
- Saved cleaned datasets as Delta tables.

An important example was the geolocation dataset, where exact duplicate removal reduced the number of rows from 1,000,163 to 738,332.

Repeated postal code prefixes were retained because they can legitimately have multiple geographical coordinates.

**Silver output:**

| Silver Table | Rows |
|---|---:|
| silver_olist_customers | 99,441 |
| silver_olist_geolocation | 738,332 |
| silver_olist_order_items | 112,650 |
| silver_olist_order_payments | 103,886 |
| silver_olist_order_reviews | 99,224 |
| silver_olist_orders | 99,441 |
| silver_olist_products | 32,951 |
| silver_olist_sellers | 3,095 |
| silver_product_category_translation | 71 |

### 3. Gold Layer — Business Analytics

Notebook: `NB_03_Gold_Analytics`

Created six analytical tables to support business reporting.

| Gold Table | Rows | Purpose |
|---|---:|---|
| gold_sales_performance | 25 | Monthly sales performance |
| gold_customer_analytics | 99,441 | Customer record-level analytics |
| gold_customer_unique_analytics | 96,096 | Unique customer analytics |
| gold_product_performance | 32,951 | Product performance |
| gold_seller_performance | 3,095 | Seller performance |
| gold_order_delivery | 99,441 | Delivery performance |

The analytical layer supports sales, customer, product, seller, and delivery performance analysis.

### 4. Gold Star Schema — Dimensional Modeling

Notebook: `NB_04_Gold_Star_Schema`

Extended the Gold layer with a dimensional model to support flexible analytical reporting.

**Dimension tables**

| Dimension | Rows | Description |
|---|---:|---|
| dim_customer | 96,096 | Unique customer dimension |
| dim_product | 32,951 | Product and category information |
| dim_seller | 3,095 | Seller information |
| dim_date | 800 | Calendar attributes |

**Fact tables**

| Fact Table | Rows | Grain |
|---|---:|---|
| fact_order_items | 112,650 | One row per order item |
| fact_orders | 99,441 | One row per order |
| fact_payments | 103,886 | One row per payment transaction |
| fact_order_reviews | 99,224 | One row per order-review combination |

The model uses surrogate keys for customer, product, seller, and date dimensions.

The review fact uses the combination of `order_id` and `review_id` because review IDs are not unique by themselves.

## Data Quality Framework

Notebook: `NB_05_Data_Quality_Checks`

Implemented automated validation checks for the Gold and Star Schema tables.

The framework checks:

1. Table existence and non-empty tables.
2. Duplicate records using defined business keys.
3. NULL values in required columns.
4. Referential integrity between fact and dimension tables.

The checks cover 14 analytical and dimensional tables.

**Validation result: ALL DATA QUALITY CHECKS PASSED.**

<img width="1919" height="951" alt="image" src="https://github.com/user-attachments/assets/e81f416b-db9d-4404-8ff6-11ac3dd7738b" />

Optional delivery-related dates are allowed to be NULL when an order has not reached that delivery stage.

## Pipeline Orchestration

Pipeline: `PL_Ecommerce_End_to_End`

Created a Microsoft Fabric Data Pipeline to orchestrate the complete workflow.

The five notebook activities execute sequentially using On Success dependencies:

1. `NB_01_Bronze_Ingestion`
2. `NB_02_Silver_Transformation`
3. `NB_03_Gold_Analytics`
4. `NB_04_Gold_Star_Schema`
5. `NB_05_Data_Quality_Checks`

The notebooks use overwrite-based batch processing to support full-refresh execution without appending duplicate output records.

<img width="1829" height="893" alt="image" src="https://github.com/user-attachments/assets/b254bea3-85d6-42de-9cb8-236aabc76995" />


## Power BI Semantic Model

Semantic model: `Ecommerce_Star_Schema_Model`

Created a Power BI semantic model using the Star Schema.

- Configured 13 relationships.
- Used one-to-many relationships.
- Applied single-direction filtering.
- Used inactive relationships for alternative order date attributes.

Created 20 DAX measures, including:

- Total Sales
- Total Payment Value
- Total Freight
- Total Orders
- Total Items Sold
- Average Order Value
- Total Customers
- Repeat Customers
- One-Time Customers
- Repeat Customer Rate
- Average Review Score
- Total Reviews
- Average Delivery Days
- Late Orders
- Late Delivery Rate
- Average Items per Order
- Five Star Reviews
- Five Star Review Rate
- Total Products
- Total Sellers

  <img width="1544" height="897" alt="image" src="https://github.com/user-attachments/assets/216e210e-559a-4aac-9a81-4a3373585a6e" />


## Power BI Dashboards

Developed three report pages.

### 1. Sales Overview

Includes:

- Total Sales
- Total Orders
- Total Customers
- Total Payment Value
- Total Freight
- Average Order Value
- Monthly Sales Performance
- Sales by Product Category
- Payment Method Distribution
- Top 10 Sellers by Sales
- Year and Customer State slicers
<img width="1805" height="923" alt="image" src="https://github.com/user-attachments/assets/cfe8bd83-7e3a-4349-89c3-da4f61c9b2d9" />


### 2. Customer & Product Analytics

Includes:

- Repeat Customers
- One-Time Customers
- Repeat Customer Rate
- Total Products
- Total Sellers
- Top 10 Products by Sales
- Sales by Product Category
- Customers by State

  <img width="1780" height="899" alt="image" src="https://github.com/user-attachments/assets/11da44e3-d576-4805-8622-d87ed698398e" />


### 3. Delivery & Reviews Analytics

Includes:

- Total Orders
- Average Delivery Days
- Late Orders
- Late Delivery Rate
- Average Customer Rating
- Orders by Status
- Orders by Actual Delivery Days
- Customer Reviews by Rating

<img width="1648" height="836" alt="image" src="https://github.com/user-attachments/assets/d10dfea7-b9b6-452a-80e1-50d2bcff007b" />

## Key Business Insights

- The dataset contains 96,096 unique customers.
- There are 2,997 repeat customers and 93,099 one-time customers.
- The repeat customer rate is approximately 3.12%.
- Total payment value is approximately R$16.01 million.
- Gross item sales are approximately R$13.59 million.
- Average order value is approximately R$160.99.
- Average customer review score is approximately 4.09.

These figures are based on the historical dataset and the project's analytical definitions.

## Important Data and Modeling Considerations

- `Total Sales` represents gross item sales and excludes freight.
- `Total Payment Value` is a separate payment-based measure and should not be added to gross item sales.
- Customer analytics use `customer_unique_id` to identify unique people.
- The customer dimension uses one row per unique customer.
- Seller performance measures represent sales activity, not seller net earnings.
- Delivery delay is calculated in calendar days.
- Orders without a customer delivery date are classified as Not Delivered in the delivery analysis; this does not mean all such orders were cancelled.
- The payment fact table currently has no purchase date key. Consequently, date slicers do not filter payment-based measures correctly. This is a known modeling limitation to address in a future improvement.

## Repository Structure

```text
olist-ecommerce-data-engineering/
│
├── README.md
│
├── notebooks/
│   ├── NB_01_Bronze_Ingestion.ipynb
│   ├── NB_02_Silver_Transformation.ipynb
│   ├── NB_03_Gold_Analytics.ipynb
│   ├── NB_04_Gold_Star_Schema.ipynb
│   └── NB_05_Data_Quality_Checks.ipynb
│
├── pipeline/
│   └── pipeline_documentation.md
│
├── powerbi/
│   ├── dashboard_screenshots/
│   └── Ecommerce_Star_Schema_Model.pbix
│
└── docs/
    ├── architecture.png
    └── data_quality_results.png
```

This is the intended structure. Include only files that have actually been exported or created.

## Future Improvements

Potential enhancements for a separate, more advanced project include:

- Incremental data loading.
- Watermark-based ingestion.
- Delta Lake MERGE and upsert operations.
- Change Data Capture (CDC).
- Late-arriving data handling.
- Advanced pipeline logging and monitoring.
- Retry and failure-handling mechanisms.

These features are not implemented in this project.

## Skills Demonstrated

- Microsoft Fabric Lakehouse development.
- PySpark data engineering.
- Medallion Architecture.
- Delta Lake table management.
- Data cleaning and transformation.
- Dimensional modeling and Star Schema.
- Fact and dimension table design.
- Data quality validation.
- Pipeline orchestration.
- Power BI semantic modeling.
- DAX measures.
- Business intelligence and dashboard development.
- GitHub documentation.

## How to Reproduce

1. Download the original dataset from the [Olist Kaggle dataset page](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Create a Microsoft Fabric workspace and Lakehouse.
3. Upload the nine CSV files into `Files/olist_raw/`.
4. Import the project notebooks into Fabric.
5. Attach the notebooks to the Lakehouse.
6. Execute the notebooks in the correct sequence, or run the Fabric pipeline.
7. Create the Power BI semantic model and configure the documented relationships and measures.
8. Build the report pages using the documented visuals.

## Dataset Attribution and License

Dataset: Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset is provided under the **CC BY-NC-SA 4.0** license. Please review the license terms before redistributing or using the dataset commercially.

All dataset credit belongs to Olist and the original dataset contributors.

---

## Conclusion

This project demonstrates a complete batch data engineering and analytics workflow using Microsoft Fabric.

It combines raw data ingestion, transformation, business analytics, dimensional modeling, automated data quality validation, pipeline orchestration, and Power BI reporting into one end-to-end solution.

**Built as a practical data engineering portfolio project.**
