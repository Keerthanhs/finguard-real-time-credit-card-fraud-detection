# FinGuard – Real-Time Credit Card Fraud Detection

An end-to-end real-time data engineering project built using **Databricks**, **Apache Kafka**, **PySpark**, and **Spark Structured Streaming** to identify suspicious credit card transactions and generate real-time fraud alerts.

## Project Overview

FinGuard is a real-time credit card fraud detection platform designed for a banking use case. It continuously ingests transaction data, combines it with fraud watchlist information and customer master data, and identifies potentially fraudulent or high-value transactions.

The solution follows the **Bronze–Silver–Gold Medallion Architecture** using Delta Lake and provides automated email alerts and a monitoring dashboard for operational visibility.

## Architecture

The project integrates three data sources:

- **Confluent Apache Kafka:** Live credit card transactions.
- **JSON Files:** Continuously arriving fraud watchlist updates.
- **Neon PostgreSQL:** Customer master data.

### Data Processing Flow

1. **Data Ingestion**
   - Kafka transactions using Spark Structured Streaming.
   - Fraud watchlist JSON files using Databricks Auto Loader.
   - Customer master data using Lakeflow Connect.

2. **Bronze Layer**
   - Ingests and stores raw data from the source systems.

3. **Silver Layer**
   - Parses, cleans, standardizes, and validates incoming records.
   - Applies data quality checks.

4. **Gold Layer**
   - Identifies high-value transactions.
   - Detects transactions matching fraud watchlists.
   - Performs tumbling and sliding window aggregations.

5. **Consumption**
   - Sends real-time fraud alert emails using Gmail SMTP.
   - Provides transaction monitoring through Databricks dashboards.

6. **Orchestration and Governance**
   - Lakeflow Jobs for pipeline orchestration.
   - Unity Catalog for data governance.

## Key Features

- Real-time transaction ingestion from Apache Kafka.
- Incremental JSON ingestion using Auto Loader.
- PostgreSQL customer data integration.
- Bronze, Silver, and Gold data processing architecture.
- Stream-static and stream-stream joins.
- Stateful and stateless stream processing.
- Watermarking for late-arriving data.
- Tumbling and sliding window aggregations.
- Declarative data quality checks.
- Automated email alerts for suspicious transactions.
- Near-real-time fraud monitoring dashboard.
- Pipeline orchestration and data governance.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Data Platform | Databricks |
| Programming | Python, PySpark, SQL |
| Stream Processing | Apache Spark Structured Streaming |
| Messaging | Confluent Apache Kafka |
| Data Ingestion | Auto Loader, Lakeflow Connect |
| Data Pipelines | Lakeflow Spark Declarative Pipelines |
| Storage | Delta Lake |
| Database | Neon PostgreSQL |
| Governance | Unity Catalog |
| Orchestration | Lakeflow Jobs |
| Notifications | Gmail SMTP |
| Visualization | Databricks Dashboards |

## Dashboard & Monitoring

The Databricks dashboard provides operational insights through:

- Total transactions and alerts.
- Average transaction amount.
- High-risk customer count.
- Alert trends over time.
- Alert type breakdown.
- Transaction volume by minute.
- Merchant and payment-channel analytics.
- Risk-level distribution.

The dashboard is configured to refresh every minute.

## Fraud Detection Scenarios

**1. High-Value Transaction Detection**

Identifies transactions where the transaction amount exceeds the customer's configured transaction limit using a stream-static join.

**2. Fraud Watchlist Matching**

Identifies transactions made using cards present in the fraud watchlist through a stream-stream join with watermarks.

Both scenarios generate automated email alerts containing relevant transaction and alert details.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building end-to-end streaming data pipelines.
- Working with Apache Kafka and Spark Structured Streaming.
- Implementing the Medallion Architecture.
- Handling stateful and stateless transformations.
- Managing late-arriving events using watermarks.
- Implementing streaming joins and window aggregations.
- Building data quality checks and monitoring solutions.
- Integrating multiple data sources into a unified data platform.

## Project Information

**Project:** FinGuard – Real-Time Credit Card Fraud Detection  
**Platform:** Databricks Free Edition  
**Architecture:** Medallion Architecture (Bronze → Silver → Gold)  
**Project Duration:** 4 Months

---

*Built as an end-to-end data engineering project to explore real-time data ingestion, stream processing, fraud detection, and analytics using the Databricks ecosystem.*
