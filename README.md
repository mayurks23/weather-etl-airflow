# 🚀 Weather ETL Pipeline using Apache Airflow + Astro + Docker

This project demonstrates an end-to-end ETL pipeline built using:

- Apache Airflow
- Astro CLI
- Docker
- PostgreSQL
- Open Meteo API

## 📌 Architecture

Extract → Transform → Load  
Weather API → Airflow DAG → PostgreSQL

## 📊 Airflow DAG

![DAG Graph](screenshots/dag-run-nodes.png)

## 🗄 PostgreSQL Output

![Postgres Data](screenshots/postgres-data.png)

## <img width="16" height="16" alt="image" src="https://github.com/user-attachments/assets/e51dded6-8985-4376-91b8-89ef127452c2" /> Docker Running 
![Docker Running](screenshots/docker-running.png)

## Tech Stack

- Apache Airflow
- Astro Runtime
- Docker
- PostgreSQL
- DBeaver

## 🔄 Pipeline Steps

1. Extract live weather data using HTTP Hook
2. Transform and structure JSON response
3. Load data into PostgreSQL
4. Scheduled to run daily

## 📊 Features

- Modular DAG design
- Secure Airflow connections
- Containerized development
- Persistent Docker volumes
- Production-ready structure

## 🚀 How to Run

```bash
astro dev start
