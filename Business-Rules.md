# Business Rules

This page describes the main business rules adopted in the SCARS project.

## 1. Consolidated Real Cost

The official consolidated real cost of a project must be calculated using:

- `custo_total_material_estimado` from `FATO_CONSUMO_MATERIAL`
- `custo_total_horas` from `FATO_HORAS_TECNICAS`

This consolidated indicator represents the official analytical basis for total project cost in the current version of the model.

## 2. Official Material Cost Rule

Material cost must be officially represented by `FATO_CONSUMO_MATERIAL` in the consolidated analytical view.

The following fact tables may support traceability, operational monitoring, or acquisition follow-up, but they must **not** be summed directly into the consolidated real cost:

- `FATO_COMPRA_PROJETO`
- `FATO_SOLICITACAO_COMPRA`
- `FATO_ESTOQUE_PROJETO`

These tables have different analytical purposes:

- `FATO_COMPRA_PROJETO` represents purchase commitment or allocation
- `FATO_SOLICITACAO_COMPRA` represents acquisition demand or request
- `FATO_ESTOQUE_PROJETO` represents stock position at a reference date

None of these tables replaces `FATO_CONSUMO_MATERIAL` as the official source of material cost in the current model.

## 3. Official Technical Labor Cost Rule

Technical labor cost must be officially represented by `FATO_HORAS_TECNICAS`.

The labor cost is based on the amount of worked hours and the corresponding hourly cost rate, according to the analytical logic adopted for the project.

## 4. Project and Program Relationship

Each project must be associated with a program in the current scope of the solution.

The model assumes a stable relationship between project and program for the current analytical version, allowing consolidated analysis at both project and program levels.

## 5. Budget Rule

`FATO_BUDGET_PROJETO` does **not** compose real cost.

Its purpose is to store the official budget reference used for financial comparison and health analysis.

This fact must preserve:

- the estimated project budget;
- the program budget used as the base for distribution, when available;
- the distribution criterion adopted in the analytical process.

## 6. Financial Health Rule

`FATO_SAUDE_FINANCEIRA_PROJETO` must be the official source for financial health indicators.

This fact stores the consolidated financial result of each project for a given reporting period, based on the comparison between:

- `custo_total_real`
- `valor_budget_projeto`

It must also store:

- `custo_total_material`
- `custo_total_horas`
- `desvio_percentual`
- `classificacao_saude`
- `projecao_estouro`

## 7. Percentage Deviation Rule

The percentage deviation of a project must be calculated as:

```text
(custo_total_real / valor_budget_projeto) x 100
```

This indicator expresses the budget consumption level of the project.

## 8. Financial Health Classification Rule

The financial health classification of a project must follow this rule:

- **Healthy**: less than 70%
- **Attention**: from 70% to 90%
- **Critical**: 90% or more

This classification is based on the percentage deviation between actual cost and estimated budget.

## 9. Budget Overrun Projection Rule

The projected budget overrun must be calculated as:

```text
max(0, custo_total_real - valor_budget_projeto)
```

This rule ensures that only positive overrun values are considered.

## 10. Period-Based Financial Consolidation

The financial health fact must store one record per project and reporting period.

This allows the solution to support historical and comparative analysis over time.

## 11. Analytical Use Priority

When analytical indicators are presented in dashboards and reports, the official source priority must be:

1. `FATO_CONSUMO_MATERIAL` for material cost
2. `FATO_HORAS_TECNICAS` for technical labor cost
3. `FATO_BUDGET_PROJETO` for official budget reference
4. `FATO_SAUDE_FINANCEIRA_PROJETO` for deviation, health classification, and overrun projection