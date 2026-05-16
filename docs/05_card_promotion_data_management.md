---
doc_id: DOC-005
title: Card and Promotion Data Management
version: 0.2.0
status: Draft
owner: Data Owner
reviewers:
  - Product Owner
  - Engineering Lead
  - QA Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Card and Promotion Data Management

## 1. Overview

This document defines how card, reward, and promotion data should be structured, maintained, and validated for the Rental Rewards Strategy Tool.

The card data model must support cashback and miles calculations.

For miles cards, the MVP requires a base spending-to-mile conversion ratio.

Promotional and welcome-offer miles ratios are excluded from MVP calculations.

---

## 2. Data Principles

### 2.1 Accuracy

Card and promotion data should be verified against reliable sources before use.

---

### 2.2 Maintainability

Data fields should be structured and reusable.

Avoid storing critical calculation rules only in free-text descriptions.

---

### 2.3 Calculation Safety

The calculation engine should only use structured fields that are explicitly supported.

For MVP, promotional miles ratios must not be used in calculation.

---

### 2.4 Transparency

The UI should display the key assumptions used in calculation.

For miles cards, this includes:

```text
HK$6 = 1 mile
```

or equivalent.

---

## 3. Reward Types

Supported reward types:

```text
cashback
miles
mixed
```

Definitions:

| Reward Type | Description |
| --- | --- |
| `cashback` | Card primarily earns cashback |
| `miles` | Card primarily earns miles using base spending-to-mile conversion ratio |
| `mixed` | Card has both cashback and miles components or can be used in mixed strategy |

---

## 4. Recommended Card Data Model

```json
{
  "card_id": "string",
  "card_name": "string",
  "issuer": "string",
  "reward_type": "cashback | miles | mixed",
  "currency": "HKD",
  "cashback": {
    "cashback_rate": 0.01,
    "cashback_cap_hkd": 100,
    "minimum_spending_hkd": 0,
    "eligible_for_rent_payment": true
  },
  "miles": {
    "base_spending_per_mile": 6,
    "display_miles_ratio": "HK$6 = 1 mile",
    "miles_program": "string",
    "eligible_for_rent_payment": true
  },
  "promotion": {
    "has_promotion": false,
    "promotion_description": "",
    "promotion_url": "",
    "promotion_used_in_calculation": false
  },
  "metadata": {
    "is_active": true,
    "last_verified": "YYYY-MM-DD",
    "source_url": ""
  }
}
```

---

## 5. Field Definitions

### 5.1 Core Card Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `card_id` | String | Yes | Unique card identifier |
| `card_name` | String | Yes | Public card name |
| `issuer` | String | Yes | Card issuer |
| `reward_type` | Enum | Yes | `cashback`, `miles`, or `mixed` |
| `currency` | String | Yes | Default currency, expected HKD |

---

### 5.2 Cashback Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `cashback.cashback_rate` | Number | Required for cashback cards | Cashback rate as decimal. Example: `0.015` means `1.5%` |
| `cashback.cashback_cap_hkd` | Number | Optional | Maximum cashback in HKD |
| `cashback.minimum_spending_hkd` | Number | Optional | Minimum spending requirement |
| `cashback.eligible_for_rent_payment` | Boolean | Yes | Whether rent payment is reward eligible |

---

### 5.3 Miles Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `miles.base_spending_per_mile` | Number | Required for miles cards | Amount of eligible spending required to earn 1 mile. Example: `6` means HK$6 eligible spending = 1 mile |
| `miles.display_miles_ratio` | String | Recommended | Human-readable ratio. Example: `HK$6 = 1 mile` |
| `miles.miles_program` | String | Optional | Related miles or loyalty program |
| `miles.eligible_for_rent_payment` | Boolean | Yes | Whether rent payment is miles eligible |

---

### 5.4 Promotion Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `promotion.has_promotion` | Boolean | Yes | Whether a promotion is associated with the card |
| `promotion.promotion_description` | String | Optional | Human-readable promotion description |
| `promotion.promotion_url` | String | Optional | Link to source or promotion details |
| `promotion.promotion_used_in_calculation` | Boolean | Yes | Must be `false` for MVP unless a supported future promotion calculation module is implemented |

---

### 5.5 Metadata Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `metadata.is_active` | Boolean | Yes | Whether the card is currently active in the tool |
| `metadata.last_verified` | Date | Yes | Last date the data was verified |
| `metadata.source_url` | String | Recommended | Source used for data verification |

---

## 6. Validation Rules

### 6.1 Core Validation

- `card_id` must be unique.
- `card_name` must not be empty.
- `issuer` must not be empty.
- `reward_type` must be one of `cashback`, `miles`, or `mixed`.
- `currency` must be `HKD` for MVP.

---

### 6.2 Cashback Card Validation

If `reward_type` is `cashback` or `mixed`, then:

- `cashback.cashback_rate` must be present.
- `cashback.cashback_rate` must be greater than or equal to `0`.
- `cashback.cashback_cap_hkd`, if present, must be greater than or equal to `0`.
- `cashback.eligible_for_rent_payment` must be present.

---

### 6.3 Miles Card Validation

If `reward_type` is `miles` or `mixed`, then:

- `miles.base_spending_per_mile` must be present.
- `miles.base_spending_per_mile` must be greater than `0`.
- `miles.base_spending_per_mile` must represent HKD spending required per 1 mile.
- `miles.display_miles_ratio` should match `base_spending_per_mile`.
- `miles.eligible_for_rent_payment` must be present.
- Promotional or welcome-offer miles ratios must not be stored in `miles.base_spending_per_mile`.

---

### 6.4 Promotion Validation

For MVP:

