# End-to-End Real-Time Data Engineering Pipeline

## Overview

This project demonstrates an end-to-end real-time data engineering pipeline built using Apache Airflow, Apache Kafka, Apache Spark, PostgreSQL, Cassandra, and Docker.

The pipeline extracts user data from an external API, streams it through Kafka, processes it using Spark Structured Streaming, and stores the transformed data in Cassandra for scalable downstream access.

---

## Architecture

![Architecture](Data%20engineering%20architecture.png)

---

## Tech Stack

- Python
- Apache Airflow
- Apache Kafka
- Apache Spark Structured Streaming
- Apache Cassandra
- PostgreSQL
- ZooKeeper
- Schema Registry
- Confluent Control Center
- Docker & Docker Compose

---

## Project Workflow

### 1. Data Extraction

- Apache Airflow orchestrates the workflow.
- User data is fetched from the Random User API.
- Data is formatted and validated before streaming.

### 2. Data Streaming

- Kafka Producer publishes user events to the `users_created` topic.
- Kafka handles real-time event ingestion and buffering.
- ZooKeeper manages Kafka broker coordination.
- Schema Registry maintains message schema consistency.

### 3. Stream Processing

- Spark Structured Streaming consumes data from Kafka.
- Incoming JSON events are parsed and transformed.
- Spark performs real-time processing and enrichment.

### 4. Data Storage

- Processed records are written into Apache Cassandra.
- Cassandra provides scalable and fault-tolerant storage for analytical workloads.

### 5. Monitoring

- Confluent Control Center provides Kafka topic and broker monitoring.
- Airflow UI enables DAG monitoring and scheduling.

---

## Architecture Components

| Component | Purpose |
|------------|----------|
| Airflow | Workflow orchestration and scheduling |
| Kafka | Real-time event streaming platform |
| ZooKeeper | Kafka cluster coordination |
| Schema Registry | Schema management and validation |
| Spark Streaming | Real-time stream processing |
| Cassandra | Distributed NoSQL storage |
| PostgreSQL | Airflow metadata database |
| Control Center | Kafka monitoring dashboard |
| Docker | Containerized deployment |

---

## Project Structure

```bash
e2e-data-engineering-main/
│
├── dags/
│   └── kafka_stream.py
│
├── script/
│   └── entrypoint.sh
│
├── spark_stream.py
│
├── docker-compose.yml
│
├── requirements.txt
│
└── Data engineering architecture.png
```

---

## Kafka Data Flow

```text
Random User API
       │
       ▼
Apache Airflow
       │
       ▼
Kafka Producer
       │
       ▼
users_created Topic
       │
       ▼
Kafka Broker
       │
       ▼
Spark Streaming Consumer
       │
       ▼
Apache Cassandra
```

---

## Cassandra Schema

### Keyspace

```sql
CREATE KEYSPACE spark_streams
WITH replication = {
'class':'SimpleStrategy',
'replication_factor':1
};
```

### Table

```sql
CREATE TABLE created_users (
    id UUID PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    gender TEXT,
    address TEXT,
    post_code TEXT,
    email TEXT,
    username TEXT,
    registered_date TEXT,
    phone TEXT,
    picture TEXT
);
```

---

## Running the Project

### Clone Repository

```bash
git clone https://github.com/your-username/e2e-data-engineering-main.git
cd e2e-data-engineering-main
```

### Start Services

```bash
docker-compose up -d
```

### Verify Containers

```bash
docker ps
```

### Access Services

| Service | URL |
|----------|-----|
| Airflow UI | http://localhost:8080 |
| Kafka Control Center | http://localhost:9021 |
| Schema Registry | http://localhost:8081 |

---

## Key Features

- End-to-end real-time data pipeline
- Event-driven architecture using Kafka
- Workflow orchestration with Airflow
- Stream processing using Spark Structured Streaming
- Distributed storage using Cassandra
- Containerized deployment with Docker
- Kafka monitoring with Confluent Control Center

---

## Future Enhancements

- Dead Letter Queue (DLQ) implementation
- Data quality validation framework
- Kubernetes deployment
- Prometheus and Grafana monitoring
- CI/CD pipeline integration
- Multi-broker Kafka cluster
- Advanced Spark transformations

---

## Learning Outcomes

- Real-time data ingestion and streaming
- Kafka producer-consumer architecture
- Spark Structured Streaming concepts
- Workflow orchestration using Airflow
- Distributed NoSQL storage with Cassandra
- Containerized data engineering deployments
- Event-driven system design

---
