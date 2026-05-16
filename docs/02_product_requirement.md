---
doc_id: DOC-002
title: Product Requirements
version: 0.2.0
status: Draft
owner: Product Owner
reviewers:
  - Product Lead
  - Engineering Lead
  - UX Lead
  - QA Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Product Requirements

## 1. Overview

The Rental Rewards Strategy Tool helps users evaluate credit card reward strategies for rent payment.

The product collects user inputs, applies reward calculation logic, and returns a practical recommendation based on cashback, miles, or mixed reward strategies.

The MVP must support card-specific base miles conversion ratios.

---

## 2. Objectives

The product should:

1. Collect enough user information to calculate an estimated reward outcome.
2. Compare cashback, miles, and mixed strategies.
3. Show service fee impact clearly.
4. Recommend practical next steps.
5. Support existing-card and missing-card scenarios.
6. Use card-specific base spending-to-mile conversion ratios for miles calculations.
7. Avoid promotional or welcome-offer miles calculations in MVP.
8. Provide transparent assumptions and disclaimers.

---

## 3. User Inputs

### 3.1 Required Inputs

| Input | Type | Required | Description |
| --- | --- | ---: | --- |
| Rent amount | Number | Yes | Monthly rent amount in HKD |
| Reward preference | Enum | Yes | User preference: cashback, miles, balanced, not sure |
| Effort tolerance | Enum | Yes | User willingness to apply for new card or manage complexity |
| Existing card ownership | Selection | Yes | Cards user already owns, or none |

---

### 3.2 Optional Inputs

| Input | Type | Required | Description |
| --- | --- | ---: | --- |
| Estimated mile value | Number | No | HKD value assumption per mile, if enabled |
| Payment frequency | Enum | No | Monthly by default |
| Card application willingness | Boolean | No | May be derived from effort tolerance |
| Preferred miles program | String | No | Optional future enhancement |
| Promotion interest | Boolean | No | Optional future enhancement |

---

## 4. Reward Types

The MVP supports the following reward types:

1. Cashback.
2. Miles.
3. Mixed cashback and miles strategy.

---

## 5. Cashback Requirements

### 5.1 Cashback Calculation

Cashback calculation must use:

- Eligible spending.
- Cashback rate.
- Cashback cap, if applicable.
- Service fee.

Formula:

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

### 5.2 Cashback Result Display

Cashback result cards must show:

- Card name.
- Rent amount.
- Eligible spending amount.
- Cashback rate.
- Cashback cap, if applicable.
- Estimated cashback earned.
- Service fee.
- Net estimated gain or cost.
- CTA.

Cashback logic is not affected by miles conversion ratio requirements.

---

## 6. Miles Requirements

### 6.1 Base Miles Conversion Ratio

For all miles reward calculations, the product must use the card’s base spending-to-mile conversion ratio.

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

The system must not use a fixed default miles earning rate across all cards.

Different cards may have different base conversion ratios, such as:

- HK$6 = 1 mile.
- HK$5 = 1 mile.
- HK$4 = 1 mile.

---

### 6.2 Supported MVP Miles Logic

The MVP supports:

- Card-specific base spending-to-mile conversion ratio.
- Basic miles earned calculation.
- Display of miles earned.
- Display of conversion ratio used.
- Optional estimated HKD value of miles if a mile valuation assumption is configured.

The MVP does not support:

- Promotional miles earning ratio.
- Welcome-offer miles earning ratio.
- Time-limited accelerated miles earning.
- Complex tiered miles earning.
- Bonus miles campaigns.
- Merchant-category-specific miles multipliers.

---

### 6.3 Miles Calculation Formula

```text
miles_earned = floor(eligible_spending / base_spending_per_mile)
```

Example:

```text
eligible_spending = HK$12,000
base_spending_per_mile = HK$6

miles_earned = floor(12,000 / 6)
miles_earned = 2,000 miles
```

---

### 6.4 Miles Result Display

Miles result cards must show:

- Card name.
- Rent amount.
- Eligible spending amount.
- Base spending-to-mile conversion ratio.
- Estimated miles earned.
- Service fee.
- Estimated miles value, if mile valuation is enabled.
- Net estimated value, if mile valuation is enabled.
- CTA.

Example UI copy:

```text
Using this card, every HK$6 eligible spending earns 1 mile.
For HK$12,000 rent, you may earn approximately 2,000 miles.
```

---

### 6.5 Miles Valuation

Miles should be shown first as miles earned.

The product may optionally show estimated miles value if a mile valuation assumption is configured.

