# Data Model

This page describes the analytical data model adopted in the SCARS project.

## 1. Modeling Approach

The SCARS solution adopts a dimensional modeling approach based on **star schema** and **snowflake schema** concepts.

The model was designed to support:

- consolidated cost analysis;
- historical analysis over time;
- multidimensional exploration by project, program, material, employee, and period;
- budget comparison and financial health monitoring. 

## 2. Analytical Objective

The analytical model was created to support the official calculation and visualization of:

- material cost by project and program;
- technical labor cost by project and program;
- consolidated real cost;
- budget reference by project;
- percentage deviation from budget;
- project financial health classification;
- projected budget overrun.

## 3. Main Fact Tables

The model includes the following main analytical fact tables:

- `FATO_CONSUMO_MATERIAL`
- `FATO_HORAS_TECNICAS`
- `FATO_BUDGET_PROJETO`
- `FATO_SAUDE_FINANCEIRA_PROJETO`

The model also includes supporting operational/analytical fact tables such as:

- `FATO_COMPRA_PROJETO`
- `FATO_SOLICITACAO_COMPRA`
- `FATO_ESTOQUE_PROJETO`

These supporting facts are relevant for traceability and operational analysis, but they are not the official basis for consolidated project cost.

## 4. Official Analytical Role of Each Fact

### 4.1 `FATO_CONSUMO_MATERIAL`
This fact is the official analytical source for material cost in the consolidated view.

It must be used to represent the material portion of the real project cost.

### 4.2 `FATO_HORAS_TECNICAS`
This fact is the official analytical source for technical labor cost.

It must be used to represent the labor-hours portion of the real project cost.

### 4.3 `FATO_BUDGET_PROJETO`
This fact stores the official project budget reference used for financial comparison.

It does **not** compose real cost.

Its purpose is to preserve:

- the estimated project budget;
- the program budget used as the base for distribution, when available;
- the distribution criterion used in the analytical process. 

### 4.4 `FATO_SAUDE_FINANCEIRA_PROJETO`
This fact stores the official financial health result for each project and reporting period.

It must be the official source for:

- `custo_total_real`
- `custo_total_material`
- `custo_total_horas`
- `valor_budget_projeto`
- `desvio_percentual`
- `classificacao_saude`
- `projecao_estouro`

## 5. Main Dimensions

The analytical model is structured around the following main dimensions:

- `DIM_TEMPO`
- `DIM_PROGRAMA`
- `DIM_PROJETO`
- `DIM_MATERIAL`
- `DIM_FUNCIONARIO`
- `DIM_CARGO`
- `DIM_TAREFA`

These dimensions support filtering, aggregation, and drill-down across the analytical views of the system. :contentReference[oaicite:2]{index=2}

## 6. Main Relationships

The project documentation defines the following main relationships:

- `DIM_PROGRAMA` 1:N `DIM_PROJETO`
- `DIM_PROJETO` 1:N `DIM_TAREFA`
- `DIM_SOLICITACAO_COMPRA` 1:N `DIM_PEDIDO_COMPRA`

In the current analytical scope, each project is associated with a single program. This relationship is treated as stable in the model. :contentReference[oaicite:3]{index=3}

## 7. Fact Usage Rules

The official consolidated project cost must be calculated from:

- `custo_total_material_estimado` in `FATO_CONSUMO_MATERIAL`
- `custo_total_horas` in `FATO_HORAS_TECNICAS`

The following facts must **not** be summed directly into the consolidated real cost:

- `FATO_COMPRA_PROJETO`
- `FATO_SOLICITACAO_COMPRA`
- `FATO_ESTOQUE_PROJETO`

Their purpose is different:

- `FATO_COMPRA_PROJETO` represents purchase commitment or allocation;
- `FATO_SOLICITACAO_COMPRA` represents acquisition demand or request;
- `FATO_ESTOQUE_PROJETO` represents stock position at a reference date.

None of them replaces `FATO_CONSUMO_MATERIAL` as the official source for material cost in the consolidated model. :contentReference[oaicite:4]{index=4}

## 8. Grain of the Main Financial Facts

### `FATO_BUDGET_PROJETO`
**Grain:** one row per project per budget reference period or fiscal year.

This fact stores the estimated project budget used in financial health calculations. :contentReference[oaicite:5]{index=5}

### `FATO_SAUDE_FINANCEIRA_PROJETO`
**Grain:** one row per project per reporting period.

This fact stores the official financial health result based on the comparison between actual consolidated cost and estimated budget. :contentReference[oaicite:6]{index=6}

## 9. Financial Logic Embedded in the Model

The model supports the following financial logic:

- `desvio_percentual = (custo_total_real / valor_budget_projeto) x 100`
- `classificacao_saude` must follow:
  - **Healthy**: less than 70%
  - **Attention**: from 70% to 90%
  - **Critical**: 90% or more
- `projecao_estouro = max(0, custo_total_real - valor_budget_projeto)`

These rules are stored in the financial health layer of the model. :contentReference[oaicite:7]{index=7}

## 10. Analytical Navigation

The model was designed to support analytical navigation by:

- period;
- program;
- project;
- material;
- employee;
- role;
- task.

This structure allows the frontend and backend to apply filters and aggregations consistently across the dashboard and analytical screens. 