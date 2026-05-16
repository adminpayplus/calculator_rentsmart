---
doc_id: DOC-009
title: AI Coding Guidelines
version: 0.1.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Lead
  - QA Lead
  - Security Reviewer
approvers:
  - Engineering Owner
  - Product Owner
last_updated: 2026-05-16
---


# AI Coding Guidelines

## 1. Purpose

This document provides guidelines for developers and AI coding agents working on this project.

The goal is to keep implementation clean, maintainable, and aligned with product requirements.

---

## 2. General Rules

- Follow the product specs in `/docs`.
- Do not invent new business requirements unless requested.
- Do not hard-code card reward rules in UI components.
- Do not hard-code promotion terms in calculation functions.
- Do not remove disclaimers.
- Do not hide service fees.
- Keep calculation logic separate from rendering.
- Prefer simple implementation over premature abstraction.

---

## 3. Code Organization

Recommended structure:

```text
/src
  /core
    calculationEngine.ts
    recommendationScoring.ts
    allocation.ts
  /data
    cards.json
    promotions.json
  /adapters
    dataAdapter.ts
    analyticsAdapter.ts
  /ui
    components
    pages
  /config
    defaultConfig.ts
  /types
    index.ts
```

Actual structure may vary by platform.

---

## 4. Calculation Engine Rules

The calculation engine should:

- Accept plain input objects.
- Return plain output objects.
- Avoid direct DOM access.
- Avoid platform-specific dependencies.
- Avoid analytics calls.
- Avoid UI copy where possible.

---

## 5. UI Rules

The UI should:

- Use calculation output as source of truth.
- Show service fee clearly.
- Show net value clearly.
- Show warnings where returned.
- Show fallback when missing cards exist.
- Keep mobile layout readable.

---

## 6. Data Rules

Card and promotion data should:

- Use stable IDs.
- Include last updated date.
- Include confidence level.
- Include source URL where possible.
- Be validated before use.

---

## 7. AI Agent Boundaries

AI coding agents may:

- Generate components.
- Generate calculation functions.
- Generate test cases.
- Refactor code.
- Create JSON schemas.
- Improve copy using existing content spec.

AI coding agents must not:

- Invent real credit card rates without provided data.
- Claim bank terms are current without verification.
- Remove legal or estimation disclaimers.
- Store personal data by default.
- Add payment processing.
- Add login unless requested.
- Add third-party dependencies without approval.

---

## 8. Testing Requirements

Minimum tests:

- Valid rent amount calculation.
- Invalid rent amount handling.
- Service fee calculation.
- Cashback cap handling.
- Miles calculation.
- Mixed strategy calculation.
- Missing card behavior.
- Low-rent recommendation.
- High-rent recommendation.
- Expired promotion exclusion.

---

## 9. Example Unit Test Cases

### Case 1: Basic Cashback

Input:

```json
{
  "rent_amount": 20000,
  "service_fee_rate": 0.015,
  "cashback_rate": 0.03
}
```

Expected:

```text
service_fee = 300
cashback = 600
net_value = 300
```

---

### Case 2: Cashback Cap

Input:

```json
{
  "allocated_amount": 20000,
  "cashback_rate": 0.04,
  "cashback_cap": 400
}
```

Expected:

```text
cashback = 400
```

---

### Case 3: Effective Cost Per Mile

Input:

```json
{
  "service_fee": 900,
  "total_cashback": 500,
  "total_miles": 20000
}
```

Expected:

```text
remaining_cash_cost = 400
effective_cost_per_mile = 0.02
```

---

## 10. Pull Request Checklist

Before merging, confirm:

- Product requirement is followed.
- Calculation logic is tested.
- Service fee is visible.
- Result has CTA.
- Missing card state is handled.
- Disclaimer is present.
- Mobile layout is checked.
- Analytics events are preserved.
- No sensitive personal data is collected.
- No card rules are hard-coded into UI.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Engineering / Product | Initial draft created. |
