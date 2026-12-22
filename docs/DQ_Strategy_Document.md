# DQ Strategy Document — DQ_Delivery

**Author:** [your name]
**Project:** DQ_Delivery
**Last updated:** [date]
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

*What is DQ_Delivery and what business problem does the data platform solve? Who uses the Operations Dashboard and what decisions does it support?*

[DQ_Delivery is a data platform for RutaRápida, a courier company working across five regions in Spain. As orders and regional coverage grew, separate spreadsheets and system checks no longer gave managers a clear view of daily operations.
The Operations Lead uses the dashboard to improve delivery service and balance courier teams across regions and busy periods. The Finance Lead uses it to assess revenue after cancellations and refunds. The dashboard brings this information together to support daily business decisions.]

### 1.2 Data Sources in Scope

*List the three source systems and what each one provides. One line per source is enough at this stage*

| Source System | Format | Provides |
|---|---|---|
| CRM | CSV| Customer details and delivery addresses.|
| OMS | JSON| Orders, order items, order status history, couriers, products, and categories.|
| PMS | Parquet| Payment transactions and refunds linked to payments.|

### 1.3 Project Team & DQE Responsibilities

*Who would realistically be on a team running this kind of pipeline (even if some roles are hypothetical for this training project)? What is the DQE specifically responsible for here — and what is explicitly NOT the DQE's job?*

[The team includes the Data Owner, Data Engineer, Analytics Engineer, DQE, Operations Lead, and Finance Lead. The DQE is responsible and accountable for finding and reporting data quality issues, shares responsibility for quarantine rules, proposes fix priorities, and tests dashboard results against acceptance criteria. The DQE is consulted on source contracts, data loading, transformation rules, and production fixes. The DQE does not approve business rules or implement pipeline fixes: the Data Owner approves business rules, while the Data Engineer and Analytics Engineer fix pipeline bugs.]

### 1.4 Definition of "Done"

*What does "this project's data quality work is done" mean? Be specific — not "all bugs fixed," but a real, testable definition for a DQE engagement.*

[The work is done when Delivery and Resource figures match source checks: the on-time rate is within 2 percentage points, cancelled and unassigned orders match, period comparisons are available, and courier workload and regional rankings are confirmed. Revenue must match PMS payments within 1%, refunds must match the finance workbook, duplicates must be handled or disclosed, and trends must use the correct previous periods. DQE tests must pass, the Analytics Engineer confirms the logic, and the Operations Lead signs off Delivery and Resource Load, while the Finance Lead signs off Revenue.]

---

## 2. Acronyms & Definitions

*Business and technical terms specific to this project. Add to this table as new terms appear in later modules — don't try to fill it all in now.*

| Term | Definition |
|---|---|
| DQE | Data Quality Engineer |
| STM | Source-to-Target Mapping |
| CRM | Customer Relationship Management|
| OMS | Order Management System||
| PMS | Payment Management System|
|OLTP | Online Transaction Processing|
| API | Application Programming Interface |

| Revenue | Net revenue is the total amount of completed payments minus their completed refunds. Payments with other statuses count as zero. A cancelled order with a completed payment still counts as revenue under the current mapping. The business owner must confirm this rule.|




---

## 3. Entry & Exit Criteria

### 3.1 Entry Criteria

*Under what conditions does DQ testing start in this project? What needs to exist before you can begin (data availability, environment readiness, documentation)?*

[Your answer]

### 3.2 Exit Criteria

*Under what conditions is testing considered complete for a given scope (e.g., for Phase 1, or for a specific layer)? Include measurable acceptance thresholds where possible, not just "testing is finished."*

[Your answer]

### 3.3 Four Lines of Defense — Mapped to DQ_Delivery

*Map the four lines of defense to the actual DQ_Delivery pipeline. What gets checked at each line?*

| Line of Defense | What It Checks in DQ_Delivery |
|---|---|
| Pre-Screening | |
| 1st Line of Defense | |
| 2nd Line of Defense | |
| 3rd Line of Defense | |

---

## 4. DQ Best Practices for This Project

### 4.1 Profiling Metrics to Track

*Which metrics will you track over time, and why? (e.g., row counts per layer, null rates per critical column, job run times once pipelines run on a schedule)*

[Your answer]

### 4.2 SCD Mapping

*Which tables in DQ_Delivery are candidates for Slowly Changing Dimension tracking? Which SCD type applies, and why?*

[Your answer]

### 4.3 Data Contracts

*What should a Data Contract define before data is accepted into the staging layer? Sketch the shape of a contract for one source (e.g., crm.customers_staging) — fields, types, required/optional, allowed values.*

[Your answer]

---

## 5. Testing Types & Levels

*Which testing types apply to this project, and at what level? Map them to the DQ_Delivery pipeline. If a testing type does not apply to DQ_Delivery, put a dash (—) and briefly explain why.*

| Testing Type | Level | Applies Where in DQ_Delivery | Comment |
|---|---|---|---|
| Data Contract & Schema Validation | | | |
| Business Rules Validation | | | |
| Anomaly & Outlier Detection | | | |
| Data Migration Testing | | | |
| Idempotency Testing | | | |
| Volume Testing | | | |
| Data Masking & Governance | | | |
| Timeliness / SLA Monitoring | | | |
| Smoke Testing | | | |
| Regression Testing | | | |
| Reconciliation Testing| | |

---

## 6. Test Data & Environment (TDM Strategy)

### 6.1 PII Inventory

*List every field across the schema that qualifies as PII. Classify as Sensitive or Non-Sensitive.*

| Table | Field | PII Type |
|---|---|---|
| | | |

### 6.2 TDM Approach

*How will test data be handled for this project? Masking, synthetic generation, or both? Which fields need which approach?*

[Your answer]

### 6.3 Environment Notes

*Local Docker setup specifics relevant to testing — anything a future reader of this document needs to know to reproduce your test environment.*

[Your answer]

---

## 7. DQ Dimensions & Measurement Structure

*For each dimension, identify the most critical fields in DQ_Delivery, define how quality will be measured, and set an acceptable threshold.*

| Dimension | Table | Column | Formula | Threshold | Priority | Comments |
|---|---|---|---|---|---|---|
| Completeness | | | | | | |
| Uniqueness | | | | | | |
| Validity | | | | | | |
| Accuracy | | | | | | |
| Consistency | | | | | | |
| Timeliness | | | | | | |

---

## 8. Test Cases

*Minimum 15 test cases, each traceable to a business rule.*

| ID | Table | Column | DQ Dimension | Business Rule | Expected Result |  Severity |
|---|---|---|---|---|---|---|
| TC-001 | | | | | | |
| TC-002 | | | | | | |

*Add rows as test cases are designed. Each test case implemented in SQL or pytest should reference its ID (e.g., a comment `-- TC-014` in the SQL file).*

---

## Document History

| Date | Module | Change |
|---|---|---|
| | M01 | Initial draft — Section 1 |
