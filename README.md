# Enterprise Sales Intelligence & Business Analytics Engine

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC292B?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-Data_Extraction-blue?style=for-the-badge&logo=database)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics_Measures-orange?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

An enterprise-grade **Sales Intelligence & Business Analytics** solution that transforms raw relational Data Warehouse data (`AdventureWorksDW2019`) into cleansed, actionable star-schema data models and interactive executive Power BI dashboards.

Developed and maintained by **[Nachiket Gadilohar](https://linkedin.com/in/nachiket-gadilohar-profile/)**.

---

## 📌 Executive Summary & Business Problem

Modern enterprise sales operations require unified visibility across product lines, customer demographics, and regional performance against budgeted targets. 

This repository delivers an end-to-end data transformation pipeline and executive dashboard that solves three main challenges:
1. **Raw Data Noise**: Transforms complex, normalized data warehouse tables into cleansed, reporting-ready dimensional models.
2. **Sales vs. Budget Monitoring**: Tracks actual Internet Sales revenue against targeted budgets dynamically.
3. **Customer & Product Segmentation**: Highlights top-performing customers, top product categories, and regional sales distribution.

---

## 🏗️ Architecture & Data Pipeline Workflow

```mermaid
flowchart TD
    subgraph Data Sources
        DW[AdventureWorksDW2019 Database]
        XLS[Sent Over Data - SalesBudget.xlsx]
    end

    subgraph T-SQL Data Transformation & ETL Layer
        SQL1[DIM_Calendar_Clean.sql]
        SQL2[DIM_Customer_Clean.sql]
        SQL3[DIM_Product_Clean.sql]
        SQL4[FACT_InternetSales_Clean.sql]
    end

    subgraph Data Staging Layer
        CSV1[DIM_Calendar_Export.csv]
        CSV2[DIM_Customer_Export.csv]
        CSV3[DIM_Product_Export.csv]
        CSV4[FACT_InternetSales_Export.csv]
    end

    subgraph Analytics & Power BI Modeling Layer
        PBI[Power BI Data Engine]
        DAX[DAX Calculations & KPI Measures]
        STAR[Star Schema Dimensional Model]
    end

    subgraph Executive Dashboard & Deliverables
        DASH[Sales Report.pbix Dashboard]
        PDF[Sales Report.pdf Summary]
    end

    DW --> SQL1 & SQL2 & SQL3 & SQL4
    SQL1 --> CSV1
    SQL2 --> CSV2
    SQL3 --> CSV3
    SQL4 --> CSV4

    CSV1 & CSV2 & CSV3 & CSV4 & XLS --> PBI
    PBI --> DAX --> STAR --> DASH --> PDF
```

---

## 🌟 Key Features

* **T-SQL Cleansing Engine**: Specialized T-SQL queries utilizing `LEFT JOIN`, `CASE` logic, `ISNULL` handling, dynamic date filters, and string formatting.
* **Star Schema Data Model**: Optimized 1-to-Many dimensional relationships delivering high query performance in Power BI.
* **Dynamic DAX Measures**: Advanced DAX metrics for Total Revenue, Target Budgets, Sales Variance %, and Period-Over-Period comparisons.
* **Executive Visualization Suite**:
  * **KPI Overview Cards**: High-level sales revenue vs. budget benchmarks.
  * **Sales Trends**: Dynamic line & area charts mapping revenue across time quarters and months.
  * **Top 10 Analysis**: Ranked visual decomposition of Top Customers and Top Products.
  * **Geographic Insights**: Regional customer sales distribution maps.

---

## 🚀 Setup & Installation Instructions

### Prerequisites
* **Microsoft SQL Server** (SQL Express or Enterprise Edition)
* **SQL Server Management Studio (SSMS)** or **Azure Data Studio**
* **Microsoft Power BI Desktop** (Latest Version)
* **Microsoft Excel**

### Step-by-Step Execution Guide

#### 1. Database Setup & Data Restoration
1. Download and restore the `AdventureWorksDW2019` database backup on your SQL Server instance ([Microsoft Installation Guide](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms)).
2. Execute the data update scripts if necessary to ensure date alignment.

#### 2. Execute T-SQL Data Transformation Scripts
Run the provided cleaning scripts in SQL Server Management Studio to extract cleaned dimension and fact datasets:
```sql
-- Execute Calendar Dimension Query
:r ./DIM_Calendar_Clean.sql

-- Execute Customer Dimension Query
:r ./DIM_Customer_Clean.sql

-- Execute Product Dimension Query
:r ./DIM_Product_Clean.sql

-- Execute Internet Sales Fact Query
:r ./FACT_InternetSales_Clean.sql
```

#### 3. Export Data to Staging
Export query results to CSV format matching the staged CSV names:
* `DIM_Calendar_Export.csv`
* `DIM_Customer_Export.csv`
* `DIM_Product_Export.csv`
* `FACT_InternetSales_Export.csv`

#### 4. Load & View Power BI Dashboard
1. Launch **Power BI Desktop**.
2. Open [`Sales Report.pbix`](file:///c:/Users/nachi/Downloads/SalesAnalysis_SQL_PowerBI-main/SalesAnalysis_SQL_PowerBI-main/Sales%20Report.pbix).
3. If necessary, update file data source paths to point to your local CSV and Excel paths (`Sent Over Data - SalesBudget.xlsx`).
4. Click **Refresh** to load updated model data and explore interactive reports!

---

## 📂 Project Structure

```
Enterprise-Sales-Intelligence-PowerBI/
├── DIM_Calendar_Clean.sql           # T-SQL script cleansing DimDate
├── DIM_Customer_Clean.sql           # T-SQL script joining DimCustomer & DimGeography
├── DIM_Product_Clean.sql            # T-SQL script joining Product Categories & Subcategories
├── FACT_InternetSales_Clean.sql     # T-SQL script extracting FactInternetSales
├── DIM_Calendar_Export.csv          # Staged Calendar Dataset
├── DIM_Customer_Export.csv          # Staged Customer Dataset
├── DIM_Product_Export.csv           # Staged Product Dataset
├── FACT_InternetSales_Export.csv    # Staged Internet Sales Dataset
├── Sent Over Data - SalesBudget.xlsx# Budget Targets Excel Dataset
├── Business Demand Overview & User Stories.docx # Requirements Specs
├── Example Business Request.docx   # Initial Business Request Specifications
├── Sales Report.pbix               # Main Interactive Power BI Dashboard
├── Sales Report.pdf                # Dashboard PDF Report Artifact
├── setup.py                        # Package Configuration Metadata
└── README.md                       # Project Documentation
```

---

## 👨‍💻 Author & Contact

**Nachiket Gadilohar**
* **Email**: [nachiketlohar0306@gmail.com](mailto:nachiketlohar0306@gmail.com)
* **GitHub**: [@nachiket0987](https://github.com/nachiket0987)
* **LinkedIn**: [Nachiket Gadilohar](https://linkedin.com/in/nachiket-gadilohar-profile/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more details.
