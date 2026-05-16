---
doc_id: DOC-000
title: Documentation Index
version: 0.2.0
status: Draft
owner: Product Owner
reviewers:
  - Product Lead
  - Engineering Lead
  - UX Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Documentation Index

## 1. Purpose

This document serves as the central index and governance reference for the Rental Rewards Strategy Tool documentation set.

It defines:

- The complete documentation structure.
- The purpose of each document.
- Documentation ownership.
- Versioning expectations.
- Current MVP reward logic scope.
- How future changes should be managed.

This document should be treated as the starting point for product, design, engineering, content, analytics, and AI-assisted development work.

---

## 2. Documentation Structure

The repository documentation is organized under the `/docs` directory.

```text
/docs
  00_docs_index.md
  01_project_charter.md
  02_product_requirements.md
  03_user_journey_ux_flow.md
  04_calculation_logic.md
  05_card_promotion_data_management.md
  06_content_cta_spec.md
  07_platform_integration_spec.md
  08_analytics_tracking_spec.md
  09_ai_coding_guidelines.md
```

A root-level `README.md` provides a high-level overview of the project, MVP scope, reward logic, documentation structure, and implementation principles.

---

## 3. Document Index

| Doc ID | File | Purpose | Primary Audience |
| --- | --- | --- | --- |
| DOC-000 | `00_docs_index.md` | Documentation index, structure, ownership, and governance | All contributors |
| DOC-001 | `01_project_charter.md` | Product purpose, positioning, MVP scope, and principles | Product, leadership, design, engineering |
| DOC-002 | `02_product_requirements.md` | Functional requirements, product behavior, and MVP acceptance criteria | Product, engineering, QA |
| DOC-003 | `03_user_journey_ux_flow.md` | User journey, UX flow, result behavior, and screen-level guidance | Product, design, frontend |
| DOC-004 | `04_calculation_logic.md` | Cashback, miles, service fee, and recommendation calculation logic | Product, engineering, QA |
| DOC-005 | `05_card_promotion_data_management.md` | Card, reward, promotion, and data maintenance model | Product, data, engineering |
| DOC-006 | `06_content_cta_spec.md` | Copy rules, result messaging, disclaimers, tooltips, and CTAs | Product, content, design |
| DOC-007 | `07_platform_integration_spec.md` | Platform, API, frontend, backend, CMS, and integration requirements | Engineering, product |
| DOC-008 | `08_analytics_tracking_spec.md` | Event tracking, funnel metrics, experiment metrics, and analytics schema | Product analytics, engineering |
| DOC-009 | `09_ai_coding_guidelines.md` | Rules for AI-assisted implementation and coding guardrails | Engineering, AI coding agents |

---

## 4. Current MVP Reward Logic Scope

The MVP supports two primary reward types:

- Cashback.
- Miles.

It may also support a mixed strategy where cashback and miles are calculated separately and presented together.

---

### 4.1 Cashback Scope

Cashback calculation uses:

- Eligible spending.
- Cashback rate.
- Cashback cap, if applicable.
- Service fee.
- Net estimated gain or cost.

Cashback logic is independent from miles logic.

Standard formula:

```text
cashback_earned = eligible_spending * cashback_rate
```

If a cap applies:

```text
cashback_earned = min(eligible_spending * cashback_rate, cashback_cap_hkd)
```

Net value:

```text
net_cashback_value = cashback_earned - service_fee
```

---

### 4.2 Miles Scope

Miles calculation must use the card-specific base spending-to-mile conversion ratio.

Example:

```text
HK$6 eligible spending = 1 mile
```

Displayed as:

```text
HK$6 = 1 mile
```

or:

```text
6:1
```

Standard formula:

```text
miles_earned = floor(eligible_spending / base_spending_per_mile)
```

Different cards may have different base conversion ratios, such as:

- HK$6 = 1 mile.
- HK$5 = 1 mile.
- HK$4 = 1 mile.

The product must not assume a universal miles earning rate.

For MVP, the miles calculation uses only the card’s base spending-to-mile conversion ratio.

---

