The database layer of the **Strategic Cost Analytics and Reporting System (SCARS)** was designed to support analytical processing and strategic decision-making in the context of cost management. Its structure organizes, integrates, and transforms operational data into a format suitable for reporting, dashboard visualization, and business analysis.

To improve readability and documentation quality, the database design is presented through both a **logical model** and a **dimensional model**, highlighting the main entities, relationships, facts, and dimensions that support the analytical solution.

---

## Logical Model

The logical model represents the main entities involved in the system and the relationships between them. It was created to define the database structure before implementing the analytical layer, ensuring consistency in data organization and integrity.

### General Overview

The figure below presents an overall view of the logical model used in the project.

![Logical Model Overview](assets/logical-model-overview.png)

Because the complete diagram contains many entities and relationships, it was also divided into smaller sections to improve readability.

---

## Detailed Views

### Materials and Suppliers

This section highlights the entities related to materials management and supplier registration, which support procurement and inventory-related processes.

![Materials and Suppliers](assets/materials-suppliers.png)

### Inventory, Requests, and Orders

This section presents the entities responsible for inventory control, request registration, and purchase order flows.

![Inventory, Requests, and Orders](assets/inventory-requests-orders.png)

### Projects, Programs, and Procurement

This section shows the structures associated with projects, programs, and procurement processes, which provide strategic context for cost monitoring.

![Projects, Programs, and Procurement](assets/projects-programs-procurement.png)

### Tasks and Time

This section contains the entities related to task execution and time tracking, supporting operational and temporal analysis.

![Tasks and Time](assets/tasks-time.png)

---

## Dimensional Model

After defining the logical structure, the data was reorganized into a **dimensional model** to support analytical queries and dashboard development. This model follows a business intelligence approach, improving query performance and making it easier to build indicators and strategic analyses.

The dimensional model is composed of:

- **Fact tables**, which store measurable business events
- **Dimension tables**, which provide descriptive context for analysis

If available, the dimensional model diagram can also be included below.

![Dimensional Model](assets/dimensional-model.png)

---

## Fact Tables

Fact tables store quantitative and transactional data used in the analytical environment. In the SCARS project, these tables represent the core business events that support strategic cost monitoring and performance analysis.

Examples of analytical measures may include:

- Requested quantities
- Purchased quantities
- Inventory movement values
- Cost values
- Time spent on tasks
- Procurement-related metrics

These facts are associated with dimensions that enable filtering, aggregation, and multidimensional analysis.

---

## Dimension Tables

Dimension tables provide descriptive information that contextualizes the facts stored in the analytical model. They allow users to interpret data from different organizational and business perspectives.

Examples of dimensions in the project include:

- Materials
- Suppliers
- Projects
- Programs
- Time
- Requests
- Orders
- Tasks

These dimensions support the analysis of strategic cost indicators by category, supplier, project, and time period.

---

## Main Relationships

The database relationships were defined to ensure consistency between the operational and analytical structures. In the logical model, relationships connect the business entities involved in procurement, inventory, project management, and task execution.

In the dimensional model, relationships are established between fact tables and dimensions to support efficient analytical queries and dashboard integration.

These relationships are essential for:

- Maintaining data consistency
- Supporting ETL transformations
- Enabling multidimensional analysis
- Improving report and dashboard usability

---

## Business Rules

The database structure also reflects the business rules defined for the project domain. These rules guide how data is stored, related, and transformed into analytical information.

Examples of business-oriented rules include:

- Materials must be associated with procurement and inventory processes
- Suppliers are linked to purchasing operations
- Projects and programs provide context for strategic cost allocation
- Time-related data supports temporal analysis of operational activities
- Requests and orders represent relevant business events for tracking costs and flows

These rules help ensure that the analytical environment remains aligned with the operational reality of the system.

---

## Data Integration and ETL

The analytical database is supported by an ETL process responsible for extracting, transforming, and loading data from operational sources into the dimensional structure used by the dashboards.

This process is important to:

- Consolidate information from different business domains
- Prepare data for analytical consumption
- Improve reliability and consistency of reports
- Support the generation of strategic indicators

The ETL layer connects the operational structure to the business intelligence environment, making the data suitable for decision support.

---

## Documentation Notes

This page was organized in the project Wiki to provide a more detailed technical reference than the repository’s main README file. While the README presents the project from a general perspective, this page focuses specifically on the database design and its role in the analytical solution.

The diagrams included in this section help document the structure of the system and improve the understanding of the entities, relationships, and analytical organization adopted in the project.

---

## Conclusion

The database design of the SCARS project plays a central role in transforming operational data into strategic information. By combining a logical model with a dimensional analytical structure, the project supports dashboards, indicators, and cost-related decision-making in an organized, scalable, and business-oriented way.