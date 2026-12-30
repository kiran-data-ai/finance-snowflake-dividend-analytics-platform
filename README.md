 # Finance – Snowflake Dividend Analytics Platform

## 1. Project Overview

An end-to-end data engineering project designed to build a dividend income planning and analytics platform using Snowflake, dbt, Python and Apache Airflow.

The project focuses initially on the **UK investment market**, bringing together dividend history, market prices, investment reference data and portfolio holdings to help investors plan and monitor dividend income.

**Business scenario:**

An investor wants to generate £2,000 per month (£24,000 annually) from dividend-paying investments.

The platform will analyse investment data to estimate the indicative capital required, assess portfolio composition, forecast expected income and compare actual dividend payments against expectations.

The architecture will be designed to support future expansion into India and USA markets.

## 2. Business Objectives and Use Cases

The platform will support the following business requirements:

1. **Income Target Planning:** Calculate indicative investment capital required to achieve a target monthly or annual dividend income.
2. **Investment Analysis:** Analyse dividend-paying equities, investment trusts and ETFs based on historical distributions, yields and payment frequency.
3. **Dividend Income Forecasting:** Calculate expected income by investment, asset class and payment month.
4. **Dividend History Analysis:** Identify dividend growth, reductions, suspensions and changes in payment frequency.
5. **Income Monitoring:** Compare expected dividend income against actual payments received.
6. **Portfolio Analytics:** Analyse investment allocation, income contribution and concentration across individual holdings and asset classes.

## 3. Project Scope

| Area | Initial implementation |
|---|---|
| Country | United Kingdom |
| Base currency | GBP (£) |
| Investment categories | Equities, investment trusts and ETFs |
| Source data | Dividend declarations, payment history, market prices and investment reference data |
| Portfolio data | Holdings, quantities and investment values |
| Future expansion | India (INR) and USA (USD) |

Country, currency and investment reference information will be designed to support additional markets without hardcoding UK-specific assumptions throughout the transformation logic.

## 4. Technology Stack

| Technology | Responsibility |
|---|---|
| Python | API integration, data extraction and ingestion |
| AWS S3 | Raw data landing and source file storage |
| Snowflake | Central data warehouse and SQL processing |
| dbt | Data transformation, modelling, testing and documentation |
| Apache Airflow | End-to-end workflow orchestration |
| SQL | Data processing and business calculations |
| Git / GitHub | Version control and CI/CD |
| BI Tool | Reporting and visualisation |

## 5. High-Level Data Architecture

```text
 External Data Sources
 (Dividends / Prices / Investments)
              |
       Python Ingestion
              |
           AWS S3
              |
       Snowflake RAW
              |
       dbt Transformations
              |
   +----------+-----------+
   |          |           |
 STAGING  INTERMEDIATE   CORE
   |          |           |
   +----------+-----------+
              |
        GOLD / MARTS
              |
   +----------+-----------+
   |          |           |
  Income   Dividend    Portfolio
 Planning  Analytics   Analytics
              |
        Reporting / BI
```

**Apache Airflow** orchestrates the pipeline across ingestion, Snowflake loading, dbt execution, data quality checks and reporting readiness.

## 6. Data Warehouse and Transformation Design

The Snowflake warehouse will use the following logical layers:

- **RAW:** Preserve source data, ingestion metadata and historical source records.
- **STAGING:** Standardise, cleanse, deduplicate and validate source datasets.
- **INTERMEDIATE:** Integrate investment, dividend, price and portfolio information and prepare reusable business logic.
- **CORE:** Build reusable business entities and integrated datasets, such as investments, portfolios, holdings and dividend events.
- **GOLD / ANALYTICS MARTS:** Produce business-ready datasets for income forecasting, dividend analysis and portfolio reporting.

dbt will manage transformations across these layers, including incremental models, snapshots, reusable macros, data tests, documentation and lineage.

## 7. Project Implementation Steps

