# SQL Data Warehouse & Analytics Project (PostgreSQL)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-ETL%20Pipelines-blue?style=for-the-badge)
![Star Schema](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-success?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

An end-to-end **Medallion Architecture** data warehouse built in **PostgreSQL (pgAdmin)** that ingests **116,294 raw CRM & ERP records** across 6 CSV sources, cleans and standardizes data through automated **PL/pgSQL** ETL procedures, validates integrity with SQL test suites, and exposes analytics-ready **Star Schema** views covering **27,659 orders** and **$29.36M** in sales revenue.

---

## 🏗️ Data Architecture

![Data Architecture](docs/data_architecture.png)

| Layer | Purpose | Implementation |
|---|---|---|
| **Bronze** | Raw ingestion as-is from CRM & ERP CSVs | Full-load `TRUNCATE` + `COPY` via `bronze.load_bronze()` |
| **Silver** | Cleansing, deduplication, standardization | `ROW_NUMBER()` deduplication, `TRIM`/domain mapping, error handling via `silver.load_silver()` |
| **Gold** | Business-ready **Star Schema** views | `gold.dim_customers`, `gold.dim_products`, `gold.fact_sales` with surrogate keys |

---

## 📊 Key Dataset & Warehouse Metrics

- **116,294 raw records** ingested across 6 CSV files (`source_crm` & `source_erp`)
- **27,659 unique orders** | **60,423 units sold** | **$29.36M** cleaned sales revenue (2010–2014)
- **3 Gold-layer Star Schema views** documented in [docs/data_catalog.md](docs/data_catalog.md)

<details>
<summary>Source Breakdown (6 CSV Files)</summary>

| Source | File | Records |
|---|---|---:|
| CRM | `datasets/source_crm/cust_info.csv` | 18,494 |
| CRM | `datasets/source_crm/prd_info.csv` | 397 |
| CRM | `datasets/source_crm/sales_details.csv` | 60,398 |
| ERP | `datasets/source_erp/CUST_AZ12.csv` | 18,484 |
| ERP | `datasets/source_erp/LOC_A101.csv` | 18,484 |
| ERP | `datasets/source_erp/PX_CAT_G1V2.csv` | 37 |

</details>

---

## 🔄 Data Flow & Star Schema

![Data Flow](docs/data_flow.png)

![Data Model](docs/data_model.png)

- **`gold.dim_customers`**: Enriched customer master combining CRM (`crm_cust_info`) and ERP (`erp_cust_az12`, `erp_loc_a101`) with surrogate `customer_key`.
- **`gold.dim_products`**: Active product catalog joining `crm_prd_info` and `erp_px_cat_g1v2` with surrogate `product_key`.
- **`gold.fact_sales`**: Line-item sales transactions linked to customer and product dimensions.

---

## 🚀 How to Run (PostgreSQL / pgAdmin)

1. **Initialize database & schemas** (`bronze`, `silver`, `gold`):
   - Run part 1 of `scripts/init_database.sql` on the default `postgres` database, then switch to `"DataWarehouse"` and run part 2.
2. **Create Bronze & Silver tables:**
   ```sql
   -- Run scripts/bronze/ddl_bronze.sql
   -- Run scripts/silver/ddl_silver.sql
   ```
3. **Update CSV file paths** in `scripts/bronze/proc_load_bronze.sql` to match your local `datasets/` path, then load:
   ```sql
   CALL bronze.load_bronze();
   CALL silver.load_silver();
   ```
4. **Create Gold views & run quality checks:**
   - Run `scripts/gold/ddl_gold.sql`
   - Run `tests/quality_checks_silver.sql` and `tests/quality_checks_gold.sql` (expected: 0 rows returned on all integrity checks).

---

## 📂 Repository Structure

```text
├── datasets/                  # Raw CRM & ERP CSV files (116,294 records)
├── docs/                      # Architecture, Data Flow, Star Schema diagrams & Data Catalog
├── scripts/
│   ├── init_database.sql      # Database & Medallion schema setup
│   ├── bronze/                # DDL + PL/pgSQL ingestion procedure (COPY)
│   ├── silver/                # DDL + PL/pgSQL cleansing & deduplication procedure
│   └── gold/                  # Star Schema analytical views
├── tests/                     # Silver & Gold data quality validation scripts
└── LICENSE                    # MIT License
```

---

## 👤 Author

**Parag Sanjay Nashikkar**  
[LinkedIn](https://linkedin.com/in/parag-nashikkar) • [GitHub](https://github.com/Abyss12122) • paragnashikkar@gmail.com