### 4.3 MVP Exclusions for Miles

The MVP does not support calculation of:

- Promotional miles conversion ratios.
- Welcome-offer miles conversion ratios.
- Limited-time accelerated miles earning.
- Bonus miles campaigns.
- Complex tiered miles earning.
- Merchant-category-specific miles multipliers.
- Issuer-specific rounding exceptions.

Promotion and welcome-offer information may be displayed as descriptive content if available, but it must not be used by the MVP calculation engine.

---

## 5. Documentation Governance

### 5.1 Source of Truth

The `/docs` directory is the source of truth for:

- Product scope.
- UX flow.
- Calculation rules.
- Data model.
- Copy and CTA behavior.
- Platform integration.
- Analytics tracking.
- AI coding guardrails.

If implementation differs from documentation, the documentation and implementation must be reconciled before release.

---

### 5.2 Ownership

| Area | Primary Owner | Supporting Owners |
| --- | --- | --- |
| Product scope | Product Owner | Product Lead |
| UX flow | UX Lead | Product Owner |
| Calculation logic | Product Owner | Engineering Lead, QA |
| Card and promotion data | Product Owner | Data Owner, Engineering Lead |
| Copy and CTA | Content Lead | Product Owner, UX Lead |
| Platform integration | Engineering Lead | Product Owner |
| Analytics | Product Analytics Lead | Engineering Lead |
| AI coding guidelines | Engineering Lead | Product Owner |

---

### 5.3 Versioning Rules

Use semantic-style documentation versioning:

```text
major.minor.patch
```

Recommended interpretation:

| Version Type | Meaning |
| --- | --- |
| Major | Breaking change to product scope, calculation logic, or data model |
| Minor | New feature, new requirement, or meaningful behavior change |
| Patch | Copy edit, clarification, typo fix, non-functional change |

Example:

```text
0.2.0
```

means:

- Draft-stage documentation.
- Minor requirement update from previous version.
- Non-final production release.

---

### 5.4 Change Log Requirement

Every documentation file should include a change log using the following format:

```markdown
# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| YYYY-MM-DD | 0.1.0 | Product / Engineering | Initial draft created. |
```

---

## 6. Global Terminology

Use the following terms consistently across all documents.

---

### 6.1 Reward Terminology

| Concept | Preferred Term |
| --- | --- |
| HKD spending needed for 1 mile | Base spending-to-mile conversion ratio |
| Numeric value for HKD needed per mile | `base_spending_per_mile` |
| Human-readable miles ratio | HK$6 = 1 mile |
| Ratio shorthand | 6:1 |
| Miles output | Estimated miles earned |
| HKD value assigned to miles | Estimated miles value |
| Cashback output | Cashback reward |
| Combined recommendation | Mixed cashback and miles strategy |

---

### 6.2 Terms to Avoid

| Avoid | Reason |
| --- | --- |
| Miles cashback | Confusing; mixes two reward concepts |
| Cashback miles | Confusing; mixes two reward concepts |
| Miles percentage | Miles are not percentage-based in MVP logic |
| Universal miles rate | Incorrect because cards vary |
| Promo miles rate | Not supported in MVP calculation |
| Welcome miles calculation | Not supported in MVP calculation |
| Best miles card | May be misleading without eligibility and user preference context |

---

## 7. Recommended Update Order

When making meaningful changes to reward logic, update docs in this order:

1. `04_calculation_logic.md`
2. `05_card_promotion_data_management.md`
3. `02_product_requirements.md`
4. `03_user_journey_ux_flow.md`
5. `06_content_cta_spec.md`
6. `07_platform_integration_spec.md`
7. `08_analytics_tracking_spec.md`
8. `09_ai_coding_guidelines.md`
9. `01_project_charter.md`
10. `00_docs_index.md`
11. `README.md`

This ensures core calculation and data definitions are correct before UX, content, analytics, and implementation guidance are updated.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial documentation index created. |
| 2026-05-16 | 0.2.0 | Product / Engineering | Added MVP reward logic scope for cashback and base miles conversion ratio. |
