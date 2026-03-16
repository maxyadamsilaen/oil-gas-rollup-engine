![Python](https://img.shields.io/badge/python-3.x-blue)
![Django](https://img.shields.io/badge/django-backend-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)


# Oil & Gas Production Forecasting & Analytics Platform

Backend systems for production forecasting, analytics, and operational data platforms used by reservoir engineers and planning teams to support oil and gas production decision-making.

This platform processes large volumes of well production data across multiple assets and enables engineering teams to simulate production scenarios, evaluate asset performance, and generate corporate-level production forecasts.

---

## Overview

Oil and gas production planning requires complex analysis of historical production data, future forecast scenarios, and hierarchical reporting across assets.

This backend platform powers production analytics systems that allow engineering teams to:

- simulate long-term production forecasts
- compare multiple development scenarios
- aggregate production data from wells to corporate level
- analyze asset performance across fields
- support data-driven operational planning

The system processes large operational datasets and exposes APIs used by analytics dashboards and engineering tools.

---

## Key Capabilities

### Production Forecasting

Supports multi-year production forecasting used for long-term asset planning.

Engineering teams can simulate multiple production outlooks and evaluate different operational strategies.

---

### Hierarchical Production Rollup

Implements a rollup engine that aggregates production volumes across operational structures:
Well
↓
Gathering System
↓
Field
↓
Corporate Reporting


This enables enterprise-level reporting and production planning across multiple assets.

---

### Scenario Simulation

Supports multiple forecasting scenarios such as:

- base production outlook
- alternative development plans
- program-level production strategies

Engineers can compare multiple forecast scenarios to evaluate future production impact.

---

### Operational Data APIs

Provides REST APIs used by analytics dashboards and internal engineering tools.

The APIs support retrieval of:

- production datasets
- forecast scenarios
- aggregated production metrics
- program-level analytics

---

## System Architecture

<p align="center">
  <img src="workflow%20diagram.png" width="500">
</p>

Well Production Data
↓
Data Ingestion APIs
↓
Production Data Storage
(SQL Server / PostgreSQL)
↓
Forecast Processing Engine
↓
Production Rollup Engine
(Well → Gathering → Field → Corporate)
↓
Scenario Simulation Engine
↓
Analytics APIs
↓
Engineering Dashboards


The architecture supports large-scale production datasets and high-performance forecasting queries.

---

## Key Components

### Forecast Processing Engine

Processes raw production inputs and generates structured forecasting datasets used by engineering simulations.

Handles multi-year production outlook calculations across multiple assets.

---

### Production Rollup Engine

Aggregates production volumes across hierarchical operational structures.

Supports cumulative production calculations for:

- Oil
- Gas
- Condensate

---

### Data Pipelines

Transforms raw production inputs into structured datasets used by analytics and forecasting engines.

Handles asset-level aggregation and time-series production data processing.

---

### Analytics APIs

Expose production datasets and forecasting results through REST APIs consumed by analytics dashboards.

Supports filtering, scenario comparisons, and program-level data retrieval.

---

## Technology Stack

### Backend

- Python
- Django
- Flask

### Databases

- SQL Server

### Infrastructure

- Docker
- Redis

### Architecture

- REST APIs
- Data Pipelines
- Forecast Processing Engines

---

## Performance & Data Scale

The platform is designed to handle large operational datasets including:

- multi-asset production datasets
- historical well production time series
- multi-year forecasting scenarios
- corporate-level production aggregation

Database query optimization and data model design were implemented to support high-performance analytics workloads.

---

## Impact

This platform enabled reservoir engineering and production planning teams to:

- simulate long-term production scenarios
- evaluate asset performance across multiple fields
- improve data-driven decision making
- support corporate production planning initiatives

It also improved performance of forecasting calculations and large dataset queries used by internal analytics tools.

---

## Use Cases

- Production forecasting simulation
- Asset development planning
- Corporate production reporting
- Engineering analytics dashboards
- Operational production monitoring

---
