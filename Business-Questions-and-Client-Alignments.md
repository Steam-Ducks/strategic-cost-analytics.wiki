# Client Questions and Clarifications

## Round 1  
**Asked:** 2026-03-10  
**Answered:** 2026-03-12

### 1. Can a project migrate from one program to another over time?
**Answer:** Normally, a project is created within a specific program and remains linked to it. For the current scope, this relationship should be considered stable, although strategic reorganizations may happen in real scenarios.

### 2. Are materials considered consumed when they are withdrawn from stock or when they are purchased?
**Answer:** Material becomes part of the project cost when it is committed to the project. If it is already in stock, the cost may be associated when it is committed or separated for use. If it still needs to be acquired, the cost may be considered from the purchase request or purchase order, since that is when the project assumes the acquisition commitment. Only the quantity actually committed to the project should be counted.

### 3. Does technical labor cost include labor charges?
**Answer:** The provided data includes worked hours. If necessary for the analysis, the cost may be calculated as worked hours multiplied by the hourly rate.

### 4. Is there a planned budget for each project?
**Answer:** Initially, no formal planned budget was provided, since the initial focus was on analyzing actual cost based on materials and development effort. Later, the client changed direction and provided a program budget guide and a financial health calculation rule, which became part of the analytical scope.

### 5. What is the estimated number of users who will use the environment?
**Answer:** Approximately 100 users at the beginning, around 2,000 after some time, and up to 10,000 in a larger-scale scenario.

### 6. How will deployment work? Will it run on Linux?
**Answer:** There is no single mandatory hosting model. The proposed architecture should be compatible with real production scenarios and gradual user growth. Possible scenarios include on-premise Microsoft infrastructure, a Linux server with containers, fully cloud-based containers, or cloud-hosted APIs with managed databases.

---

## Round 2  
**Asked:** 2026-03-17  
**Answered:** 2026-03-17

### 7. Will there be restricted access levels for users?
**Answer:** It is not necessary to implement access control for this academic exercise. This can be left as a future evolution in the design.

### 8. Is there technical documentation for the ERP and PLM APIs?
**Answer:** No documentation is available and it will not be provided. Therefore, API integration should not be considered in the current scope. The project should work with the delivered CSV files.

### 9. If an ETL load fails or data is corrected in the source system, do we need to reprocess history or only update incrementally?
**Answer:** In the current scope, the project should only process the provided CSV files, without continuous updates. For future evolution, the ETL should be idempotent and support incremental loads and historical reprocessing when necessary.

### 10. What formally defines a Program? *(modeling)*
**Answer:** As a general rule, every project belongs to a program. Exceptions should only be handled if they appear in the data.

### 11. Can a program be closed while keeping active projects? *(modeling)*
**Answer:** Yes. A closed program may still have active projects. Program status may be independent from project status, although normalization rules may be applied if desired.

### 12. How does the company officially define “Real Cost”? *(calculation definition)*
**Answer:** Real cost is primarily based on committed materials plus development effort (hours). Other components such as freight, services, and taxes should only be included if data is available.

### 13. Should standard cost or the effectively paid amount be considered? *(financial refinement)*
**Answer:** The effectively recorded value should be prioritized. Standard or estimated value should only be used when the real price is unavailable.

### 14. What is the lowest level of detail required: by item, by task, by day, or by accounting entry? *(fact table definition)*
**Answer:** The solution should support analysis by material item, by task, and by time entry, with aggregation by day, week, or month as needed.

### 15. Does the analysis need to be daily, or is monthly sufficient? *(volume and performance)*
**Answer:** A monthly view is sufficient for management purposes, while daily data should be available for operational analysis and drill-down.

### 16. Is there any additional hierarchy, such as Subproject or Phase? *(may require hierarchical modeling)*
**Answer:** The solution should support subproject, phase, or stage if these levels exist in the data, as they are useful for detailed analysis.

### 17. Is the currency unique? Is there any exchange-rate variation involved? *(financial refinement)*
**Answer:** BRL should be assumed as the default currency. If multiple currencies exist, historical exchange rates will be required for conversion, and the applied rate must be recorded for audit purposes.

---

## Round 2.5

### 18. Can the entire budget and financial health treatment be delivered in Sprint 2?
**Answer:** Yes. The client approved budget and financial health treatment as a Sprint 2 deliverable.