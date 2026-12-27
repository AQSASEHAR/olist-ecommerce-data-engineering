# Fabric Pipeline Documentation

## Pipeline Name

`PL_Ecommerce_End_to_End`

## Overview

This Microsoft Fabric Data Pipeline orchestrates the complete Olist e-commerce data engineering workflow.

It executes five notebooks sequentially, ensuring each processing stage completes successfully before the next begins.

## Pipeline Execution Flow

```text
Run_Bronze_Ingestion
        |
        v
Run_Silver_Transformation
        |
        v
Run_Gold_Analytics
        |
        v
Run_Gold_Star_Schema
        |
        v
Run_Data_Quality_Checks
```

## Pipeline Activities

| Activity | Notebook | Purpose |
|---|---|---|
| Run_Bronze_Ingestion | NB_01_Bronze_Ingestion | Ingest raw CSV data |
| Run_Silver_Transformation | NB_02_Silver_Transformation | Clean and transform data |
| Run_Gold_Analytics | NB_03_Gold_Analytics | Generate analytical tables |
| Run_Gold_Star_Schema | NB_04_Gold_Star_Schema | Build fact and dimension tables |
| Run_Data_Quality_Checks | NB_05_Data_Quality_Checks | Validate data quality |

## Dependencies

All five activities are connected using sequential **On Success** dependencies.

This ensures downstream processing only starts after the preceding notebook succeeds.

## Processing Strategy

The notebooks use full-refresh batch processing with overwrite operations for their output tables.

This avoids duplicate records caused by appending the same batch repeatedly.

## Data Quality

The final pipeline activity runs automated checks covering:

- Table existence and non-empty tables.
- Duplicate business keys.
- NULL values in required columns.
- Referential integrity between fact and dimension tables.

The completed validation run reported:

**ALL DATA QUALITY CHECKS PASSED!**

## Platform

Microsoft Fabric Data Factory Pipeline and Fabric Notebooks.
