# Project Notebooks

This folder contains the five Microsoft Fabric notebooks used to build the Olist end-to-end data engineering solution.

| Notebook | Description |
|---|---|
| NB_01_Bronze_Ingestion | Ingests the nine raw CSV files into Bronze Delta tables. |
| NB_02_Silver_Transformation | Cleans and transforms Bronze data into Silver tables. |
| NB_03_Gold_Analytics | Creates business-oriented analytical Gold tables. |
| NB_04_Gold_Star_Schema | Builds fact and dimension tables for dimensional modeling. |
| NB_05_Data_Quality_Checks | Validates table existence, duplicates, NULLs, and referential integrity. |

All notebooks are developed using PySpark in Microsoft Fabric.
