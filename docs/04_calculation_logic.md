---
doc_id: DOC-004
title: Calculation Logic
version: 0.2.0
status: Draft
owner: Product Owner
reviewers:
  - Engineering Lead
  - QA Lead
  - Product Analytics Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Calculation Logic

## 1. Overview

This document defines the reward calculation logic for the Rental Rewards Strategy Tool.

It covers:

- Input normalization.
- Eligible spending.
- Service fee.
- Cashback calculation.
- Miles calculation.
- Mixed reward calculation.
- Recommendation ranking.
- Rounding rules.
- MVP exclusions.

The most important miles requirement is that miles must always be calculated using each card’s base spending-to-mile conversion ratio.

---

## 2. Core Definitions

| Term | Definition |
| --- | --- |
| Rent amount | User-entered monthly rent amount in HKD |
| Eligible spending | Portion of rent amount eligible for card rewards |
| Service fee | Fee charged for paying rent by card |
| Cashback rate | Percentage of eligible spending returned as cashback |
| Cashback cap | Maximum cashback amount, if applicable |
| Base spending-to-mile conversion ratio | HKD eligible spending required to earn 1 mile |
| `base_spending_per_mile` | Numeric value representing HKD spending required for 1 mile |
| Estimated miles earned | Calculated number of miles using card-specific base ratio |
| Mile value assumption | Optional HKD value assigned to each mile |
| Estimated miles value | Miles converted into HKD using a mile value assumption |
| Net estimated value | Estimated reward value minus service fee |

---

## 3. Input Normalization

### 3.1 Rent Amount

The rent amount must be:

- Numeric.
- Greater than 0.
- Treated as HKD.
- Rounded to two decimal places for currency display.

For reward calculations, use the numeric value before display formatting.

---

### 3.2 Card Data

Each card used in calculation must have the required fields for its reward type.

Cashback card requires:

- `cashback_rate`

Miles card requires:

- `base_spending_per_mile`

Mixed card requires the relevant fields for each supported reward component.

---

## 4. Eligible Spending

For MVP, the default assumption is:

```text
eligible_spending = rent_amount
```

If a card or platform-specific eligibility rule exists, apply:

```text
eligible_spending = min(rent_amount, eligible_spending_cap)
```

or another configured eligibility rule.

If a card is not eligible for rent payment rewards, exclude it from reward calculation.

---

## 5. Service Fee Calculation

Service fee may be calculated as a percentage of rent amount.

Formula:

```text
service_fee = rent_amount * service_fee_rate
```

Example:

```text
rent_amount = HK$12,000
service_fee_rate = 1.5%

service_fee = 12,000 * 0.015
service_fee = HK$180
```

If the platform uses a fixed fee or a mixed fee model, the fee model should be configured separately.

---

## 6. Cashback Calculation Logic

### 6.1 Standard Cashback Formula

```text
cashback_earned = eligible_spending * cashback_rate
```

Example:

```text
eligible_spending = HK$12,000
cashback_rate = 1.5%

cashback_earned = 12,000 * 0.015
cashback_earned = HK$180
```

---

### 6.2 Cashback Cap

If a cashback cap applies:

```text
cashback_earned = min(eligible_spending * cashback_rate, cashback_cap_hkd)
```

Example:

```text
eligible_spending = HK$12,000
cashback_rate = 2%
cashback_cap_hkd = HK$150

raw_cashback = 12,000 * 0.02
raw_cashback = HK$240

cashback_earned = min(240, 150)
cashback_earned = HK$150
```

---

### 6.3 Net Cashback Value

```text
net_cashback_value = cashback_earned - service_fee
```

Example:

```text
cashback_earned = HK$180
service_fee = HK$180

net_cashback_value = HK$0
```

Cashback logic is independent from miles logic.

---

## 7. Miles Calculation Logic

### 7.1 Overview

Miles rewards must be calculated using each card’s base spending-to-mile conversion ratio.

The product must not assume a universal miles earning rate.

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

Different cards may use different base ratios, such as:

- HK$6 = 1 mile.
- HK$5 = 1 mile.
- HK$4 = 1 mile.

---

### 7.2 Required Card Field

Each miles card must include:

```text
base_spending_per_mile
```

Example:

```json
{
  "card_id": "card_001",
  "card_name": "Example Miles Card",
  "reward_type": "miles",
  "base_spending_per_mile": 6
}
```