Formula:

```text
estimated_miles_value = miles_earned * mile_value_hkd
```

If miles valuation is enabled, the system must show the assumption used.

Example:

```text
Assumption: 1 mile = HK$0.10
```

If miles valuation is not enabled, the system must not show net HKD miles value.

---

## 7. Mixed Strategy Requirements

A mixed cashback and miles strategy may be shown when it is useful to compare or combine reward approaches.

Cashback and miles must be calculated separately.

Cashback portion:

```text
cashback_earned = cashback_eligible_spending * cashback_rate
```

Miles portion:

```text
miles_earned = floor(miles_eligible_spending / base_spending_per_mile)
```

The result should not combine cashback and miles into one HKD value unless a miles valuation assumption is explicitly enabled.

Mixed strategy result cards must show:

- Cashback card and cashback outcome.
- Miles card and miles outcome.
- Base miles conversion ratio for the miles card.
- Service fee.
- Total estimated HKD value only if miles valuation is enabled.
- CTA.

---

## 8. Recommendation Requirements

The system should recommend a strategy based on:

- Net estimated value.
- Reward preference.
- Existing card ownership.
- Effort tolerance.
- Missing-card availability.
- Clarity of next action.

---

### 8.1 Recommendation Priority

The recommendation engine should avoid recommending a strategy that contradicts the user’s stated preference unless the value difference is material and clearly explained.

Example:

```text
You selected miles, but this cashback option appears to provide higher estimated value after service fee.
```

---

### 8.2 Existing Card Handling

If the user already owns a suitable card, the tool should prioritize practical usage.

Example CTA:

```text
Use this card for your next rent payment
```

---

### 8.3 Missing Card Handling

If the best strategy requires a card the user does not own, the result should clearly state that.

Example CTA:

```text
View card details
```

or:

```text
Compare with cards you already own
```

---

## 9. Result Page Requirements

The result page must include:

- Recommended strategy.
- Calculation breakdown.
- Reward assumptions.
- Service fee.
- User’s selected preference.
- Alternative strategy options.
- CTA.
- Disclaimer.

---

## 10. Content and Disclaimer Requirements

The product must use estimate-based language.

Recommended wording:

```text
Estimated reward
```

```text
May earn
```

```text
Based on current assumptions
```

```text
Subject to card issuer terms
```

For miles specifically:

```text
This estimate uses the card’s base miles conversion ratio only. Promotional miles offers, welcome bonuses, and limited-time accelerated miles offers are not included.
```

---

## 11. Data Requirements

Cards must include enough data to support the reward calculation.

For cashback cards:

- Cashback rate.
- Cashback cap, if applicable.
- Eligibility flag.

For miles cards:

- `base_spending_per_mile`.
- Display miles ratio.
- Miles program, if applicable.
- Eligibility flag.

For mixed cards:

- Cashback fields where applicable.
- Miles fields where applicable.

---

## 12. Acceptance Criteria

### 12.1 Cashback Acceptance Criteria

- Given rent amount and cashback card data, the system calculates estimated cashback.
- If cashback cap exists, the system applies the cap.
- The system subtracts service fee from cashback value.
- The result displays estimated cashback and service fee.

---

### 12.2 Miles Acceptance Criteria

- Given a miles card with `base_spending_per_mile`, the system calculates miles using that field.
- The system does not use a universal miles rate.
- The system displays the conversion ratio used.
- The system rounds miles down using `floor()`.
- The system excludes promotional and welcome-offer miles ratios from calculation.
- If mile valuation is enabled, the system displays the valuation assumption.
- If mile valuation is disabled, the system does not show net HKD miles value.

---

### 12.3 Mixed Strategy Acceptance Criteria

- The system calculates cashback and miles separately.
- The system displays the miles card’s base spending-to-mile conversion ratio.
- The system only combines value into HKD if mile valuation is enabled.
- The system shows a clear CTA.

---

## 13. Out of Scope for MVP

The following are out of scope:

- Payment execution.
- User account login.
- Real-time bank API integration.
- Real-time issuer reward validation.
- Card approval prediction.
- Personalized financial advice.
- Promotional miles conversion ratio calculation.
- Welcome-offer miles conversion ratio calculation.
- Limited-time accelerated miles calculation.
- Bonus miles campaign calculation.
- Complex tiered miles earning.
- Full issuer-specific rounding exceptions.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial product requirements created. |
| 2026-05-16 | 0.2.0 | Product / Engineering | Added base spending-to-mile conversion ratio requirements for miles calculation and display. |
