# Solution Architecture

This page presents the high-level architecture of the SCARS solution.

## Overview

The SCARS project was designed as an analytical platform for consolidating and visualizing strategic project costs.

## Main Components

- Source data files (CSV)
- Staging area
- ETL/ELT processing
- PostgreSQL Data Warehouse
- Django backend
- Vue.js frontend

## Data Flow

1. Source data is received through CSV files.
2. The data is loaded into a staging area.
3. Transformation and consolidation processes prepare the analytical model.
4. The Data Warehouse stores structured historical data.
5. The backend exposes the required data to the frontend.
6. The frontend displays dashboards and analytical views for users.