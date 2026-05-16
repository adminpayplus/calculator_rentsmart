---
doc_id: DOC-007
title: Platform Integration Specification
version: 0.2.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Owner
  - Product Lead
  - QA Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Platform Integration Specification

## 1. Overview

This document defines platform, frontend, backend, CMS, API, and integration requirements for the Rental Rewards Strategy Tool.

The implementation should keep reward calculation logic reusable and platform-agnostic.

Frontend implementations must not hardcode miles conversion assumptions.

---

## 2. Integration Principles

### 2.1 Platform-Agnostic Business Logic

Reward calculations should be implemented in a reusable module.

The module should not depend on:

- Webflow.
- WordPress.
- React.
- Vue.
- Specific CMS templates.
- Marketing page markup.

---

### 2.2 Structured Card Data

Card data must be structured and validated before calculation.

Miles cards must include `base_spending_per_mile`.

---

### 2.3 No Hardcoded Miles Rate

Frontend and integration layers must not assume a universal miles earning rate.

Miles ratio should come from the card data layer or calculation response.

---

### 2.4 Clear Separation

Separate:

- UI state.
- Card data.
- Calculation logic.
- Recommendation logic.
- Analytics tracking.
- CTA routing.

---

## 3. High-Level Architecture

```text
User Interface
  ↓
Input Validation
  ↓
Card Data Layer
  ↓
Calculation Engine
  ↓
Recommendation Engine
  ↓
Result Renderer
  ↓
Analytics Tracker
  ↓
CTA Router
```

---

## 4. Frontend Requirements

The frontend must:

- Collect required user inputs.
- Validate rent amount.
- Allow reward preference selection.
- Allow effort tolerance selection.
- Allow existing card selection.
- Render cashback, miles, and mixed strategy results.
- Display service fee.
- Display base miles conversion ratio for miles results.
- Display estimated miles earned.
- Display miles valuation assumption if enabled.
- Show disclaimers.
- Trigger analytics events.
- Route CTA clicks.

The frontend must not:

- Hardcode a miles conversion ratio.
- Use promotional miles ratios in MVP calculations.
- Combine miles and cashback into HKD value unless mile valuation is enabled.

---

## 5. Backend or Calculation Module Requirements

The calculation module must:

- Accept normalized user inputs.
- Accept validated card data.
- Calculate service fee.
- Calculate cashback.
- Calculate miles using `base_spending_per_mile`.
- Exclude invalid cards from calculation.
- Return calculation assumptions.
- Return display-friendly miles ratio.
- Return recommendation metadata.
- Return validation issues where applicable.

---

## 6. Data Contract

### 6.1 Card Payload

