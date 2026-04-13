The ETL process of this project is intended to extract data from CSV files provided by the client, transform and consolidate information originally coming from ERP, PLM, and related systems, and load it into an analytical database.

These data will be used by the dashboard and by the backend API that provides strategic indicators for project and program cost analysis.

## 📋 Summary

- Objective of the ETL
- Data Sources (Extract)
- Transformations (Transform)
- Data Loading (Load)
- Tools and Technologies Used
- ETL Flow Diagram
- Scheduling and Automation
- Issues Found and Decisions Made

## 📌 Objective of the ETL

<details>
<summary>Details</summary>

The ETL process aims to integrate fragmented data related to projects, programs, materials, purchases, inventory, tasks, and technical hours.

The objective is to enable structured and historical cost analysis by project and program.

The solution must support multidimensional analysis by time, project, program, material, collaborator, supplier, and other relevant dimensions.

</details>

## 📌 Data Sources (Extract)

<details>
<summary>Details</summary>

**Source:** Client-provided CSV files

**Original systems:** ERP, PLM, and related systems

**Data type:** Structured data (CSV)

**Input files:**

- `compras_projetos`
- `empenho_materiais`
- `estoque_materias_projeto`
- `fornecedores`
- `materiais`
- `pedidos_compra`
- `programas`
- `projetos`
- `solicitacoes_compra`
- `tarefas_projeto`
- `tempo_tarefas`

**Extracted data includes:**

- Programs
- Projects
- Materials
- Suppliers
- Purchase requests
- Purchase orders
- Material commitment and consumption
- Inventory positions
- Project tasks
- Technical hours worked
- Budget and financial health support data

**Extraction frequency:** On-demand

**Authentication:** Not applicable in the current scope

</details>

## 📌 Transformations (Transform)

<details>
<summary>Details</summary>

**General rules:**

- Standardize column names
- Convert dates and timestamps
- Treat null or missing values
- Remove duplicates
- Normalize codes and identifiers
- Map natural keys to surrogate keys
- Generate time dimension
- Register traceability metadata

**Main transformations applied:**

- Material cost calculation
- Technical hours cost calculation
- Cost consolidation by project, program, and period
- Linking projects to programs
- Linking tasks to projects
- Linking requests, purchase orders, and suppliers
- Preparing inventory snapshots
- Preparing budget data
- Calculating deviation percentage
- Classifying project financial health
- Calculating projected budget overrun

**Official analytical rules:**

- Real cost = committed materials + technical hours
- Consolidated cost must come from:
  - `FATO_CONSUMO_MATERIAL`
  - `FATO_HORAS_TECNICAS`
- The following fact tables are for traceability and support only:
  - `FATO_COMPRA_PROJETO`
  - `FATO_SOLICITACAO_COMPRA`
  - `FATO_ESTOQUE_PROJETO`
- `FATO_BUDGET_PROJETO` stores budget reference values
- `FATO_SAUDE_FINANCEIRA_PROJETO` is the official source for deviation and financial health indicators

</details>

## 📌 Data Loading (Load)

<details>
<summary>Details</summary>

**Destination:** Analytical PostgreSQL Data Warehouse

**Model:** Dimensional model using Star Schema and Snowflake concepts

**Layers:**

- **Staging:** raw CSV data
- **Silver:** cleaned and standardized data
- **Gold:** dimensional and fact tables ready for analysis

**Dimensions:**

- `DIM_PROGRAMA`
- `DIM_PROJETO`
- `DIM_TEMPO`
- `DIM_MATERIAL`
- `DIM_FORNECEDOR`
- `DIM_COLABORADOR`
- `DIM_TAREFA`
- `DIM_PEDIDO_COMPRA`
- `DIM_SOLICITACAO_COMPRA`
- `DIM_LOCAL_ESTOQUE`

**Fact tables:**

- `FATO_CONSUMO_MATERIAL`
- `FATO_HORAS_TECNICAS`
- `FATO_COMPRA_PROJETO`
- `FATO_ESTOQUE_PROJETO`
- `FATO_SOLICITACAO_COMPRA`
- `FATO_BUDGET_PROJETO`
- `FATO_SAUDE_FINANCEIRA_PROJETO`

**Loading strategy:** Batch full load for each CSV delivery

**Future evolution:** Incremental loading and historical reprocessing

</details>

## 📌 Tools and Technologies Used

<details>
<summary>Details</summary>

**Languages:** Python, SQL

**Frameworks:** Django

**Database:** PostgreSQL

**Frontend:** Vue.js with TypeScript

**Integration approach:**

- ETL / ELT
- CSV ingestion into PostgreSQL staging
- Transformation and consolidation into dimensional model

**Testing:**

Backend:
- `pytest`
- `pytest-django`
- `coverage.py`

Frontend:
- `Vitest`
- `Playwright` (optional)

**Code quality:**

Backend:
- `Ruff`
- `Black`
- `MyPy` (optional)
- `Bandit` (optional)

Frontend:
- `ESLint`
- `Prettier`
- TypeScript type checking

**DevOps:**

- GitHub Actions
- Automated tests
- Static code analysis
- Type validation
- Frontend build generation

</details>

## 📌 ETL Flow Diagram

<details>
<summary>Details</summary>

```text
🔄 ETL Process Flow

          ┌────────────────────────────────┐
          │      📥 Client CSV Files       │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │   🧪 CSV Structural Validation │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │   🗂️ Load into PostgreSQL      │
          │          Staging Area          │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │   🔧 Transformation with       │
          │        Python and SQL          │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │   🛢️ Dimensional Data          │
          │        Warehouse               │
          └────────────────────────────────┘
                         ↓
          ┌────────────────────────────────┐
          │   📊 Dashboard + Backend API   │
          └────────────────────────────────┘
```

| Step | Description |
|------|-------------|
| 📥 Client CSV Files | Input source with project, material, purchase, inventory, and hours data |
| 🧪 CSV Structural Validation | Validation of expected columns and basic consistency |
| 🗂️ Load into PostgreSQL Staging | Initial raw data load |
| 🔧 Transformation with Python and SQL | Cleaning, calculations, dimensional mapping, and business rules |
| 🛢️ Dimensional Data Warehouse | Storage of dimensions and fact tables |
| 📊 Dashboard + Backend API | Consumption of indicators and analytical views |

</details>

## 📌 Scheduling and Automation

<details>
<summary>Details</summary>

**Execution frequency:** On-demand

The current scope is based on CSV files delivered by the client, so the ETL is not scheduled as a continuous integration with external systems.

**Execution mode:**

- Manual execution
- Administrative trigger
- Future automated execution

**Logs and monitoring:**

- Execution date and time
- Processed file names
- Execution status
- Number of processed records
- Number of rejected records
- Failure details
- Latest successful load timestamp

</details>

## 📌 Issues Found and Decisions Made

<details>
<summary>Details</summary>

**No API documentation in the current scope**  
CSV files were defined as the official ETL input source.

**Fragmented data across multiple systems**  
A dimensional Data Warehouse was adopted to consolidate the data.

**Need for both management and operational analysis**  
The solution supports monthly analysis and preserves daily granularity for drill-down.

**Traceability and audit requirements**  
The ETL preserves source system, source record identifier, load timestamp, execution logs, and processing history.

**Budget and financial health added after the initial scope**  
These analytical components were incorporated later and planned for Sprint 2.

**Current loading strategy**  
Batch full load per CSV delivery was chosen for the current exercise, with future support for incremental processing.

</details>
