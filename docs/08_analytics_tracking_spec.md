---
doc_id: DOC-008
title: Analytics Tracking Specification
version: 0.2.0
status: Draft
owner: Product Analytics Lead
reviewers:
  - Product Owner
  - Engineering Lead
  - Growth Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Analytics Tracking Specification

## 1. Overview

This document defines analytics events, event properties, funnel metrics, and measurement requirements for the Rental Rewards Strategy Tool.

Analytics should help the team understand:

- User completion behavior.
- Reward preference distribution.
- Strategy recommendation performance.
- CTA conversion.
- Cashback versus miles engagement.
- Impact of miles ratio display.
- Existing-card versus missing-card scenarios.

---

## 2. Tracking Principles

### 2.1 Consistency

Use consistent event names and property names across platforms.

---

### 2.2 Minimal Sensitive Data

Do not track sensitive payment or card details.

Allowed:

- Card IDs.
- Reward preferences.
- Selected card categories.
- Result strategy type.

Do not track:

- Full credit card numbers.
- CVV.
- Bank login credentials.
- Sensitive personal identifiers.

---

### 2.3 Calculation Transparency

Track the assumptions shown to the user where useful.

For miles strategies, include `base_spending_per_mile` and `estimated_miles_earned`.

---

## 3. Core Event Naming Convention

Use snake_case event names.

Examples:

```text
calculator_started
rent_amount_entered
reward_preference_selected
effort_tolerance_selected
existing_cards_selected
result_viewed
cta_clicked
calculation_error_viewed
```

---

## 4. Global Event Properties

Include where available:

| Property | Type | Description |
| --- | --- | --- |
| `session_id` | String | Anonymous session ID |
| `user_id` | String | User ID if logged in; not required for MVP |
| `timestamp` | ISO datetime | Event timestamp |
| `platform` | String | Web, mobile web, app, embedded |
| `locale` | String | Locale |
| `currency` | String | Expected HKD |
| `experiment_id` | String | Optional experiment ID |
| `variant_id` | String | Optional experiment variant |

---

## 5. Funnel Events

### 5.1 Calculator Started

```json
{
  "event_name": "calculator_started",
  "entry_point": "landing_page",
  "platform": "web"
}
```

---

### 5.2 Rent Amount Entered

```json
{
  "event_name": "rent_amount_entered",
  "rent_amount_bucket": "10000_14999",
  "currency": "HKD"
}
```

Do not track exact rent amount unless explicitly approved.

Recommended rent buckets:

```text
0_4999
5000_9999
10000_14999
15000_19999
20000_29999
30000_49999
50000_plus
```

---

### 5.3 Reward Preference Selected

```json
{
  "event_name": "reward_preference_selected",
  "reward_preference": "miles"
}
```

Allowed values:

```text
cashback
miles
balanced
not_sure
```

---

### 5.4 Effort Tolerance Selected

```json
{
  "event_name": "effort_tolerance_selected",
  "effort_tolerance": "medium"
}
```

Allowed values:

```text
low
medium
high
```

---

### 5.5 Existing Cards Selected

```json
{
  "event_name": "existing_cards_selected",
  "owned_card_count": 2,
  "owned_card_reward_types": ["cashback", "miles"]
}
```

Do not track full card numbers or sensitive card details.

---

## 6. Result Events

### 6.1 Result Viewed — Cashback

```json
{
  "event_name": "result_viewed",
  "strategy_type": "cashback",
  "recommended_card_id": "card_002",
  "is_owned_card": false,
  "cashback_rate": 0.015,
  "estimated_cashback_bucket_hkd": "100_199",
  "service_fee_bucket_hkd": "100_199",
  "net_value_bucket_hkd": "0_99"
}
```

---

### 6.2 Result Viewed — Miles

