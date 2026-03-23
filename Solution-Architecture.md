# Solution Architecture

This page presents the high-level architecture of the SCARS solution.

## 1. Overview

SCARS was designed as an analytical platform for consolidating and visualizing strategic project costs.

The solution was structured to support:

- ingestion of source data provided by the client;
- transformation of raw data into an analytical model;
- storage of structured historical data in a Data Warehouse;
- exposure of analytical information through backend services;
- visualization of dashboards and analytical views in the frontend. 

## 2. Architectural Style

The solution follows a layered analytical architecture composed of:

- source data layer;
- staging layer;
- transformation and consolidation layer;
- analytical storage layer;
- application layer;
- presentation layer.

This structure separates raw ingestion, business transformation, analytical persistence, and user-facing visualization.

## 3. Main Components

### 3.1 Source Data Layer
The current scope of the project uses **CSV files provided by the client** as the official input source.

In the current exercise scope, API integration with ERP or PLM systems must **not** be considered, because no technical API documentation is available and no API contract was provided. 

### 3.2 Staging Layer
The staging layer is responsible for receiving and temporarily storing imported source data before analytical transformation.

Its main responsibilities are:

- receiving valid CSV input files;
- performing minimal structural validation;
- preserving imported raw data;
- preparing data for transformation into the dimensional model. 

### 3.3 Transformation and Consolidation Layer
This layer applies the business and analytical rules required to transform source data into the dimensional Data Warehouse model.

Its responsibilities include:

- data normalization and mapping;
- relationship resolution between programs, projects, materials, tasks, and time records;
- generation of analytical facts and dimensions;
- cost consolidation;
- preparation of budget and financial health indicators. 

### 3.4 Data Warehouse Layer
The analytical storage layer is implemented in **PostgreSQL**.

The Data Warehouse stores structured historical and multidimensional data to support the dashboards and analytical screens of the system.

The model is based on **star schema** and **snowflake schema** concepts. 

### 3.5 Backend Layer
The backend is implemented in **Python with Django**.

Its main responsibilities are:

- exposing analytical endpoints to the frontend;
- applying filters such as period, program, and project;
- returning indicators, charts, tables, and metadata;
- providing standardized responses for success, error, and no-data scenarios;
- exposing the last data refresh timestamp;
- supporting traceability and audit-oriented queries. 

### 3.6 Frontend Layer
The frontend is implemented in **Vue.js with TypeScript**.

Its responsibilities include:

- rendering dashboards and analytical screens;
- applying filters and updating views dynamically;
- presenting indicators, charts, and summary tables;
- handling loading, empty-state, and error-state behavior;
- supporting analytical navigation and export interactions. 

## 4. Current Data Flow

The current high-level data flow of the solution is:

1. CSV source files are received from the client.
2. Files are validated and loaded into the staging layer.
3. Transformation and consolidation rules prepare the dimensional analytical model.
4. PostgreSQL stores the resulting facts and dimensions in the Data Warehouse.
5. Django backend endpoints expose the analytical data required by the application.
6. Vue.js frontend renders dashboards, filters, charts, tables, and analytical views for users. 

## 5. Analytical Outputs Supported by the Architecture

The architecture was designed to support outputs such as:

- main dashboard;
- materials analysis screen;
- technical labor analysis screen;
- consolidated cost analysis;
- budget and financial health views;
- load history, traceability, and audit-related information. :contentReference[oaicite:3]{index=3} :contentReference[oaicite:4]{index=4}

## 6. Traceability and Operational Monitoring

The project documentation also defines architectural support for:

- ETL execution logs;
- data update history;
- load success and failure tracking;
- display of the last data refresh timestamp;
- data lineage and source traceability for consolidated indicators. :contentReference[oaicite:5]{index=5} :contentReference[oaicite:6]{index=6}

These elements are important to ensure analytical reliability and auditability.

## 7. Current Scope vs. Future Evolution

### Current Scope
In the current scope of the academic project:

- data ingestion is based on CSV files;
- API integration is out of scope;
- there are no continuous production updates;
- access control is not required for the exercise and may remain as a future evolution. :contentReference[oaicite:7]{index=7}

### Future Evolution
For future versions, the architecture may evolve to support:

- idempotent ETL execution;
- incremental loading;
- historical reprocessing when source corrections occur;
- integration with external ERP and PLM systems;
- expanded role-based access control. :contentReference[oaicite:8]{index=8}

## 8. Deployment Perspective

The client did not impose a single mandatory deployment model.

The proposed solution architecture should be compatible with real production scenarios and gradual growth in the number of users.

Documented possible scenarios include:

- on-premise corporate infrastructure;
- Linux servers with containers;
- fully cloud-based container environments;
- cloud-hosted APIs with managed databases. :contentReference[oaicite:9]{index=9}

## 9. Quality and Engineering Support

The architecture is supported by engineering practices such as:

- automated unit and integration testing;
- GitHub Actions continuous integration;
- static code analysis;
- type checking;
- frontend build validation. :contentReference[oaicite:10]{index=10}

These practices help ensure code quality, analytical consistency, and deployment readiness.