# Production Rollup Engine

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![Django](https://img.shields.io/badge/django-5.x-green.svg)
![DRF](https://img.shields.io/badge/django_rest_framework-api-red.svg)
![PostgreSQL](https://img.shields.io/badge/database-postgresql-blue.svg)
![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)

A **deterministic production rollup engine** designed to simulate and aggregate oil & gas production across a hierarchical network of wells, manifolds, gathering systems, and processing plants.

The system processes raw production data, propagates flows across the network, and produces consistent rollup results including production totals, allocation, and cumulative metrics.

This project demonstrates how complex industrial production systems can be implemented as a clean backend architecture using **Django REST Framework**.

---

# Key Features

- Production **network graph modelling**
- Deterministic **rollup engine**
- **Source vs Result** calculation model
- **Hierarchical aggregation** of production data
- **Cumulative production tracking**
- **Demand vs supply balancing**
- Clean **service-layer architecture**
- RESTful APIs for **data ingestion and execution**
- Designed for **auditability and reproducibility**

---

# Production Network Model

The engine represents the production system as a **directed graph**.

Example topology:


Well
↓
Manifold
↓
Gathering Station
↓
Processing Plant
↓
Buyer / Market


Each node may represent:

- Well
- Manifold
- Gathering Station
- Processing Plant
- Buyer / Market

Production flows through the network and is aggregated at each level.

---

# System Architecture


Clients (Web / BI / Admin)
│
▼
Django REST API
│
▼
Rollup Execution Layer
│
┌──────────┴───────────┐
│ │
▼ ▼
Graph Builder Calculation Engine
(Network Model) (Business Rules)
│
▼
PostgreSQL Database


Core layers:

- **API Layer** – exposes endpoints
- **Graph Builder** – builds runtime production network
- **Calculation Engine** – deterministic rollup logic
- **Persistence Layer** – input/output storage

---

# Rollup Execution Flow


INPUT DATA
│
▼
RESET NODES
│
▼
BUILD NETWORK
│
▼
CALCULATE PRODUCTION
│
▼
ALLOCATE & ROLLUP
│
▼
COMPUTE CUMULATIVE
│
▼
RESULT OUTPUT


---

# Database ERD


Network
│
├── Node
│ │
│ └── Edge
│
└── RollupCase
│
├── ProductionInput
│
└── RollupResult


Main entities:

| Table | Purpose |
|------|--------|
Network | Production network definition |
Node | Production entity |
Edge | Flow relationship between nodes |
RollupCase | Simulation / calculation run |
ProductionInput | Raw production inputs |
RollupResult | Calculated rollup outputs |

---