```json
{
  "event_name": "result_viewed",
  "strategy_type": "miles",
  "recommended_card_id": "card_001",
  "is_owned_card": true,
  "base_spending_per_mile": 6,
  "estimated_miles_earned_bucket": "2000_2999",
  "mile_value_enabled": true,
  "estimated_miles_value_bucket_hkd": "200_299",
  "service_fee_bucket_hkd": "100_199",
  "net_value_bucket_hkd": "0_99",
  "promotion_used_in_calculation": false
}
```

---

### 6.3 Result Viewed — Mixed

```json
{
  "event_name": "result_viewed",
  "strategy_type": "mixed",
  "cashback_card_id": "card_002",
  "miles_card_id": "card_001",
  "base_spending_per_mile": 6,
  "estimated_cashback_bucket_hkd": "0_99",
  "estimated_miles_earned_bucket": "1000_1999",
  "mile_value_enabled": false,
  "service_fee_bucket_hkd": "100_199",
  "promotion_used_in_calculation": false
}
```

---

## 7. CTA Events

### 7.1 CTA Clicked — Generic

```json
{
  "event_name": "cta_clicked",
  "cta_type": "view_card_details",
  "strategy_type": "miles",
  "card_id": "card_001",
  "is_owned_card": false
}
```

---

### 7.2 CTA Clicked — Miles

```json
{
  "event_name": "cta_clicked",
  "cta_type": "view_miles_card_details",
  "strategy_type": "miles",
  "card_id": "card_001",
  "base_spending_per_mile": 6,
  "estimated_miles_earned_bucket": "2000_2999",
  "mile_value_enabled": true
}
```

---

### 7.3 CTA Clicked — Cashback

```json
{
  "event_name": "cta_clicked",
  "cta_type": "view_cashback_card_details",
  "strategy_type": "cashback",
  "card_id": "card_002",
  "cashback_rate": 0.015
}
```

---

## 8. Error Events

### 8.1 Calculation Error Viewed

```json
{
  "event_name": "calculation_error_viewed",
  "error_code": "MISSING_MILES_RATIO",
  "card_id": "card_001"
}
```

Allowed error codes:

```text
INVALID_RENT_AMOUNT
NO_MATCHING_CARD
MISSING_MILES_RATIO
INVALID_MILES_RATIO
CALCULATION_FAILED
DATA_UNAVAILABLE
```

---

## 9. Recommended Bucketing

### 9.1 HKD Buckets

```text
negative
0
1_99
100_199
200_499
500_999
1000_plus
```

---

### 9.2 Miles Earned Buckets

```text
0_499
500_999
1000_1999
2000_2999
3000_4999
5000_plus
```

---

### 9.3 Base Spending Per Mile Buckets

```text
4_or_better
5
6
7_8
9_or_more
unknown
```

---

## 10. Analytics Questions Enabled

The tracking plan should help answer:

- What percentage of users complete the calculator?
- Which reward preference is most common?
- Do users click miles strategies when the base spending-to-mile ratio is better?
- Do users prefer cashback over miles when service fee is shown?
- What percentage of users view miles results but switch to cashback?
- Does displaying estimated miles value improve miles CTA conversion?
- Are users more likely to click when they already own the recommended card?
- How often are cards excluded due to missing miles ratio data?
- How often are promotional offers viewed but not used in calculation?

---

## 11. Privacy Requirements

The analytics implementation must not collect:

- Full payment card numbers.
- CVV.
- Bank login credentials.
- Exact rent amount unless approved.
- Sensitive personal identifiers unless required and consented.

Use anonymous IDs by default.

---

## 12. QA Requirements

Analytics QA should verify:

- Required events fire once per intended user action.
- Miles result events include `base_spending_per_mile`.
- Miles result events include `estimated_miles_earned_bucket`.
- Cashback events are not affected by miles fields.
- Error events fire for missing or invalid miles ratio.
- CTA events include correct strategy type.
- No sensitive card data is sent.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product Analytics / Engineering | Initial analytics tracking specification created. |
| 2026-05-16 | 0.2.0 | Product Analytics / Engineering | Added miles ratio properties to result and CTA tracking events. |
