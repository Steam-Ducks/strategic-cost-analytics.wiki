# Functional and Non-Functional Requirements

This document describes the functional and non-functional requirements of the SCAR project.

SCAR (Sistema de Controle e Acompanhamento de Recursos) is an analytical platform designed to consolidate and analyze strategic project costs related to materials, technical labor hours, budgets, and financial health indicators.

---

# Functional Requirements

---

## FR01 - User Authentication and Access Control

### Description
The system must authenticate users through username and password and provide access according to the user's permission profile.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must provide a login screen.
- The system must validate user credentials.
- Unauthorized users must not access protected routes.
- Access permissions must be applied according to the user's role.
- Invalid credentials must display an error message.

### Related User Stories
- US01
- US02

---

## FR02 - Main Dashboard Visualization

### Description
The system must provide an executive dashboard containing consolidated analytical indicators related to projects, programs, materials, technical hours, and financial metrics.

### Status
🚧 In Progress

### Acceptance Criteria
- The dashboard must display:
  - Total consolidated cost
  - Total material cost
  - Total technical labor cost
  - Total number of projects
  - Total number of programs
  - Last data update timestamp
- The dashboard must contain analytical charts and summary tables.
- The dashboard must support loading, empty, and error states.

### Related User Stories
- US04
- US05
- US08
- US09
- US10

---

## FR03 - Global Analytical Filters

### Description
The system must allow users to filter analytical data by period, program, project, material, collaborator, supplier, and financial classification.

### Status
🚧 In Progress

### Acceptance Criteria
- Filters must update all dashboard components dynamically.
- Users must be able to combine multiple filters simultaneously.
- Exported data must respect active filters.
- Selected filters must remain consistent during navigation.

### Related User Stories
- US06
- US07
- US18
- US23
- US42

---

## FR04 - Material Cost Analysis

### Description
The system must provide analytical visualizations and tables related to material consumption and material costs across projects and programs.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must display:
  - Material cost charts
  - Material consumption charts
  - Top materials ranking
  - Detailed analytical tables
- Users must be able to filter by:
  - Supplier
  - Material
  - Category
  - Project
  - Program
- Users must be able to export analytical data.

### Related User Stories
- US16
- US17
- US18
- US19
- US20

---

## FR05 - Technical Hours Analysis

### Description
The system must provide analytical monitoring of technical labor hours and labor costs associated with projects and collaborators.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must display:
  - Hours worked by project
  - Labor cost by collaborator
  - Labor cost by role
  - Historical evolution of technical hours
- The system must allow filtering by:
  - Collaborator
  - Task
  - Role
  - Project
  - Period
- Detailed analytical tables must be available.

### Related User Stories
- US21
- US22
- US23
- US24
- US25
- US26

---

## FR06 - Consolidated Cost Analysis

### Description
The system must provide a consolidated analytical view combining material costs and technical labor costs.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must display:
  - Consolidated cost by project
  - Consolidated cost by program
  - Historical cost evolution
  - Material versus labor cost composition
- The system must allow navigation between analytical views.
- Export operations must respect active filters.

### Related User Stories
- US12
- US27

---

## FR07 - Budget and Financial Health Monitoring

### Description
The system must provide budget analysis and financial health monitoring for projects and programs.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must display:
  - Budget versus actual cost charts
  - Percentage deviation indicators
  - Financial health classification
  - Projected budget overrun
- Projects must be classified as:
  - Healthy
  - Attention
  - Critical
- Users must be able to filter by financial classification.
- The system must provide detailed financial analytical tables.

### Related User Stories
- US36
- US37
- US38
- US39
- US41
- US42
- US43

---

## FR08 - CSV Data Import

### Description
The system must allow manual CSV imports to update the analytical environment and Data Warehouse structures.

### Status
🚧 In Progress

### Acceptance Criteria
- Users must be able to upload CSV files manually.
- The system must validate:
  - File structure
  - Required fields
  - File consistency
- The system must process imported data into dimensions and fact tables.
- Import execution results must be recorded.
- Processing failures and inconsistencies must be displayed.

### Related User Stories
- US40

---

## FR09 - Audit and Monitoring

### Description
The system must provide monitoring and auditing capabilities for data loads, integrations, and access operations.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must display:
  - Load history
  - Execution status
  - Failure details
  - Access logs
  - Data lineage information
- Users must be able to filter audit information by:
  - Period
  - Status
  - Project
  - Program

