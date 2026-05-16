---
doc_id: DOC-002
title: Master Product & Feature Requirements
version: 0.1.0
status: Draft
owner: Product Owner
reviewers:
  - Product Lead
  - Engineering Lead
  - UX Lead
  - Data Lead
approvers:
  - Product Owner
  - Engineering Owner
last_updated: 2026-05-16
---

# Master Product & Feature Requirements

## 1. Overview

This document defines the master product requirements for the **Rental Rewards Strategy Tool**.

The tool recommends rent payment strategies based on:

- Monthly rent amount.
- Reward preference.
- Effort tolerance.
- Existing credit cards.
- Card reward rules.
- Promotion rules.
- Service fee assumptions.

---

## 2. Core Functional Requirements

### FR-001: Rent Amount Input

The system must allow the user to enter a monthly rent amount.

Required behavior:

- Accept a positive numeric value.
- Use **HKD** as the default currency.
- Show a validation error for empty, zero, negative, or invalid input.
- Format large numbers with separators where suitable.

Example:

```text
Monthly rent: HK$20,000
```

---

### FR-002: Reward Preference Selection

The system must allow the user to select a reward preference.

Options:

- Cashback.
- Miles.
- Compare both.

Default option:

- Compare both.

The product should avoid forcing users to choose too early.

---

### FR-003: Effort Tolerance Selection

The system must ask how many cards the user is willing to use.

Options:

- 1 card, simplest.
- 2 to 3 cards, balanced.
- 4 or more cards, maximize value.

This input affects recommendation ranking.

---

### FR-004: Existing Card Selection

The system must allow users to indicate cards they already own.

Minimum supported behavior:

- Search by card name or bank.
- Quick-select common cards.
- Allow **“I am not sure.”**
- Allow **“I do not have these cards.”**

The system must not block users who do not know their card names.

---

### FR-005: Generate Strategy Results

The system must generate up to three strategy result cards:

1. Simplest plan.
2. Recommended plan.
3. Highest value plan.

The recommended plan is not always the highest value plan.

---

### FR-006: Show Calculation Breakdown

Each result card must show:

- Plan name.
- Suitable user type.
- Number of cards required.
- Card allocation amount.
- Estimated reward value.
- Estimated service fee.
- Net gain or net cost.
- Service fee coverage rate.
- Missing cards, if any.
- Next action.

---

### FR-007: Service Fee Handling

The system must calculate the service fee based on rent amount and configured fee rate.

Minimum formula:

```text
service_fee = rent_amount * service_fee_rate
```

The service fee rate must be configurable.

The product must show the service fee as both:

- Dollar amount.
- Part of the net value calculation.

---

### FR-008: Cashback Reward Calculation

The system must estimate cashback based on card rules.

Supported fields:

- Cashback rate.
- Eligible spending cap.
- Monthly cap.
- Reward cap.
- Minimum spending, if applicable.
- Exclusion flag if rent payment is not eligible.

Basic formula:

```text
eligible_amount = min(allocated_amount, card_spending_cap)
cashback = eligible_amount * cashback_rate
cashback = min(cashback, cashback_cap) if cashback_cap exists
```

---

### FR-009: Miles Reward Calculation

The system must estimate miles based on card rules.

Supported fields:

- HKD per mile.
- Eligible spending cap.
- Miles cap.
- Miles valuation assumption.

Basic formula:

```text
miles = eligible_amount / hkd_per_mile
miles_value = miles * mile_value_assumption
```

The mile value assumption must be configurable.

---

### FR-010: Mixed Cashback and Miles Strategy

For high-rent users or users selecting **“compare both”**, the system should support mixed strategies.

A mixed strategy may:

1. Use cashback cards to offset the service fee.
2. Use miles cards for the remaining rent amount.
3. Show effective cost per mile if net cash cost remains.

Example output:

```text
Cashback covers 70% of the service fee.
Remaining cost: HK$300.
Estimated miles earned: 20,000.
Effective cost per mile: HK$0.015.
```

---

### FR-011: Missing Card Handling

If a recommended plan requires cards the user does not own, the result must show:

- What the user can do with existing cards.
- What additional value can be unlocked by applying for missing cards.
- CTA to application page, if available.
- Alternative card, if available.

The system must not show a dead end.

---

### FR-012: Low-Rent User Handling

If the calculated net gain is low, the system should avoid over-complicated recommendations.

Suggested behavior:

- Recommend a simple 1-card strategy.
- Show annualized value.
- Suggest a high-reward card only if the value difference is meaningful.
- Avoid recommending many cards for small incremental value.

---

### FR-013: High-Rent User Handling

If cashback caps limit value, the system should show:

- Cashback cap impact.
- Service fee coverage rate.
- Mixed cashback and miles option.
- Effective cost per mile, where applicable.

---

### FR-014: CTA Generation

Each result must include one or more CTAs.

Possible CTAs:

- Start with existing cards.
- Download app.
- Apply for missing card.
- View setup guide.
- Compare with miles.
- Save result.
- Share result.

At least one CTA must be available for every result state.

---

## 3. Recommendation Ranking Requirements

The system should rank strategies using a weighted approach.

Recommended factors:

- Net value.
- Simplicity.
- Existing card ownership.
- Match with reward preference.
- Number of required cards.
- Missing card penalty.
- Promotion confidence.
- Action readiness.

The ranking method can be simple in MVP.

Example score:

```text
recommendation_score =
  value_score
+ simplicity_score
+ ownership_score
+ preference_match_score
- missing_card_penalty
- complexity_penalty
```

Do not hard-code assumptions into UI components.

---

## 4. Non-Functional Requirements

### NFR-001: Platform Independence

Business logic must be separable from frontend rendering.

The calculation engine should be usable by:

- Webflow embed.
- WordPress plugin.
- Web app.
- Mobile app.
- Backend API.

---

### NFR-002: Configurability

The following values must be configurable:

- Service fee rate.
- Mile value assumption.
- Card reward rules.
- Promotion rules.
- CTA links.
- Disclaimer text.
- Low-rent threshold.
- High-rent threshold.
- Recommendation scoring weights.

---

### NFR-003: Maintainability

Card and promotion data should be maintained separately from calculation logic.

The frontend should consume normalized data.

---

### NFR-004: Performance

The tool should return results quickly enough for interactive use.

Target:

- Calculation response should feel instant for normal user input.
- Initial page load should not depend on heavy external scripts unless required.

---

### NFR-005: Accessibility

The UI should support:

- Keyboard navigation.
- Visible focus states.
- Clear labels.
- Sufficient contrast.
- Mobile-friendly layout.
- Error messages near relevant inputs.

---

### NFR-006: Analytics Readiness

The product must expose key interaction events for analytics.

Examples:

- Rent input completed.
- Preference selected.
- Card selected.
- Result viewed.
- CTA clicked.

---

## 5. Out of Scope for MVP

The following are out of scope unless separately approved:

- Full user account system.
- Payment processing.
- Real-time bank reward verification.
- Credit score checks.
- Automated application submission.
- Bank API integrations.
- Personalized regulated financial advice.
- Advanced tax treatment.
- Multi-currency support.


---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial draft created. |