---

### 7.3 Formula

```text
miles_earned = floor(eligible_spending / base_spending_per_mile)
```

---

### 7.4 Rounding

Default MVP rounding rule:

```text
miles_earned = floor(eligible_spending / base_spending_per_mile)
```

Reason:

Issuers generally do not award fractional miles.

If a specific issuer uses a different rounding rule, that should be handled as a future rule expansion, not MVP.

---

### 7.5 Example

```text
Rent amount: HK$12,000
Eligible spending: HK$12,000
Base spending per mile: HK$6

Miles earned = floor(12,000 / 6)
Miles earned = 2,000 miles
```

---

### 7.6 Non-Divisible Example

```text
Rent amount: HK$10,000
Eligible spending: HK$10,000
Base spending per mile: HK$6

Miles earned = floor(10,000 / 6)
Miles earned = 1,666 miles
```

---

### 7.7 Estimated Miles Value

If the system uses a mile valuation assumption:

```text
estimated_miles_value = miles_earned * mile_value_hkd
```

Example:

```text
miles_earned = 2,000
mile_value_hkd = HK$0.10

estimated_miles_value = 2,000 * 0.10
estimated_miles_value = HK$200
```

---

### 7.8 Net Estimated Miles Value

If miles valuation is enabled:

```text
net_estimated_miles_value = estimated_miles_value - service_fee
```

Example:

```text
estimated_miles_value = HK$200
service_fee = HK$180

net_estimated_miles_value = HK$20
```

If mile valuation is disabled, the system should show:

```text
Estimated miles earned: 2,000 miles
Service fee: HK$180
```

But should not show a net HKD value for miles.

---

### 7.9 MVP Miles Exclusions

The MVP does not calculate miles using:

- Promotional conversion ratio.
- Welcome-offer conversion ratio.
- Limited-time accelerated ratio.
- Bonus miles campaign.
- Tiered miles rule.
- Merchant-category-specific miles multiplier.
- Issuer-specific rounding exceptions.

Promotion and welcome-offer information may be displayed as content, but it must not be used in MVP reward calculations.

---

## 8. Mixed Cashback and Miles Logic

For mixed cashback and miles recommendations, cashback and miles must be calculated separately.

---

### 8.1 Cashback Portion

```text
cashback_earned = cashback_eligible_spending * cashback_rate
```

If a cashback cap applies:

```text
cashback_earned = min(cashback_eligible_spending * cashback_rate, cashback_cap_hkd)
```

---

### 8.2 Miles Portion

```text
miles_earned = floor(miles_eligible_spending / base_spending_per_mile)
```

---

### 8.3 Combined Value

The result should not combine cashback and miles into one number unless a miles valuation assumption is explicitly enabled.

If miles valuation is enabled:

```text
total_estimated_reward_value = cashback_earned + estimated_miles_value
```

```text
net_total_estimated_value = total_estimated_reward_value - service_fee
```

If miles valuation is disabled, display cashback and miles separately.

---

## 9. Recommendation Ranking Logic

The recommendation engine should consider:

- User reward preference.
- Net estimated value.
- Existing card ownership.
- Effort tolerance.
- Missing-card status.
- Reward type.
- Calculation confidence.
- Data completeness.

---

### 9.1 Ranking When User Prefers Cashback

Prioritize:

1. Existing cashback card with positive or highest net cashback value.
2. Missing cashback card with materially better net cashback value.
3. Balanced option if cashback value is weak.
4. Miles alternative if clearly useful and explained.

---

### 9.2 Ranking When User Prefers Miles

Prioritize:

1. Existing miles card with strong estimated miles earned.
2. Missing miles card with materially better base conversion ratio or outcome.
3. Balanced option if appropriate.
4. Cashback alternative if miles outcome appears weak or service fee is high.

Miles ranking should consider:

- Estimated miles earned.
- Base spending-to-mile conversion ratio.
- User preference.
- Existing card ownership.
- Service fee.
- Miles valuation, if enabled.

---

### 9.3 Ranking When User Is Balanced or Not Sure

Prioritize:

1. Highest net estimated value if all rewards can be valued.
2. Highest clarity and lowest effort option.
3. Existing-card option if value difference is small.
4. Show cashback and miles alternatives side by side.

