---
doc_id: DOC-009
title: AI Coding Guidelines
version: 0.2.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Owner
  - QA Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# AI Coding Guidelines

## 1. Overview

This document provides coding rules and guardrails for developers and AI coding agents implementing the Rental Rewards Strategy Tool.

The purpose is to prevent inconsistent business logic, incorrect reward calculations, hardcoded assumptions, and unsupported MVP behavior.

---

## 2. General Engineering Principles

AI coding agents and developers must:

1. Follow the documentation in `/docs`.
2. Keep calculation logic separate from UI rendering.
3. Keep card data separate from calculation logic.
4. Validate inputs before calculation.
5. Use clear and testable functions.
6. Avoid hidden defaults for business-critical values.
7. Avoid collecting sensitive payment data.
8. Preserve cashback and miles as separate reward types.
9. Make assumptions visible in returned results.

---

## 3. File and Module Organization

Recommended structure:

```text
/src
  /data
    cards.json
  /logic
    calculateCashback.ts
    calculateMiles.ts
    calculateServiceFee.ts
    calculateRecommendation.ts
    validateCardData.ts
  /types
    card.ts
    calculation.ts
    analytics.ts
  /ui
    components
    pages
  /analytics
    trackEvent.ts
```

If the implementation platform is not TypeScript, preserve the same logical separation.

---

## 4. Miles Calculation Coding Rules

AI coding agents and developers must follow these rules:

- Do not hardcode a universal miles earning rate.
- Always use `base_spending_per_mile` from card data for miles calculations.
- Calculate miles as:

```text
miles_earned = floor(eligible_spending / base_spending_per_mile)
```

- Display the conversion ratio clearly:

```text
HK$6 = 1 mile
```

- Do not calculate promotional miles, welcome bonus miles, or limited-time accelerated miles in MVP.
- Do not mix cashback and miles into one HKD value unless `mile_value_hkd` is configured.
- Cashback calculation is not affected by the miles logic.
- If `base_spending_per_mile` is missing or invalid, exclude the card and log a validation issue.
- Do not silently apply a fallback miles ratio.

---

## 5. Cashback Calculation Coding Rules

Cashback calculation should use:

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

Cashback logic must remain independent from miles logic.

---

## 6. Recommended Type Definitions

### 6.1 Card Type

```ts
type RewardType = 'cashback' | 'miles' | 'mixed';

type Card = {
  card_id: string;
  card_name: string;
  issuer: string;
  reward_type: RewardType;
  currency: 'HKD';
  cashback?: {
    cashback_rate: number;
    cashback_cap_hkd?: number;
    minimum_spending_hkd?: number;
    eligible_for_rent_payment: boolean;
  };
  miles?: {
    base_spending_per_mile: number;
    display_miles_ratio?: string;
    miles_program?: string;
    eligible_for_rent_payment: boolean;
  };
  promotion?: {
    has_promotion: boolean;
    promotion_description?: string;
    promotion_url?: string;
    promotion_used_in_calculation: false;
  };
  metadata: {
    is_active: boolean;
    last_verified: string;
    source_url?: string;
  };
};
```

### 6.2 Miles Result Type

```ts
type MilesResult = {
  strategy_type: 'miles';
  card_id: string;
  card_name: string;
  rent_amount_hkd: number;
  eligible_spending_hkd: number;
  base_spending_per_mile: number;
  display_miles_ratio: string;
  estimated_miles_earned: number;
  service_fee_hkd: number;
  mile_value_enabled: boolean;
  mile_value_hkd?: number;
  estimated_miles_value_hkd?: number;
  net_estimated_value_hkd?: number;
  promotion_used_in_calculation: false;
  is_owned_card: boolean;
};
```

### 6.3 Cashback Result Type

```ts
type CashbackResult = {
  strategy_type: 'cashback';
  card_id: string;
  card_name: string;
  rent_amount_hkd: number;
  eligible_spending_hkd: number;
  cashback_rate: number;
  cashback_cap_hkd?: number;
  estimated_cashback_hkd: number;
  service_fee_hkd: number;
  net_estimated_value_hkd: number;
  is_owned_card: boolean;
};
```

---

## 7. Recommended Functions

### 7.1 Calculate Miles

```ts
function calculateMiles(
  eligibleSpendingHkd: number,
  baseSpendingPerMile: number
): number {
  if (baseSpendingPerMile == null || Number.isNaN(baseSpendingPerMile)) {
    throw new Error('MISSING_MILES_RATIO');
  }

  if (baseSpendingPerMile <= 0) {
    throw new Error('INVALID_MILES_RATIO');
  }

  return Math.floor(eligibleSpendingHkd / baseSpendingPerMile);
}
```

### 7.2 Format Miles Ratio

```ts
function formatMilesRatio(baseSpendingPerMile: number): string {
  if (baseSpendingPerMile == null || baseSpendingPerMile <= 0) {
    throw new Error('INVALID_MILES_RATIO');
  }

  return `HK$${baseSpendingPerMile} = 1 mile`;
}
```

### 7.3 Calculate Cashback

