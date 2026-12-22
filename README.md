<div align="center">

# 🛒 IKEA Shopping Analytics Platform

### Operational Application · Data Warehouse · Sales Forecasting

<p>
  <img src="https://img.shields.io/badge/Java-Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/SQL%20Server-OLTP-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/Python-Data%20Engineering-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Star%20Schema-Warehouse-2874A6?style=for-the-badge" alt="Star Schema">
  <img src="https://img.shields.io/badge/XGBoost-Forecasting-AA4A44?style=for-the-badge" alt="XGBoost">
  <img src="https://img.shields.io/badge/Streamlit-Live%20Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

[**Launch the live analytics dashboard ↗**](https://saadawy-ai-ikea-shopping-dashboardapp-kpdswe.streamlit.app/)

**An end-to-end project connecting an operational retail application to an analytical warehouse, forecasting model, and interactive dashboard.**

</div>

---

## 🧭 Project overview

The platform has two connected layers:

1. **Operational system:** a Java Swing administration application backed by Microsoft SQL Server.
2. **Data and analytics extension:** synthetic sales-data generation, SQL Server extraction, dimensional modelling, an SQLite Star Schema warehouse, XGBoost forecasting, and a Streamlit dashboard.

The project demonstrates how transactional data can be transformed into structured analytical data for reporting and forecasting.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Java Swing Admin App] --> B[(SQL Server OLTP)]
    G[Sales Data Generator] --> B
    B --> C[Python ETL]
    C --> D[(SQLite Data Warehouse)]
    D --> E[XGBoost Forecasting]
    D --> F[Streamlit Analytics]
    E --> F
```

## 🧩 Main components

| Layer | Implementation | Responsibility |
|---|---|---|
| Operational app | Java Swing | Login, roles, product/order/user management, KPI dashboard |
| OLTP database | Microsoft SQL Server | Transactional retail data |
| Data generation | Python | Creates reproducible historical sales records for analytics experiments |
| ETL | Python | Extracts source data and transforms it into a Star Schema |
| Data warehouse | SQLite | Stores fact and dimension tables in `warehouse.db` |
| Forecasting | XGBoost | Predicts daily product sales using time-based features |
| Analytics UI | Streamlit | Displays sales performance and forecast results |

## 🗄️ Warehouse model

The ETL layer converts operational data into a dimensional model.

| Table | Role |
|---|---|
| `fact_sales` | Daily sales metrics by product |
| `dim_product` | Product attributes |
| `dim_date` | Calendar attributes for time-based analysis |

The Java application database includes tables for users, products, categories, orders, order items, carts, addresses, payments, and reviews.

### Data warehouse flow

```text
SQL Server (OLTP)
       │
       ▼
Python extraction and transformation
       │
       ▼
SQLite warehouse.db
       │
       ├──────────────► Analytics dashboard
       │
       └──────────────► XGBoost forecasting
```

## 🔮 Forecasting approach

The forecasting extension uses engineered calendar and historical features, including:

- Day of week and month
- Weekend indicator
- Previous-day and previous-week sales lags
- Seven-day rolling mean

Evaluation uses a **time-based split** (the last 15% of observations as the test period) rather than a random split. The project reports MAE and RMSE in its model outputs.

> **Data transparency:** the sales history generated for model development is synthetic because the original demonstration database contains too few transactions for a meaningful forecasting experiment. The pipeline structure is designed to process real transactional records when available.

## 🖥️ Live dashboard

[![Open Streamlit dashboard](https://img.shields.io/badge/Open%20Live%20Dashboard-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://saadawy-ai-ikea-shopping-dashboardapp-kpdswe.streamlit.app/)

The hosted dashboard uses a fixed data and model snapshot because the local SQL Server instance is not exposed to the public internet.

## 🖼️ Screenshots and diagrams

### Database design

![Database ER diagram](https://raw.githubusercontent.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform/main/Images/1-%20database-er-diagram.png)

### SQL Server schema

![Database schema script](https://raw.githubusercontent.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform/main/Images/2-%20database-script.png)

### Desktop application

| Login | Dashboard |
|---|---|
| ![Login screen](https://raw.githubusercontent.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform/main/Images/3-%20java-app-login.png) | ![Desktop dashboard](https://raw.githubusercontent.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform/main/Images/4-%20java-app-dashboard.png) |

### Streamlit analytics

![Streamlit sales dashboard](https://raw.githubusercontent.com/Saadawy-AI/Ikea-Shopping-Data-ML-Platform/main/Images/7-%20streamlit-dashboard.png)

## 🗂️ Repository structure

```text
Ikea-Shopping-Data-ML-Platform/
├── java-app/          # Java Swing application and SQL Server scripts
├── data_generation/   # Historical sales-data generator
├── etl/               # SQL Server → Star Schema ETL
├── ml/                # XGBoost sales forecasting
├── dashboard/         # Streamlit dashboard
├── Images/            # Screenshots and diagrams
└── requirements.txt   # Python-layer dependencies
```

## 🚀 Run the data and ML pipeline

The Python layer connects to the same SQL Server database used by the desktop application. Update local database connection settings where required.

```bash
pip install -r requirements.txt

# 1. Generate historical sales data
cd data_generation
python generate_sales_data.py

# 2. Build the analytical warehouse
cd ../etl
python etl_pipeline.py

# 3. Train the forecast model
cd ../ml
python train_forecast_model.py

# 4. Start the dashboard
cd ../dashboard
streamlit run app.py
```

To launch the desktop application, first execute `java-app/script.sql` in SQL Server, configure the database connection in the Java application, and run it from the project or its provided launcher.

## 🔭 Potential extensions

- Schedule recurring ingestion and ETL with Apache Airflow.
- Migrate the analytical warehouse to a managed warehouse as scale requirements grow.
- Add data-quality checks and pipeline monitoring.
- Add inventory analytics and anomaly detection.

## 👤 Author

**Muhammad Mostafa Saadawy**  
[GitHub](https://github.com/Saadawy-AI) · [LinkedIn](https://www.linkedin.com/in/muhammad-saadawy) · [Portfolio](https://saadawy-portfolio.vercel.app)

---

<p align="center"><sub>Data Engineering · Dimensional modelling · Retail analytics · Forecasting</sub></p>

<!-- Profile repository ordering refresh: position 5 of 14 -->
