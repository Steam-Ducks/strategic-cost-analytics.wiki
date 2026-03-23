# Business Questions and Client Clarifications

This page consolidates the main business questions that the SCARS solution must answer, as well as the main clarifications obtained during conversations with the client.

## Business Questions

The SCARS solution is expected to answer the following questions:

- How much did each project spend on materials?
- What is the total technical labor cost per project?
- What is the consolidated real cost per project or program?
- How do costs evolve over time?
- What is the estimated budget of each project?
- What is the percentage deviation of each project?
- What is the financial health classification of each project?
- Which projects are at risk of budget overrun?

## Client Questions and Clarifications

### 1. Can a project move from one program to another over time?

**Client clarification:**  
Normally, a project is born within a specific program and remains linked to it. For the current scope, the relationship should be considered stable, although in real scenarios some strategic reorganization may happen.

**Impact on the project:**  
The analytical model should assume that each project belongs to a single program in the current scope.

---

### 2. When is material considered part of the project cost: at stock withdrawal or at purchase?

**Client clarification:**  
A material starts being considered a project cost when it is committed to the project.  
If the material is already available in stock, the cost may be associated with the project when it is committed or separated for use.  
If the material still needs to be acquired, the cost starts being considered from the purchase request or purchase order, since at that moment the project already assumes the acquisition commitment.  
However, only the quantity actually committed to the project should be counted as cost.

**Impact on the project:**  
The solution must distinguish between requested or purchased quantities and the quantity effectively committed to the project.

---

### 3. Does technical labor cost include labor charges?

**Client clarification:**  
The provided data contains records of worked hours. If necessary for the analysis, the cost may be calculated as worked hours multiplied by the hourly rate.

**Impact on the project:**  
The technical labor cost can be calculated from hours worked and the corresponding hourly cost rate.

---

### 4. Is there a planned budget for each project?

**Client clarification:**  
Initially, no formal planned budget was provided, since the first focus was on analyzing actual cost based on materials and development effort.  
Later, the client changed direction and provided a budget guide by program and a financial health calculation rule, which became part of the analytical scope.

**Impact on the project:**  
Budget analysis and project financial health became part of the solution scope.

---

### 5. What is the estimated number of users for the platform?

**Client clarification:**  

- At system startup: approximately 100 users
- After some time: approximately 2,000 users
- At larger scale: approximately 10,000 users

**Impact on the project:**  
The solution should consider scalability and growth in its architectural decisions.

---

### 6. How will deployment work? Will it be on Linux?

**Client clarification:**  
This question was registered during the client clarification round and should be considered in the infrastructure and deployment planning.

## Analytical Rules Confirmed from Client Alignments

Based on the documented rules and later scope adjustments, the following analytical assumptions were adopted:

- The official consolidated project cost must be based on material cost and technical labor cost.
- Budget data is used as the official financial reference for comparison with actual cost.
- Financial health is determined from the comparison between actual project cost and estimated budget.
- Budget overrun projection is calculated from the positive difference between actual cost and estimated budget.

## Related Indicators Derived from These Questions

The questions and clarifications above directly support indicators such as:

- total material cost by project
- total technical labor cost by project
- consolidated real cost
- budget by project
- percentage deviation
- financial health classification
- projected budget overrun
- historical cost evolution