### Related User Stories
- US30
- US31
- US32
- US33
- US34
- US35

---

## FR10 - Data Export

### Description
The system must allow users to export analytical information for external analysis and reporting.

### Status
🚧 In Progress

### Acceptance Criteria
- The system must support:
  - CSV export
  - Excel export
- Exported data must respect:
  - Active filters
  - Selected columns
  - Current analytical context
- Export filenames must follow the naming convention:
  - `YYYYMMDD_table_name`

### Related User Stories
- US28
- US29

---

# Non-Functional Requirements

---

## NFR01 - Data Warehouse Modeling

### Description
The analytical environment must use dimensional modeling based on Star Schema and Snowflake Schema approaches.

### Status
🚧 In Progress

### Acceptance Criteria
- Fact and dimension tables must be documented.
- Relationships between dimensions and facts must be defined.
- The model must support multidimensional analysis.
- Historical analytical queries must be optimized.

---

## NFR02 - Backend Architecture

### Description
The backend must be developed using Python and Django following modular and maintainable architecture standards.

### Status
🚧 In Progress

### Acceptance Criteria
- The backend must expose REST APIs.
- The backend must support analytical processing and CSV imports.
- The architecture must follow separation of concerns principles.
- The application must support future scalability.

---

## NFR03 - Frontend Architecture

### Description
The frontend must be developed using Vue.js and TypeScript.

### Status
🚧 In Progress

### Acceptance Criteria
- The frontend must support responsive layouts.
- Components must be reusable and modular.
- TypeScript validation must be enabled.
- The application must support analytical visualizations efficiently.

---

## NFR04 - Database Technology

### Description
The project must use PostgreSQL as the primary persistence layer.

### Status
🚧 In Progress

### Acceptance Criteria
- PostgreSQL must store dimensions and fact tables.
- Database relationships must preserve referential integrity.
- The database must support analytical query performance.

---

## NFR05 - Continuous Integration

### Description
The project must implement a Continuous Integration pipeline using GitHub Actions.

### Status
🚧 In Progress

### Acceptance Criteria
- The pipeline must execute automatically on:
  - Push
  - Pull Request
- The pipeline must execute:
  - Automated tests
  - Static code analysis
  - Frontend build validation
  - Type checking

---

## NFR06 - Code Quality and Static Analysis

### Description
The project must implement static analysis and code quality validation tools.

### Status
🚧 In Progress

### Acceptance Criteria
- Backend validation tools:
  - Ruff
  - Black
  - MyPy (optional)
  - Bandit (optional)
- Frontend validation tools:
  - ESLint
  - Prettier
  - TypeScript checking
- Code formatting and linting must be standardized.

---

## NFR07 - Testing Strategy

### Description
The project must implement unit and integration testing strategies.

### Status
🚧 In Progress

### Acceptance Criteria
- Backend tests must use:
  - pytest
  - pytest-django
- Frontend tests must use:
  - Vitest
  - Playwright (optional)
- Test coverage metrics must be generated.

---

## NFR08 - Data Traceability and Auditability

### Description
The system must ensure complete traceability and auditability of analytical data and ETL processes.

### Status
🚧 In Progress

### Acceptance Criteria
- All imports must register execution metadata.
- Source system identifiers must be stored.
- ETL failures must be logged.
- Users must be able to audit consolidated data lineage.

---

## NFR09 - Security and Infrastructure

### Description
The infrastructure must provide secure communication, container orchestration, and resilient backend execution.

### Status
🚧 In Progress

### Acceptance Criteria
- The backend must run in Kubernetes containers.
- HTTPS communication must be enforced.
- Secrets must not be exposed in source code.
- The infrastructure must support:
  - Rolling deployments
  - Auto-healing
  - Load balancing

---

## NFR10 - Responsiveness and User Experience

### Description
The frontend must provide a responsive and consistent user experience across multiple devices and browsers.

### Status
🚧 In Progress

### Acceptance Criteria
- Layouts must adapt to different screen sizes.
- Components must remain readable on mobile devices.
- No visual overlap must occur.
- Error, loading, and empty states must be implemented consistently.

---

# Requirement Status Legend

| Status | Meaning |
|---|---|
| ✅ Implemented | Requirement fully implemented |
| 🚧 In Progress | Requirement currently under development |
| ❌ Not Implemented | Requirement not started yet |

---