```json
{
  "card_id": "card_001",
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
    "promotion_description": "Welcome bonus available. Not included in this estimate.",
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

### 6.2 Calculation Request Payload

```json
{
  "rent_amount_hkd": 12000,
  "reward_preference": "miles",
  "effort_tolerance": "medium",
  "owned_card_ids": ["card_001"],
  "service_fee_rate": 0.015,
  "mile_value_hkd": 0.1
}
```

---

### 6.3 Miles Result Payload

```json
{
  "strategy_type": "miles",
  "card_id": "card_001",
  "card_name": "Example Miles Card",
  "rent_amount_hkd": 12000,
  "eligible_spending_hkd": 12000,
  "base_spending_per_mile": 6,
  "display_miles_ratio": "HK$6 = 1 mile",
  "estimated_miles_earned": 2000,
  "service_fee_hkd": 180,
  "mile_value_enabled": true,
  "mile_value_hkd": 0.1,
  "estimated_miles_value_hkd": 200,
  "net_estimated_value_hkd": 20,
  "promotion_used_in_calculation": false,
  "is_owned_card": true
}
```

---

### 6.4 Cashback Result Payload

```json
{
  "strategy_type": "cashback",
  "card_id": "card_002",
  "card_name": "Example Cashback Card",
  "rent_amount_hkd": 12000,
  "eligible_spending_hkd": 12000,
  "cashback_rate": 0.015,
  "cashback_cap_hkd": 200,
  "estimated_cashback_hkd": 180,
  "service_fee_hkd": 180,
  "net_estimated_value_hkd": 0,
  "is_owned_card": false
}
```

---

### 6.5 Mixed Result Payload

```json
{
  "strategy_type": "mixed",
  "rent_amount_hkd": 12000,
  "service_fee_hkd": 180,
  "cashback_component": {
    "card_id": "card_002",
    "eligible_spending_hkd": 6000,
    "cashback_rate": 0.015,
    "estimated_cashback_hkd": 90
  },
  "miles_component": {
    "card_id": "card_001",
    "eligible_spending_hkd": 6000,
    "base_spending_per_mile": 6,
    "display_miles_ratio": "HK$6 = 1 mile",
    "estimated_miles_earned": 1000
  },
  "mile_value_enabled": false,
  "net_estimated_value_hkd": null
}
```

---

## 7. Validation and Error Handling

### 7.1 Invalid Rent Amount

Return:

```json
{
  "error_code": "INVALID_RENT_AMOUNT",
  "message": "Rent amount must be greater than 0."
}
```

---

### 7.2 Missing Miles Ratio

If a miles card is missing `base_spending_per_mile`, exclude it from calculation and return a validation issue.

```json
{
  "validation_issues": [
    {
      "card_id": "card_001",
      "field": "miles.base_spending_per_mile",
      "issue": "Missing required field for miles calculation."
    }
  ]
}
```

---

### 7.3 Invalid Miles Ratio

If `base_spending_per_mile <= 0`, exclude the card.

```json
{
  "validation_issues": [
    {
      "card_id": "card_001",
      "field": "miles.base_spending_per_mile",
      "issue": "Value must be greater than 0."
    }
  ]
}
```

---

## 8. CMS Requirements

If using a CMS to manage cards:

The CMS must support:

- Card ID.
- Card name.
- Issuer.
- Reward type.
- Cashback rate.
- Cashback cap.
- Base spending per mile.
- Display miles ratio.
- Miles program.
- Rent payment eligibility.
- Promotion description.
- Promotion URL.
- Promotion used in calculation flag.
- Last verified date.
- Source URL.
- Active status.

The CMS should validate miles cards before publishing.

---

## 9. Analytics Integration

The frontend or backend must emit analytics events defined in `08_analytics_tracking_spec.md`.

Important miles properties include:

- `strategy_type`
- `card_id`
- `base_spending_per_mile`
- `estimated_miles_earned`
- `mile_value_enabled`
- `promotion_used_in_calculation`

---

## 10. CTA Routing

CTA behavior should be configurable.

Examples:

| CTA Type | Destination |
| --- | --- |
| `use_existing_card` | Payment app or instructions |
| `view_card_details` | Card detail page |
| `compare_existing_cards` | Result alternative section |
| `download_app` | App store or landing page |
| `save_plan` | Save or share flow |

---

## 11. Testing Requirements

Integration tests should verify:

- Frontend does not hardcode miles ratio.
- Miles result displays `display_miles_ratio`.
- Calculation uses `base_spending_per_mile`.
- Missing miles ratio excludes card.
- Promotional miles data does not affect calculation.
- Cashback calculation remains unchanged.
- Mixed strategy returns separate cashback and miles components.

---

## 12. Security and Privacy

The MVP should avoid collecting unnecessary personally identifiable information.

Existing card selection should not require storing actual card numbers.

Recommended owned-card payload:

```json
{
  "owned_card_ids": ["card_001", "card_002"]
}
```

Do not collect:

- Full card number.
- CVV.
- Bank login credentials.
- Sensitive authentication data.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Engineering / Product | Initial platform integration specification created. |
| 2026-05-16 | 0.2.0 | Engineering / Product | Added base spending-to-mile ratio to integration data contract and result payload. |
