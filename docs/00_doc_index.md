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

This document is the central index for the documentation in the `docs/` folder.

It helps readers understand:

1. Which documents exist.
2. What each document is for.
3. Which document should be used as the source of truth for each topic.
4. Suggested reading order by role.

This document should stay lightweight and should not duplicate detailed product scope, requirements, calculation logic, UX flow, content rules, integration rules, analytics tracking, or AI coding instructions.

Those details belong in the dedicated documents listed below.

---

## 2. Repository Documentation Structure

```text
README.md
docs/
  00_doc_index.md
  01_product_charter.md
  02_product_requirement.md
  03_user_journey_ux_flow.md
  04_calculation_logic.md
  05_card_promotion_data_management.md
  06_content_CTA_spec.md
  07_platform_integration_spec.md
  08_analytics_tracking_spec.md
  09_ai_coding_guidlines.md
```

Note: If the actual filename for document 05 differs, update the filename here to match the repository exactly.

---

## 3. Documentation Set

| Order | Document | Purpose |
| --- | --- | --- |
| 00 | `00_doc_index.md` | Index for the `docs/` folder and source-of-truth guide. |
| 01 | `01_product_charter.md` | Product purpose, goals, users, scope, success criteria, and high-level product direction. |
| 02 | `02_product_requirement.md` | Product requirements, functional expectations, constraints, and acceptance-oriented requirements. |
| 03 | `03_user_journey_ux_flow.md` | User journey, UX flow steps, decision points, result behavior, and UX guidance. |
| 04 | `04_calculation_logic.md` | Calculation formulas, reward assumptions, fee logic, net value logic, and calculation examples. |
| 05 | `05_card_promotion_data_management.md` | Card, promotion, reward, cap, eligibility, and data management rules. |
| 06 | `06_content_CTA_spec.md` | Content rules, CTA behavior, copy guidance, disclaimers, and user-facing messaging. |
| 07 | `07_platform_integration_spec.md` | Platform integration requirements, external dependencies, and integration behavior. |
| 08 | `08_analytics_tracking_spec.md` | Analytics events, tracking requirements, funnel metrics, and measurement rules. |
| 09 | `09_ai_coding_guidlines.md` | AI-assisted coding rules, implementation guardrails, and coding workflow instructions. |

---

## 4. Source of Truth by Topic

| Topic | Primary Document |
| --- | --- |
| Documentation navigation | `00_doc_index.md` |
| Product purpose, goals, and scope | `01_product_charter.md` |
| Product requirements | `02_product_requirement.md` |
| User journey and UX behavior | `03_user_journey_ux_flow.md` |
| Calculation logic and formulas | `04_calculation_logic.md` |
| Card and promotion data rules | `05_card_promotion_data_management.md` |
| Content, copy, CTA, and disclaimer rules | `06_content_CTA_spec.md` |
| Platform and integration behavior | `07_platform_integration_spec.md` |
| Analytics and tracking | `08_analytics_tracking_spec.md` |
| AI coding and implementation guardrails | `09_ai_coding_guidlines.md` |

---

## 5. Recommended Reading Order

### 5.1 For Product Review
- `01_product_charter.md`
- `02_product_requirement.md`
- `03_user_journey_ux_flow.md`
- `06_content_CTA_spec.md`

### 5.2 For UX / Content Review
- `03_user_journey_ux_flow.md`
- `06_content_CTA_spec.md`
- `01_product_charter.md`
- `02_product_requirement.md`

### 5.3 For Engineering Implementation
- `02_product_requirement.md`
- `04_calculation_logic.md`
- `05_card_promotion_data_management.md`
- `07_platform_integration_spec.md`
- `09_ai_coding_guidlines.md`

### 5.4 For Analytics Implementation
- `08_analytics_tracking_spec.md`
- `03_user_journey_ux_flow.md`
- `06_content_CTA_spec.md`

### 5.5 For QA / Review
- `02_product_requirement.md`
- `03_user_journey_ux_flow.md`
- `04_calculation_logic.md`
- `05_card_promotion_data_management.md`
- `06_content_CTA_spec.md`
- `07_platform_integration_spec.md`
- `08_analytics_tracking_spec.md`

---

## 6. Maintenance Rules

- Keep this document focused on navigation and source-of-truth mapping.
- Do not duplicate detailed rules from other documents.
- If a rule changes, update the most specific source document first.
- If a document is added, removed, renamed, or reordered, update this index.
- If two documents conflict, follow the most specific source document for that topic.
- If the conflict cannot be resolved immediately, add a note to the relevant source document and assign an owner.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.1 | Product / Docs | Updated documentation index to match actual repo structure and removed duplicated product, MVP, logic, and scope content. |
| 2026-05-16 | 0.1.0 | Product / Docs | Initial draft created. |