- `promotion.promotion_used_in_calculation` must be `false`.
- Promotional miles ratios must not affect `base_spending_per_mile`.
- Welcome-offer miles ratios must not affect `base_spending_per_mile`.
- Promotion information may be stored as descriptive text only.

---

## 7. Promotion Miles Ratio Exclusion

For MVP, promotion and welcome-offer miles conversion ratios are not supported.

Promotion data may include text descriptions and external links, but the calculation engine must not use promotional miles ratios.

Examples excluded from MVP:

- First 3 months: HK$3 = 1 mile.
- Welcome offer: extra 10,000 miles.
- Online spending bonus miles.
- Time-limited accelerated miles conversion.
- Overseas spending bonus miles.
- Category-specific miles multiplier.

If such offers are displayed, they must be clearly marked as not included in the estimate.

Recommended copy:

```text
This promotion is not included in the reward estimate.
```

---

## 8. Data Maintenance Workflow

### 8.1 Add New Card

Steps:

1. Create a new `card_id`.
2. Enter card name and issuer.
3. Select reward type.
4. Add cashback fields if applicable.
5. Add miles fields if applicable.
6. Confirm rent payment eligibility.
7. Add promotion description if available.
8. Set `promotion_used_in_calculation` to `false`.
9. Add source URL.
10. Set `last_verified`.
11. Run validation.
12. Approve for release.

---

### 8.2 Update Existing Card

Steps:

1. Review current card data.
2. Verify against source.
3. Update structured fields.
4. Confirm that promotional miles ratios are not stored as base ratios.
5. Update `last_verified`.
6. Run validation.
7. Log change.
8. Approve for release.

---

### 8.3 Deactivate Card

Set:

```json
{
  "metadata": {
    "is_active": false
  }
}
```

Inactive cards should not appear in recommendation results unless explicitly enabled for historical testing.

---

## 9. Data Quality Checks

Run the following checks before release:

- No active card has missing `card_id`.
- No active card has missing `card_name`.
- No active card has missing `issuer`.
- No active cashback card has missing `cashback_rate`.
- No active miles card has missing `base_spending_per_mile`.
- No active miles card has `base_spending_per_mile <= 0`.
- No active miles card uses promotional ratio as base ratio.
- No MVP promotion has `promotion_used_in_calculation = true`.
- All active cards have `last_verified`.
- All active cards have rent payment eligibility flag.

---

## 10. Example Cards

### 10.1 Cashback Card Example

```json
{
  "card_id": "example_cashback_card",
  "card_name": "Example Cashback Card",
  "issuer": "Example Bank",
  "reward_type": "cashback",
  "currency": "HKD",
  "cashback": {
    "cashback_rate": 0.015,
    "cashback_cap_hkd": 200,
    "minimum_spending_hkd": 0,
    "eligible_for_rent_payment": true
  },
  "promotion": {
    "has_promotion": false,
    "promotion_description": "",
    "promotion_url": "",
    "promotion_used_in_calculation": false
  },
  "metadata": {
    "is_active": true,
    "last_verified": "2026-05-16",
    "source_url": ""
  }
}
```

---

### 10.2 Miles Card Example

```json
{
  "card_id": "example_miles_card",
  "card_name": "Example Miles Card",
  "issuer": "Example Bank",
  "reward_type": "miles",
  "currency": "HKD",
  "miles": {
    "base_spending_per_mile": 6,
    "display_miles_ratio": "HK$6 = 1 mile",
    "miles_program": "Example Miles",
    "eligible_for_rent_payment": true
  },
  "promotion": {
    "has_promotion": true,
    "promotion_description": "Welcome offer may provide bonus miles. Not included in estimate.",
    "promotion_url": "",
    "promotion_used_in_calculation": false
  },
  "metadata": {
    "is_active": true,
    "last_verified": "2026-05-16",
    "source_url": ""
  }
}
```

---

### 10.3 Mixed Card Example

```json
{
  "card_id": "example_mixed_card",
  "card_name": "Example Mixed Rewards Card",
  "issuer": "Example Bank",
  "reward_type": "mixed",
  "currency": "HKD",
  "cashback": {
    "cashback_rate": 0.005,
    "cashback_cap_hkd": 100,
    "minimum_spending_hkd": 0,
    "eligible_for_rent_payment": true
  },
  "miles": {
    "base_spending_per_mile": 8,
    "display_miles_ratio": "HK$8 = 1 mile",
    "miles_program": "Example Miles",
    "eligible_for_rent_payment": true
  },
  "promotion": {
    "has_promotion": false,
    "promotion_description": "",
    "promotion_url": "",
    "promotion_used_in_calculation": false
  },
  "metadata": {
    "is_active": true,
    "last_verified": "2026-05-16",
    "source_url": ""
  }
}
```

---

## 11. Source and Verification Notes

Card data should be verified regularly.

Recommended verification frequency:

| Data Type | Recommended Frequency |
| --- | --- |
| Card availability | Monthly |
| Cashback rate | Monthly |
| Miles base conversion ratio | Monthly |
| Reward eligibility | Monthly |
| Promotion text | Weekly or when campaigns change |
| Source URLs | Monthly |

---

## 12. Change Control

Any change to the following fields should trigger review:

- `reward_type`
- `cashback.cashback_rate`
- `cashback.cashback_cap_hkd`
- `miles.base_spending_per_mile`
- `miles.eligible_for_rent_payment`
- `promotion.promotion_used_in_calculation`

Changes to `miles.base_spending_per_mile` are calculation-impacting changes and must be reviewed by Product and Engineering.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Data / Engineering | Initial card and promotion data management specification created. |
| 2026-05-16 | 0.2.0 | Product / Data / Engineering | Added `base_spending_per_mile` field and excluded promotional miles ratios from MVP data model. |
