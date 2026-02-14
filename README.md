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

## 🛠️ Tech Stack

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
