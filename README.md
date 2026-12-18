# 🏗️ Complete Data Engineering Course — Databricks Lakehouse

![Databricks](https://img.shields.io/badge/Platform-Databricks-FF3621?logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Engine-Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-017CEE)
![Python](https://img.shields.io/badge/Language-Python%20%2F%20PySpark-3776AB?logo=python&logoColor=white)
![Unity Catalog](https://img.shields.io/badge/Governance-Unity%20Catalog-00A3E0)

> A hands-on, end-to-end Data Engineering learning repository built entirely on the **Databricks Lakehouse Platform** — covering ingestion, dimensional modeling, Spark internals, the DataFrame API, and (in progress) streaming, declarative pipelines, orchestration, and more.

---

## 📖 About This Repository

This repo documents my journey through a **complete Data Engineering course**. Every section pairs concept labs (`labs/`) with graded assignments (`Assignments/`) and architecture diagrams (`docs/`). All work runs on Databricks with **Unity Catalog** governance and is version-controlled through **Databricks Git folders**.

The repository is a living project: new sections, folders, and data models will be added as the course progresses.

---

## 🗺️ Course Roadmap

Track progress as sections are completed. ✅ = finished, 🔄 = in progress, ⬜ = planned.

| # | Section | Status | Artifacts |
| --- | --- | --- | --- |
| S01 | Lakehouse Architecture & Fundamentals | ✅ | `Assignments/assignment_s1`, `docs/architecture_s01 (1).png` |
| S02 | Dimensional Modeling (Star & Snowflake Schemas) | ✅ | `labs/s02_star_schema`, `Assignments/assignment_s2`, `docs/` diagrams |
| S03 | How Apache Spark Works (Driver, Executors, Jobs/Stages/Tasks) | ✅ | `labs/s03_how_spark_works`, `Assignments/assignment_s3` |
| S04 | DataFrame API Essentials | ✅ | `labs/s04_dataFrame_API_essnl` |
| S05 | Joins, Aggregations and Windows | ⬜ | _planned_ |
| S06 | Medallion Architecture (Bronze → Silver → Gold) | ⬜ | _planned_ |
| S07 | Streaming & Structured Streaming / Auto Loader | ⬜ | _planned_ |
| S08 | Lakeflow Spark Declarative Pipelines (expectations, streaming tables) | ⬜ | _planned_ |
| S09 | Lakeflow Jobs, orchestration & scheduling | ⬜ | _planned_ |
| S10 | Data governance, sharing & performance optimization | ⬜ | _planned_ |
| S11 | Capstone end-to-end project | ⬜ | _planned_ |

> **Note:** Update this table (status, artifacts, new rows) after finishing each section — it is the single source of truth for course progress.

---

## 📂 Repository Structure

```text
complete-de-course/
├── README.md                  # This file — course overview & progress tracker
├── labs/                      # Hands-on concept labs (one notebook per section)
│   ├── load_orders_table      # Ingesting & loading raw orders data into Delta tables
│   ├── s02_star_schema        # Designing & implementing a Star Schema model
│   ├── s03_how_spark_works    # Spark architecture: Driver/Executor, jobs, stages, tasks
│   └── s04_dataFrame_API_essnl# DataFrame API essentials (selects, filters, aggregations)
├── Assignments/               # Graded exercises per section
│   ├── assignment_s1          # S01 exercises — Lakehouse architecture fundamentals
│   ├── assignment_s2          # S02 exercises — data engineering hands-on
│   └── assignment_s3          # S03 exercises — Spark internals
├── docs/                      # Architecture diagrams & design documentation
│   ├── architecture_s01 (1).png
│   ├── star_schema_img.png
│   └── snowfalke_schema_img.png
├── pipelines/                 # ⬜ (planned) Lakeflow Spark Declarative Pipeline code
├── streaming/                 # ⬜ (planned) Structured Streaming / Auto Loader labs
├── jobs/                      # ⬜ (planned) Lakeflow Jobs & orchestration definitions
├── sql/                       # ⬜ (planned) Standalone SQL queries & views
├── dashboards/                # ⬜ (planned) AI/BI dashboards built on the gold layer
└── projects/                  # ⬜ (planned) Capstone & mini-projects
```

### Naming Conventions

* **Labs:** `sNN_<topic>` — one notebook per course section.
* **Assignments:** `assignment_sNN` — one notebook per section's exercises.
* **Planned folders:** create them when the related section starts, then remove the ⬜ marker above.

---

## 🏗️ Data Architecture

### System Architecture — Lakehouse on Databricks (Section 01)

![Architecture Diagram](docs/architecture_s01%20%281%29.png)

### Star Schema (Section 02)

![Star Schema](docs/star_schema_img.png)

### Snowflake Schema (Section 02)

![Snowflake Schema](docs/snowfalke_schema_img.png)

---

## 🗄️ Databricks Environment (Unity Catalog)

All coursework lives in the **`workspace`** catalog under the **`default`** schema, following a medallion-style layout:

| Layer | Purpose | Tables & Assets |
| --- | --- | --- |
| 📥 Landing / Raw | Raw files ingested via the UC volume | Volume: `/Volumes/workspace/default/raw` |
| 🥉 Bronze | Unprocessed ingested data | `orders_bronze`, `order_items_bronze`, `customers_bronze`, `products_bronze`, `stores_bronze`, `products_raw` |
| 🥈 Silver | Cleaned, validated, quarantined | `orders_silver`, `orders_quarantine` |
| 🥇 Gold | Dimensional model for analytics | `fact_order_line`, `dim_date`, `dim_customer`, `dim_product`, `dim_product_sf`, `dim_category`, `dim_store` |
| 🔧 Working | Scratch / exercise tables | `orders` |

> **Note:** This inventory reflects the catalog at the time of writing. Extend it as new schemas (e.g. `workspace.silver`, `workspace.gold`) and layers are introduced in later sections.

---

## 🛠️ Tech Stack

* **Platform:** Databricks Lakehouse (Git-folder synced workspace)
* **Storage format:** Delta Lake (ACID transactions, time travel)
* **Governance:** Unity Catalog (`catalog.schema.table` three-level namespace)
* **Compute:** Apache Spark — Driver & Executor architecture
* **Languages:** Python (PySpark) & SQL
* **Data modeling:** Star Schema & Snowflake Schema (Kimball dimensional modeling)
* **Version control:** Git via Databricks Git folders

---

## 🚀 How to Run

1. Clone this repository into your **Databricks workspace** using **Git folders**.
2. Attach a **Unity Catalog-enabled serverless compute / cluster** or **SQL warehouse** to a notebook in `labs/` or `Assignments/`.
3. All notebooks target `workspace.default.*` tables and the `/Volumes/workspace/default/raw` volume — adjust catalog/schema/volume names if running in a different workspace.
4. Run notebooks **in section order** (S01 → S02 → …), as later labs build on tables created earlier.

---

## 📝 Maintaining This README

As each section is completed:

1. Update the **Course Roadmap** table (status ⬜ → 🔄 → ✅, add artifact links).
2. Add new notebooks to the **Repository Structure** tree and **Naming Conventions**.
3. Refresh the **Databricks Environment** inventory with any new tables, schemas, or volumes.
4. Add new diagrams to `docs/` and embed them under **Data Architecture**.
5. Commit & push via the Databricks Git folder so the repo stays in sync.

---

## 📜 License & Usage

Personal learning repository. Reuse of code is welcome with attribution.
