---
doc_id: DOC-000
title: Documentation Index
version: 0.1.1
status: Draft
owner: Product Lead
reviewers:
  - Engineering Lead
  - Design Lead
  - QA Lead
approvers:
  - Product Owner
  - Engineering Owner
last_updated: 2026-05-16
---

# Documentation Index

## 1. Purpose

This document is the central index for the project documentation set.

It helps readers quickly understand:

1. Which documents exist.
2. What each document is for.
3. Which document to read for a specific topic.

This document should not duplicate detailed product scope, business rules, calculation logic, UX flow, data model, or QA requirements. Those details belong in the dedicated documents listed below.

---

## 2. Documentation Set

| Order | Document | Purpose |
|---:|---|---|
| 00 | `00_doc_index.md` | Central documentation index and reading guide. |
| 01 | `01_product_brief.md` | Product problem, target users, goals, MVP scope, non-goals, and success criteria. |
| 02 | `02_requirements.md` | Functional and non-functional product requirements. |
| 03 | `03_user_journey_ux_flow.md` | User journey, UX flow rules, step guidance, result behavior, and CTA rules. |
| 04 | `04_calculation_logic.md` | Reward, service fee, net value, miles, cap handling, and strategy calculation rules. |
| 05 | `05_data_model.md` | Core data entities, fields, relationships, and data assumptions. |
| 06 | `06_api_contract.md` | API endpoints, request/response shapes, error behavior, and integration expectations. |
| 07 | `07_card_and_strategy_rules.md` | Card eligibility rules, strategy rules, recommendation constraints, and ranking logic. |
| 08 | `08_tracking_analytics.md` | Event tracking, funnel analytics, conversion metrics, and analytics implementation rules. |
| 09 | `09_qa_acceptance_criteria.md` | QA scenarios, acceptance criteria, edge cases, and release validation checklist. |
| 10 | `10_risks_open_questions.md` | Known risks, unresolved questions, assumptions, and follow-up decisions. |

---

## 3. Recommended Reading Order

### 3.1 Product and Planning

Read these first to understand the purpose and scope of the product:

1. `01_product_brief.md`
2. `02_requirements.md`
3. `10_risks_open_questions.md`

### 3.2 UX and Recommendation Behavior

Read these to understand the user journey and recommendation behavior:

1. `03_user_journey_ux_flow.md`
2. `07_card_and_strategy_rules.md`
3. `04_calculation_logic.md`

### 3.3 Engineering Implementation

Read these when implementing the product:

1. `02_requirements.md`
2. `05_data_model.md`
3. `06_api_contract.md`
4. `04_calculation_logic.md`
5. `07_card_and_strategy_rules.md`

### 3.4 QA and Release Validation

Read these when preparing test cases and validating release readiness:

1. `09_qa_acceptance_criteria.md`
2. `02_requirements.md`
3. `03_user_journey_ux_flow.md`
4. `04_calculation_logic.md`
5. `07_card_and_strategy_rules.md`

### 3.5 Analytics and Measurement

Read this when implementing or validating tracking:

1. `08_tracking_analytics.md`

---

## 4. Source of Truth by Topic

| Topic | Primary Document |
|---|---|
| Product goals and MVP scope | `01_product_brief.md` |
| Functional requirements | `02_requirements.md` |
| UX flow and user journey | `03_user_journey_ux_flow.md` |
| Calculation formulas and assumptions | `04_calculation_logic.md` |
| Data entities and fields | `05_data_model.md` |
| API request/response behavior | `06_api_contract.md` |
| Card eligibility and strategy ranking | `07_card_and_strategy_rules.md` |
| Analytics events and funnel tracking | `08_tracking_analytics.md` |
| QA test cases and acceptance criteria | `09_qa_acceptance_criteria.md` |
| Risks and open questions | `10_risks_open_questions.md` |

---

## 5. Maintenance Rules

1. Keep this document focused on documentation navigation.
2. Do not duplicate detailed requirements from other documents.
3. When a new document is added, update the documentation set table.
4. When a document is renamed, update all references in this index.
5. When ownership or source-of-truth responsibility changes, update the source-of-truth table.
6. Detailed business logic, UX rules, API behavior, QA criteria, and project scope should remain in their dedicated documents.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.1 | Product / Docs | Removed duplicated product scope, MVP, non-MVP, and logic details; refocused document as navigation index and source-of-truth map. |
| 2026-05-16 | 0.1.0 | Product / Docs | Initial draft created. |
