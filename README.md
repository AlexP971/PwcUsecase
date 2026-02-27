# Usecase

# Data Engineering Project: Medallion Architecture

This repository contains the end-to-end data pipeline built on Databricks to transform raw financial and employee data into actionable insights for the Gold layer.

## 🏗️ Architecture: The Medallion Approach

The project follows the Medallion architecture to ensure data quality and traceability:

1.  **Bronze Layer (Raw)**: Ingests multi-sheet Excel files from Databricks Volumes into Delta tables. Every table is prefixed with `raw_` to indicate it is an untouched copy of the source.
2.  **Silver Layer (Cleaned)**: Applies business logic, renames columns, removes sensitive data (IBANs), and normalizes data types.
3.  **Gold Layer (Curated)**: Creates high-level business tables (Fact/Dimension) optimized for Power BI reporting and data analysis.

---

## 📂 Project Structure

* **`01_Bronze_Ingestion`**: Notebook to loop through Excel sheets and land data into the Bronze schema.
* **`02_Silver_Transformation`**: Notebook containing cleaning scripts for Invoices, Vendors, Employees, and Funds.
* **`03_Gold_Reporting`**: Notebook for final joins and business logic to power dashboards.

---

## 🛠️ Key Transformations (Silver Layer)

| Table | Key Changes Applied |
| :--- | :--- |
| **Invoices** | Removed `CF_discount` and `Dipendente`. Converted approval columns to Booleans (0/1). Added `StatusTask_Label`. |
| **Employee** | Extracted numerical ID for `Employee_LUId`. Removed `IBAN`. Added `UserID` and `GroupID` from User tables. |
| **Fund** | Renamed `BOB_x0020_Code` to `BOB_Code`. Changed `Attribute` to `Invoice_Number`. |
| **GL** | Formatted dates to `DD/MM/YYYY`. Set "Unpaid" BOB status to "Waiting". |

---

## 📊 Business Insights (Gold Layer)

The Gold layer provides a **Fact Table** linking:
* **Accounting Spend**: Invoice amounts broken down by Account Category and Sub-category.
* **Employee Spending**: Total spend per employee with tracking of `TaskDueDate` and `Created` dates.
* **Freshness**: Every Gold table includes a `Report_Refresh_Date` to inform users of data currency.

---

## 🚀 How to Run

1.  **Git Sync**: Ensure this folder is connected to your Git provider to track changes.
2.  **Volumes**: Upload the source `.xlsx` file to the specified Databricks Volume path.
3.  **Pipeline**: Run the notebooks in order: `Bronze` ➡️ `Silver` ➡️ `Gold`.

---

**Last Refreshed:** 2026-02-27
