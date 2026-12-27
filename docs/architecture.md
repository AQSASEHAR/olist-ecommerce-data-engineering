# Olist Data Engineering Architecture

## End-to-End Architecture

```text
        OLIST BRAZILIAN E-COMMERCE DATASET
                    |
                    v
             MICROSOFT FABRIC
                    |
                    v
              BRONZE LAYER
           Raw CSV Delta Tables
                    |
                    v
              SILVER LAYER
        Cleaned and Transformed Data
                    |
                    v
               GOLD LAYER
          Business Analytics Tables
                    |
                    v
             STAR SCHEMA
         Dimensions and Fact Tables
                    |
                    v
          POWER BI SEMANTIC MODEL
                    |
                    v
             POWER BI REPORTS
          1. Sales Overview
          2. Customer & Product Analytics
          3. Delivery & Reviews Analytics


       DATA QUALITY FRAMEWORK
                    |
          Validates Gold and
          Star Schema Tables

       FABRIC DATA PIPELINE
                    |
       Orchestrates All Five
       Notebooks Sequentially
```

## Architecture Components

| Component | Responsibility |
|---|---|
| Source Dataset | Historical Olist e-commerce CSV data |
| Bronze | Raw data ingestion |
| Silver | Data cleaning and transformation |
| Gold | Business analytical tables |
| Star Schema | Dimensional data modeling |
| Data Quality | Automated validation checks |
| Data Pipeline | Workflow orchestration |
| Power BI | Interactive business reporting |

## Processing Pattern

This project follows a full-refresh batch processing approach. Each notebook writes its output tables using overwrite operations.