If miles valuation is not enabled, do not claim that miles are financially better than cashback in HKD terms.

---

## 10. Data Validation Rules

### 10.1 Cashback Card Validation

If `reward_type` is `cashback` or `mixed`, then:

- `cashback_rate` must exist.
- `cashback_rate` must be greater than or equal to 0.
- `cashback_cap_hkd`, if present, must be greater than or equal to 0.

---

### 10.2 Miles Card Validation

If `reward_type` is `miles` or `mixed`, then:

- `base_spending_per_mile` must exist.
- `base_spending_per_mile` must be greater than 0.
- `base_spending_per_mile` must represent HKD spending required to earn 1 mile.
- Promotional or welcome-offer miles ratios must not be stored in this field.

---

### 10.3 Invalid Card Handling

If required calculation fields are missing, the card should be excluded from calculation.

The system should log a data validation issue.

Do not silently use a fallback universal miles rate.

---

## 11. Formatting Rules

### 11.1 Currency

Display HKD currency as:

```text
HK$12,000
```

Use two decimal places only when needed.

---

### 11.2 Percentages

Display cashback rate as:

```text
1.5%
```

---

### 11.3 Miles Ratio

Display miles ratio as:

```text
HK$6 = 1 mile
```

Optional shorthand:

```text
6:1
```

---

### 11.4 Miles Earned

Display miles as whole numbers:

```text
2,000 miles
```

---

## 12. Test Cases

### 12.1 Cashback Test Cases

| Case | Eligible Spending | Cashback Rate | Cap | Service Fee | Expected Cashback | Expected Net |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| No cap | HK$12,000 | 1.5% | None | HK$180 | HK$180 | HK$0 |
| With cap | HK$12,000 | 2% | HK$150 | HK$180 | HK$150 | -HK$30 |
| Zero cashback | HK$12,000 | 0% | None | HK$180 | HK$0 | -HK$180 |

---

### 12.2 Miles Test Cases

| Case | Eligible Spending | Base Spending Per Mile | Expected Miles |
| --- | ---: | ---: | ---: |
| Standard 6:1 | HK$12,000 | 6 | 2,000 |
| Better ratio 4:1 | HK$12,000 | 4 | 3,000 |
| Higher ratio 8:1 | HK$12,000 | 8 | 1,500 |
| Non-divisible spending | HK$10,000 | 6 | 1,666 |
| Invalid zero ratio | HK$12,000 | 0 | Exclude card and log validation issue |
| Missing ratio | HK$12,000 | Missing | Exclude card and log validation issue |

---

### 12.3 Miles Valuation Test Cases

| Case | Miles Earned | Mile Value | Service Fee | Expected Estimated Miles Value | Expected Net |
| --- | ---: | ---: | ---: | ---: | ---: |
| Positive net | 2,000 | HK$0.10 | HK$180 | HK$200 | HK$20 |
| Break-even | 1,800 | HK$0.10 | HK$180 | HK$180 | HK$0 |
| Negative net | 1,000 | HK$0.10 | HK$180 | HK$100 | -HK$80 |

---

## 13. Pseudocode

```text
function calculateMiles(eligibleSpending, baseSpendingPerMile):
    if baseSpendingPerMile is missing:
        return validation_error

    if baseSpendingPerMile <= 0:
        return validation_error

    return floor(eligibleSpending / baseSpendingPerMile)
```

```text
function calculateCashback(eligibleSpending, cashbackRate, cashbackCap):
    rawCashback = eligibleSpending * cashbackRate

    if cashbackCap exists:
        return min(rawCashback, cashbackCap)

    return rawCashback
```

```text
function calculateMilesValue(milesEarned, mileValueHkd):
    if mileValueHkd is missing:
        return not_applicable

    return milesEarned * mileValueHkd
```

---

## 14. MVP Exclusions

The MVP excludes:

- Promotional miles conversion ratios.
- Welcome-offer miles conversion ratios.
- Limited-time accelerated miles earning.
- Complex tiered miles rules.
- Bonus miles campaign calculations.
- Issuer-specific rounding exceptions.
- Real-time issuer reward eligibility validation.
- Dynamic miles valuation by route or loyalty program.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial calculation logic created. |
| 2026-05-16 | 0.2.0 | Product / Engineering | Added ratio-based miles calculation logic and MVP exclusions for promotional miles ratios. |
