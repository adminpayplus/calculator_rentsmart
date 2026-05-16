# Project Documentation README

## 1. Purpose

This folder contains the product, UX, engineering, analytics, QA, and project risk documentation for the rent payment card reward recommendation tool.

This README explains how to use the documentation set.

It should not duplicate detailed product scope, MVP rules, calculation logic, UX flow, data model, API contracts, or QA criteria. Those details are maintained in the dedicated documents inside this folder.

---

## 2. Start Here

For the full documentation map, read:

```text
00_doc_index.md
```

The documentation index lists all documents, recommended reading paths, and the primary source of truth for each topic.

---

## 3. Documentation Files

| Document | Description |
| --- | --- |
| `00_doc_index.md` | Documentation map and reading guide. |
| `01_product_brief.md` | Product purpose, users, goals, MVP scope, and non-goals. |
| `02_requirements.md` | Functional and non-functional requirements. |
| `03_user_journey_ux_flow.md` | UX journey, flow steps, result behavior, and CTA guidance. |
| `04_calculation_logic.md` | Calculation formulas, reward assumptions, fee handling, and net value logic. |
| `05_data_model.md` | Data entities, fields, relationships, and data assumptions. |
| `06_api_contract.md` | API endpoints, request/response structures, and error behavior. |
| `07_card_and_strategy_rules.md` | Card rules, eligibility, strategy generation, and recommendation ranking. |
| `08_tracking_analytics.md` | Analytics events, funnel tracking, and measurement rules. |
| `09_qa_acceptance_criteria.md` | Acceptance criteria, QA scenarios, and release validation checklist. |
| `10_risks_open_questions.md` | Risks, assumptions, unresolved questions, and decision log. |

---

## 4. How to Use These Docs

### For Product Review

Start with:

- `01_product_brief.md`
- `02_requirements.md`
- `03_user_journey_ux_flow.md`
- `10_risks_open_questions.md`

### For UX / Design

Start with:

- `03_user_journey_ux_flow.md`
- `01_product_brief.md`
- `02_requirements.md`
- `09_qa_acceptance_criteria.md`

### For Engineering

Start with:

- `02_requirements.md`
- `05_data_model.md`
- `06_api_contract.md`
- `04_calculation_logic.md`
- `07_card_and_strategy_rules.md`

### For QA

Start with:

- `09_qa_acceptance_criteria.md`
- `02_requirements.md`
- `03_user_journey_ux_flow.md`
- `04_calculation_logic.md`

### For Analytics

Start with:

- `08_tracking_analytics.md`
- `03_user_journey_ux_flow.md`

---

## 5. Documentation Maintenance

When updating documentation:

- Update the most specific document for the topic.
- Avoid duplicating the same rule across multiple documents.
- If a rule must be referenced from another document, link to the source document instead of restating it.
- Update `00_doc_index.md` when documents are added, removed, renamed, or ownership changes.
- Update the change log inside the modified document where applicable.

---

## 6. Source-of-Truth Rule

If two documents appear to conflict, follow the most specific source document for that topic.

### Examples

| Topic | Source Document |
| --- | --- |
| Product scope | `01_product_brief.md` |
| Functional requirements | `02_requirements.md` |
| UX behavior | `03_user_journey_ux_flow.md` |
| Calculation logic | `04_calculation_logic.md` |
| Data model | `05_data_model.md` |
| API behavior | `06_api_contract.md` |
| Card and strategy rules | `07_card_and_strategy_rules.md` |
| Analytics | `08_tracking_analytics.md` |
| QA criteria | `09_qa_acceptance_criteria.md` |
| Risks and open questions | `10_risks_open_questions.md` |

If a conflict remains unresolved, document it in:

```text
10_risks_open_questions.md
```

---

## Main Changes Made

1. Removed duplicated discussion of:
   - project logic
   - MVP vs non-MVP
   - product scope
   - calculation behavior
   - detailed recommendation rules
   - UX rules already covered elsewhere

2. Refocused:
   - `00_doc_index.md` as the **central document map**
   - `docs/README.md` as the **folder-level usage guide**

3. Added clear source-of-truth guidance to prevent developers from following duplicated or outdated rules.