The project will be developed progressively, following an end-to-end data engineering lifecycle.

| Phase | Implementation activities |
|---|---|
| **1. Business Requirements & Source Analysis** | Define income-planning requirements, identify UK investment categories, assess available dividend and market data sources, and establish source-to-target requirements. |
| **2. Data Modelling & Architecture** | Design the data flow, Snowflake schemas, logical data models, source entities, relationships and RAW-to-GOLD transformation strategy. |
| **3. Python Data Ingestion** | Develop API/file ingestion pipelines, handle pagination, rate limits, authentication, exceptions and retries. Implement initial historical loads and incremental extraction. |
| **4. AWS S3 & Snowflake Loading** | Implement raw data landing, file organisation, Snowflake stages, file formats, COPY INTO loading, ingestion metadata and load auditing. |
| **5. Snowflake Data Warehouse Development** | Create warehouse objects, databases, schemas, tables and appropriate storage structures. Implement SQL operations, MERGE processing and incremental data handling. |
| **6. dbt Transformation Development** | Build staging, intermediate, core and Gold models. Implement materialisations, incremental models, snapshots, macros, seeds, tests, documentation and lineage. |
| **7. Business Analytics Implementation** | Develop income target calculations, expected dividend cashflows, dividend history analysis, portfolio allocation and actual-versus-expected income models. |
| **8. Airflow Orchestration** | Build DAGs to coordinate ingestion, S3 landing, Snowflake loading, dbt execution and validation. Implement scheduling, dependencies, retries and failure handling. |
| **9. Data Quality & Reconciliation** | Implement source-to-target reconciliation, duplicate checks, null validation, business-rule tests, income calculation checks and pipeline audit controls. |
| **10. Monitoring & Performance Optimisation** | Monitor pipeline execution, identify failures, analyse Snowflake query performance, optimise dbt models and address inefficient data processing. |
| **11. CI/CD & Deployment** | Implement Git workflows, environment-specific configurations, automated testing and deployment practices for development and production environments. |
| **12. Reporting & Documentation** | Publish analytical datasets, build reporting views and document architecture, data models, business rules, pipeline dependencies and operational procedures. |

## 8. Expected Analytical Outputs

The completed platform will provide:

- Target monthly and annual income versus indicative capital requirements.
- Expected dividend income by investment and asset class.
- Monthly dividend payment calendar.
- Historical dividend growth, reductions and suspensions.
- Expected versus actual dividend income.
- Portfolio value, allocation and income concentration.
- Historical income trends and forecast comparisons.

## 9. Data Engineering Concepts Demonstrated

The project will provide hands-on experience with:

- API ingestion, batch processing and incremental loading.
- Data warehousing and dimensional data modelling.
- Snowflake stages, file loading, MERGE, Streams and Tasks where appropriate.
- dbt model dependencies, materialisations, snapshots, macros and automated tests.
- SQL transformations and analytical calculations.
- Airflow DAG design, task dependencies, scheduling and retries.
- Data quality, reconciliation, lineage and auditability.
- Monitoring, performance optimisation and failure recovery.
- Git-based CI/CD and environment management.

## 10. Future Enhancements

The initial implementation will focus exclusively on the UK market. The following are planned extensions:

- India investment market integration (INR).
- USA investment market integration (USD).
- Multi-currency portfolio analytics.
- Country-specific market calendars and tax considerations.
- Additional income-generating investment categories.
- Advanced dividend sustainability and income scenario analysis.

## 11. Project Objective

Demonstrate the design and implementation of a realistic, end-to-end financial data engineering platform, using a straightforward business problem to showcase modern data ingestion, cloud warehousing, transformation, orchestration, data quality, monitoring and analytics capabilities.

**Initial market:** United Kingdom  
**Base currency:** GBP (£)  
**Core technologies:** Python, AWS S3, Snowflake, dbt and Apache Airflow  
**Project type:** End-to-end Data Engineering Portfolio Project
