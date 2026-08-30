# ✈️ Real-Time Flight Data Medallion Pipeline using Apache Airflow & Snowflake

An end-to-end **Data Engineering project** that automates the ingestion, transformation, and loading of real-time flight data into **Snowflake** using the **Medallion Architecture (Bronze, Silver, Gold)**. The pipeline is orchestrated with **Apache Airflow** and containerized using **Docker Compose** for reproducible local execution.

---

## 📌 Project Overview

This project demonstrates how modern data engineering pipelines are built using Airflow and Snowflake. Raw flight JSON data is ingested into the Bronze layer, cleaned and standardized in the Silver layer, and transformed into business-ready Gold tables for analytics and reporting.

The pipeline is fully orchestrated through Airflow DAGs and designed with modular ETL stages that can be monitored, scheduled, and extended.

---

## 🎯 Objectives

* Build an automated ETL pipeline using Apache Airflow.
* Implement the Medallion Architecture (Bronze, Silver, Gold).
* Transform semi-structured flight JSON data into curated analytical datasets.
* Load processed data into Snowflake for querying and reporting.
* Containerize the complete Airflow environment using Docker Compose.

---

## 🏗️ Architecture

> High-level architecture of the pipeline.

![Architecture](ARCHITECTURE/Architecture.png)

### Pipeline Flow

1. **Data Ingestion** – Collect raw flight JSON data.
2. **Bronze Layer** – Store raw ingested data without modifications.
3. **Silver Layer** – Clean, validate, and transform flight records.
4. **Gold Layer** – Create analytics-ready tables and KPIs.
5. **Snowflake** – Store curated datasets for reporting and analysis.

---

## ⚙️ Tech Stack

| Category               | Technologies           |
| ---------------------- | ---------------------- |
| Programming Language   | Python                 |
| Workflow Orchestration | Apache Airflow         |
| Data Warehouse         | Snowflake              |
| Containerization       | Docker, Docker Compose |
| Data Format            | JSON                   |
| Query Language         | SQL                    |

---

## 📂 Project Structure

```text
AIRFLOW SNOWFLAKE PROJECT ALL MATERIALS
│
├── ARCHITECTURE/
│   └── Architecture.png          # System architecture diagram
│
├── CODE/
│   ├── dags/                     # Airflow DAGs
│   ├── scripts/                  # ETL scripts
│   ├── sql/                      # Snowflake SQL scripts
│   ├── docker-compose.yml        # Airflow services
│   └── requirements.txt          # Project dependencies
│
├── DOCUMENTATION/
│   └── DOCUMENTATION.md          # Project documentation
│
└── README.md
```

---

## 🔄 Medallion Architecture

### 🟤 Bronze Layer

* Ingest raw flight JSON data.
* Preserve source data without transformation.
* Serve as the historical raw data layer.

### ⚪ Silver Layer

* Remove duplicates and null values.
* Standardize column names and data types.
* Apply business validation and cleansing.

### 🟡 Gold Layer

* Generate curated datasets for analytics.
* Build aggregated tables and KPIs.
* Optimize data for business reporting in Snowflake.

---

## 🚀 ETL Workflow

The Airflow pipeline automates the complete data flow:

* Extract flight data from JSON source files.
* Load raw data into the Bronze layer.
* Execute transformation tasks for the Silver layer.
* Generate Gold-layer analytical tables.
* Load final datasets into Snowflake.

Each stage is implemented as independent Airflow tasks, enabling scheduling, monitoring, and retry mechanisms.

---

## 🐳 Running the Project Locally

### Start Airflow Services

```bash
docker compose up -d
```

### Access Airflow

* Airflow UI: `http://localhost:8080`

### Trigger the Pipeline

* Open the Airflow UI.
* Enable the DAG.
* Trigger the workflow manually or through scheduling.

---

## ❄️ Snowflake Integration

The pipeline loads transformed datasets into Snowflake, where curated tables can be queried for reporting and dashboard creation.

Typical outputs include:

* Flight summaries.
* Delay analysis.
* Airline performance metrics.
* Airport-level KPIs.

---

## 📊 Key Features

* End-to-end ETL pipeline orchestration.
* Medallion Architecture implementation.
* Automated task scheduling with Airflow.
* Snowflake data warehouse integration.
* Modular and Dockerized project structure.
* Scalable design for additional datasets and transformations.

---

## 📈 Learning Outcomes

This project demonstrates practical experience with:

* Apache Airflow DAG development.
* Snowflake data loading and SQL transformations.
* Dockerized workflow orchestration.
* Data pipeline design using Bronze, Silver, and Gold layers.
* Building analytics-ready datasets from semi-structured JSON data.

---

## 🔮 Future Enhancements

* Incremental data loading.
* Data quality validation using Airflow checks.
* Alerting and monitoring for pipeline failures.
* Dashboard integration using Power BI or Tableau.
* CI/CD pipeline for automated deployment.

---

## 👩‍💻 Author

**Preetha D**

Master's in Mathematics | Data Engineering & AI Enthusiast

This project was built to gain hands-on experience in designing production-style ETL pipelines using Apache Airflow, Snowflake, Docker, and SQL.
