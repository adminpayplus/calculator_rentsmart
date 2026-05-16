---
doc_id: DOC-004
title: Calculation Logic Specification
version: 0.1.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Lead
  - Data Lead
  - QA Lead
approvers:
  - Engineering Owner
  - Product Owner
last_updated: 2026-05-16
---

# Calculation Logic Specification

## 1. Purpose

This document defines the calculation logic for estimating rent payment reward value.

The logic should be implemented independently from frontend UI.

---

## 2. Key Inputs

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `rent_amount` | number | yes | Monthly rent amount |
| `service_fee_rate` | number | yes | Fee rate applied to rent |
| `reward_preference` | string | yes | `cashback`, `miles`, `compare` |
| `effort_tolerance` | string | yes | `simple`, `balanced`, `maximize` |
| `owned_card_ids` | array | no | Cards owned by user |
| `mile_value` | number | yes | HKD value per mile |
| `card_rules` | array | yes | Card reward rules |
| `promotion_rules` | array | no | Active promotions |

---

## 3. Core Outputs

| Field | Type | Description |
| --- | --- | --- |
| `plans` | array | Strategy result plans |
| `recommended_plan_id` | string | ID of recommended plan |
| `assumptions` | object | Calculation assumptions |
| `warnings` | array | Calculation warnings |
| `disclaimers` | array | Applicable disclaimers |

---

## 4. Service Fee Calculation

Basic formula:

```text
service_fee = rent_amount * service_fee_rate
```

If a minimum fee or maximum fee exists, apply it after the basic fee calculation.

```text
service_fee = max(service_fee, minimum_fee)
service_fee = min(service_fee, maximum_fee)
```

Only apply minimum or maximum fee rules if configured.

---

## 5. Cashback Calculation

For each card allocation:

```text
eligible_amount = allocated_amount
```

If the card has a spending cap:

```text
eligible_amount = min(allocated_amount, spending_cap)
```

Cashback:

```text
cashback = eligible_amount * cashback_rate
```

If the card has a cashback cap:

```text
cashback = min(cashback, cashback_cap)
```

If minimum spend exists and allocation is below minimum:

```text
cashback = 0
```

If rent payment is excluded:

```text
cashback = 0
```

---

## 6. Miles Calculation

For each card allocation:

```text
eligible_amount = allocated_amount
```

If the card has a spending cap:

```text
eligible_amount = min(allocated_amount, spending_cap)
```

Miles:

```text
miles = eligible_amount / hkd_per_mile
```

If a miles cap exists:

```text
miles = min(miles, miles_cap)
```

Miles value:

```text
miles_value = miles * mile_value
```

If minimum spend exists and allocation is below minimum:

```text
miles = 0
miles_value = 0
```

If rent payment is excluded:

```text
miles = 0
miles_value = 0
```

---

## 7. Net Value Calculation

For cashback-only plan:

```text
gross_reward_value = total_cashback
net_value = gross_reward_value - service_fee
```

For miles-only plan:

```text
gross_reward_value = total_miles_value
net_value = gross_reward_value - service_fee
```

For mixed plan:

```text
gross_reward_value = total_cashback + total_miles_value
net_value = gross_reward_value - service_fee
```

---

## 8. Service Fee Coverage Rate

```text
coverage_rate = cash_equivalent_reward_value / service_fee
```

For cashback plan:

```text
cash_equivalent_reward_value = total_cashback
```

For mixed plan, two values may be shown:

```text
cashback_coverage_rate = total_cashback / service_fee
total_value_coverage_rate = (total_cashback + total_miles_value) / service_fee
```

---

## 9. Effective Cost Per Mile

Use only when:

- Plan includes miles.
- Net cash cost remains after cashback.
- Miles earned is greater than zero.

Formula:

```text
remaining_cash_cost = service_fee - total_cashback
effective_cost_per_mile = remaining_cash_cost / total_miles
```

If remaining cash cost is less than or equal to zero:

```text
effective_cost_per_mile = 0
```

---

## 10. Plan Generation

The system should generate candidate plans from available card rules.

Minimum plan types:

- Simple cashback plan.
- Balanced cashback plan.
- Highest cashback plan.
- Miles plan.
- Mixed cashback and miles plan.

The final UI may show only the most relevant plans.

---

## 11. Allocation Logic

MVP allocation logic may use a greedy approach.

Suggested order for cashback:

1. Highest effective cashback rate.
2. Highest remaining reward cap.
3. Owned cards first.
4. Lower complexity first.

Suggested order for miles:

1. Lowest HKD per mile.
2. Highest eligible cap.
3. Owned cards first.
4. Lower complexity first.

Mixed strategy:

1. Allocate to cashback cards until cashback value is no longer efficient or cap is reached.
2. Allocate remaining rent amount to miles cards.
3. Calculate total value and effective cost per mile.

---

## 12. Recommendation Scoring

Each generated plan should receive a recommendation score.

Suggested factors:

```text
score =
  net_value_score
+ simplicity_score
+ ownership_score
+ preference_match_score
+ action_readiness_score
- complexity_penalty
- missing_card_penalty
- low_confidence_penalty
```

### 12.1 Simplicity Score

Higher when:

- Fewer cards are used.
- Allocation is easy to explain.
- No promotion registration is needed.

### 12.2 Ownership Score

Higher when:

- User owns all required cards.
- User owns most required cards.

### 12.3 Preference Match Score

Higher when:

- Plan matches selected reward preference.
- For `compare`, both cashback and miles may be considered.

### 12.4 Missing Card Penalty

Apply when:

- Plan requires cards not owned by user.
- Card has no application link.
- Card availability is uncertain.

---

## 13. Low-Rent Rules

If rent amount is below the low-rent threshold:

- Prefer simple plan unless another plan has materially higher value.
- Avoid recommending many cards for small incremental gain.
- Show annualized value.

Material difference threshold should be configurable.

Example:

```text
If highest value plan exceeds simple plan by less than HK$50/month, recommend simple plan.
```

---

## 14. High-Rent Rules

If rent amount is above the high-rent threshold:

- Check cashback cap impact.
- Generate mixed cashback and miles plan.
- Show service fee coverage rate.
- Show effective cost per mile, if applicable.

---

## 15. Rounding Rules

Default rounding:

- Currency: nearest HK$1.
- Miles: nearest whole mile.
- Percentages: one decimal place.
- Cost per mile: four decimal places if below HK$1.

Rounding rules should be applied only for display.

Internal calculation should preserve precision.

---

## 16. Assumptions

The result must include assumptions used.

Examples:

- Service fee rate.
- Mile valuation.
- Promotion eligibility.
- Reward cap period.
- Rent transaction eligibility.

---

## 17. Warnings

The calculation engine should return warnings where applicable.

Examples:

- Reward cap reached.
- Cashback does not fully cover service fee.
- Promotion data is missing.
- User does not own required card.
- Miles valuation is assumption-based.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Engineering / Product | Initial draft created. |