```ts
function calculateCashback(
  eligibleSpendingHkd: number,
  cashbackRate: number,
  cashbackCapHkd?: number
): number {
  const rawCashback = eligibleSpendingHkd * cashbackRate;

  if (cashbackCapHkd != null) {
    return Math.min(rawCashback, cashbackCapHkd);
  }

  return rawCashback;
}
```

### 7.4 Calculate Service Fee

```ts
function calculateServiceFee(
  rentAmountHkd: number,
  serviceFeeRate: number
): number {
  return rentAmountHkd * serviceFeeRate;
}
```

---

## 8. Validation Rules

### 8.1 Miles Card Validation

```ts
function validateMilesCard(card: Card): string[] {
  const issues: string[] = [];

  if (card.reward_type === 'miles' || card.reward_type === 'mixed') {
    if (!card.miles) {
      issues.push('MISSING_MILES_OBJECT');
    } else {
      if (
        card.miles.base_spending_per_mile == null ||
        Number.isNaN(card.miles.base_spending_per_mile)
      ) {
        issues.push('MISSING_MILES_RATIO');
      }

      if (card.miles.base_spending_per_mile <= 0) {
        issues.push('INVALID_MILES_RATIO');
      }

      if (card.miles.eligible_for_rent_payment == null) {
        issues.push('MISSING_MILES_ELIGIBILITY');
      }
    }
  }

  return issues;
}
```

### 8.2 Promotion Validation

```ts
function validatePromotionForMvp(card: Card): string[] {
  const issues: string[] = [];

  if (card.promotion?.promotion_used_in_calculation !== false) {
    issues.push('PROMOTION_USED_IN_CALCULATION_NOT_SUPPORTED_IN_MVP');
  }

  return issues;
}
```

---

## 9. Test Cases

### 9.1 Miles Calculation Test Cases

| Case | Eligible Spending | Base Spending Per Mile | Expected Miles |
| --- | ---: | ---: | --- |
| Standard 6:1 | HK$12,000 | 6 | 2,000 |
| Better ratio 4:1 | HK$12,000 | 4 | 3,000 |
| Higher ratio 8:1 | HK$12,000 | 8 | 1,500 |
| Non-divisible spending | HK$10,000 | 6 | 1,666 |
| Invalid zero ratio | HK$12,000 | 0 | Error: `INVALID_MILES_RATIO` |
| Missing ratio | HK$12,000 | Missing | Error: `MISSING_MILES_RATIO` |

### 9.2 Cashback Calculation Test Cases

| Case | Eligible Spending | Cashback Rate | Cap | Expected Cashback |
| --- | ---: | ---: | ---: | ---: |
| No cap | HK$12,000 | 1.5% | None | HK$180 |
| With cap | HK$12,000 | 2% | HK$150 | HK$150 |
| Zero cashback | HK$12,000 | 0% | None | HK$0 |

### 9.3 Promotion Exclusion Test Cases

| Case | Base Ratio | Promotion | Expected Behavior |
| --- | ---: | --- | --- |
| Base only | 6 | None | Use 6:1 |
| Welcome offer | 6 | Extra 10,000 miles | Ignore welcome offer in calculation |
| Promo ratio | 6 | First 3 months HK$3 = 1 mile | Ignore promo ratio in calculation |
| Promotion flag true | 6 | `promotion_used_in_calculation = true` | Validation issue |

---

## 10. AI Prompting Rules for Coding Agents

When asking an AI coding agent to implement features, include:

```text
Use the docs in /docs as source of truth.
For miles, always use card.miles.base_spending_per_mile.
Do not hardcode a universal miles ratio.
Do not include promotional miles or welcome offer miles in MVP calculation.
Cashback logic is separate and unchanged.
Return calculation assumptions in the result payload.
```

---

## 11. Anti-Patterns to Avoid

Do not implement:

```ts
const milesEarned = rentAmount / 6;
```

Reason:

This hardcodes a universal miles ratio and fails for cards with 5:1, 4:1, or other ratios.

Do not implement:

```ts
const totalValue = cashback + milesEarned;
```

Reason:

Cashback is HKD value while miles are reward units. They cannot be added directly.

Do not implement:

```ts
const milesEarned = baseMiles + welcomeBonusMiles;
```

Reason:

Welcome-offer miles are excluded from MVP calculations.

---

## 12. Pull Request Checklist

Before merging code, confirm:

- Miles calculation uses `base_spending_per_mile`.
- No universal miles ratio is hardcoded.
- Miles ratio is displayed in the result UI.
- Missing or invalid miles ratio is handled.
- Promotional miles and welcome bonuses are excluded from calculation.
- Cashback calculation remains unchanged.
- Mixed strategy keeps cashback and miles separate.
- Service fee is shown.
- Calculation assumptions are returned.
- Relevant analytics events are emitted.
- Tests cover 4:1, 5:1, 6:1, and invalid miles ratio cases.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Engineering / Product | Initial AI coding guidelines created. |
| 2026-05-16 | 0.2.0 | Engineering / Product | Added AI coding rules and test cases for ratio-based miles calculation. |
