---
doc_id: DOC-006
title: Content and CTA Specification
version: 0.2.0
status: Draft
owner: Content Lead
reviewers:
  - Product Owner
  - UX Lead
  - Legal Reviewer
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Content and CTA Specification

## 1. Overview

This document defines content rules, microcopy, CTA patterns, disclaimers, and messaging guidelines for the Rental Rewards Strategy Tool.

The content must make reward assumptions clear, especially the difference between cashback and miles.

For miles, content must explain the base spending-to-mile conversion ratio.

---

## 2. Content Principles

### 2.1 Be Transparent

Always explain key assumptions.

Examples:

- Rent amount.
- Service fee.
- Cashback rate.
- Cashback cap.
- Base miles ratio.
- Miles valuation assumption, if used.

---

### 2.2 Avoid Overclaiming

Use estimate-based language.

Use:

```text
Estimated
```

```text
May earn
```

```text
Based on current assumptions
```

Avoid:

```text
Guaranteed
```

```text
Definitely earn
```

```text
Best for everyone
```

---

### 2.3 Separate Cashback and Miles

Do not describe miles as cashback.

Do not describe cashback as miles.

If miles are converted into estimated HKD value, show the valuation assumption.

---

### 2.4 Keep Next Actions Clear

Every result should guide the user to one next action.

---

## 3. Global Terminology

### 3.1 Preferred Terms

| Concept | Preferred Term |
| --- | --- |
| HKD spending needed for 1 mile | Base spending-to-mile conversion ratio |
| Human-readable miles ratio | Base miles ratio |
| Miles output | Estimated miles earned |
| HKD value assigned to miles | Estimated miles value |
| Fee | Service fee |
| Overall result | Recommended strategy |
| Call to action | CTA |

---

### 3.2 Avoided Terms

| Avoid | Use Instead |
| --- | --- |
| Miles cashback | Miles reward |
| Cashback miles | Separate cashback and miles |
| Miles percentage | Base miles ratio |
| Universal miles rate | Card-specific base miles ratio |
| Guaranteed reward | Estimated reward |
| Best card | Recommended option based on your inputs |

---

## 4. Landing Page Copy

### 4.1 Headline

```text
Find your best rent payment reward strategy
```

### 4.2 Subheadline

```text
Compare cashback and miles options based on your rent amount, cards, and reward preference.
```

### 4.3 Primary CTA

```text
Start calculation
```

---

## 5. Input Screen Copy

### 5.1 Rent Amount

Question:

```text
How much rent do you pay each month?
```

Helper text:

```text
We’ll use this to estimate your rewards and service fee impact.
```

---

### 5.2 Reward Preference

Question:

```text
What kind of reward do you prefer?
```

Options:

```text
Cashback
Miles
Balanced
Not sure
```

Helper text:

```text
Cashback is estimated in HKD. Miles are estimated using each card’s base miles conversion ratio.
```

---

### 5.3 Effort Tolerance

Question:

```text
How much effort are you willing to take?
```

Options:

```text
Use cards I already have
I may apply if the benefit is clear
Show me the best overall strategy
```

---

### 5.4 Existing Cards

Question:

```text
Which of these cards do you already have?
```

Empty option:

```text
I don’t have any of these cards
```

---

## 6. Result Summary Copy

### 6.1 Positive Net Cashback

```text
This cashback strategy may offset the service fee and provide an estimated net gain.
```

### 6.2 Break-Even Cashback

```text
This cashback strategy may roughly offset the service fee.
```

### 6.3 Negative Net Cashback

```text
This cashback strategy may not fully offset the service fee.
```

### 6.4 Miles Strategy

```text
This miles strategy may be suitable if you value air miles and are comfortable comparing miles value against the service fee.
```

### 6.5 Existing Card Strategy

```text
Because you already have this card, this may be a lower-effort option.
```

### 6.6 Missing Card Strategy

```text
This strategy uses a card you did not select as owned.
```

---

## 7. Miles Reward Explanation Copy

Use clear spending-to-mile language.

Recommended wording:

```text
This card earns 1 mile for every HK$6 eligible spending.
```

Alternative wording:

```text
Base miles ratio: HK$6 = 1 mile.
```

Example result wording:

```text
For HK$12,000 rent, this card may earn approximately 2,000 miles based on its base miles conversion ratio.
```

Avoid vague wording:

```text
Good miles rate.
```

```text
High miles return.
```

```text
Best miles card.
```

---

## 8. Calculation Breakdown Copy

### 8.1 Cashback Breakdown

```text
Rent amount: HK$12,000
Eligible spending: HK$12,000
Cashback rate: 1.5%
Estimated cashback: HK$180
Service fee: HK$180
Net estimated value: HK$0
```

---

### 8.2 Miles Breakdown

```text
Rent amount: HK$12,000
Eligible spending: HK$12,000
Base miles ratio: HK$6 = 1 mile
Estimated miles earned: 2,000 miles
Service fee: HK$180
```

If mile valuation is enabled:

```text
Estimated miles value: HK$200
Miles valuation assumption: 1 mile = HK$0.10
Net estimated value: HK$20
```

---

## 9. Tooltip Copy

### 9.1 Service Fee Tooltip

```text
Service fee is the estimated fee charged for paying rent by card. It is subtracted from cashback value and shown alongside miles estimates.
```

### 9.2 Cashback Rate Tooltip

```text
Cashback rate is the percentage of eligible spending returned as cashback.
```

### 9.3 Cashback Cap Tooltip

```text
Cashback cap is the maximum cashback amount you may earn for the relevant period or transaction.
```

### 9.4 Base Miles Ratio Tooltip

```text
Base miles ratio means how much eligible spending is required to earn 1 mile. For example, HK$6 = 1 mile means HK$12,000 eligible spending earns about 2,000 miles.
```

### 9.5 Estimated Miles Value Tooltip

```text
Estimated miles value converts miles into HKD using an assumption. Actual value depends on how you redeem your miles.
```

### 9.6 Promotion Exclusion Tooltip

```text
This estimate uses the card’s base miles conversion ratio only. Promotional miles offers, welcome bonuses, and limited-time accelerated miles offers are not included.
```

---

## 10. CTA Copy

### 10.1 Primary CTA Options

| Scenario | CTA |
| --- | --- |
| Existing card recommended | Use this card |
| Missing card recommended | View card details |
| Cashback result | View cashback card details |
| Miles result | View miles card details |
| Mixed result | Use this strategy |
| App download flow | Download app |
| Save flow | Save this plan |
| Compare flow | Compare alternatives |

---

### 10.2 Secondary CTA Options

```text
Compare with my existing cards
```

```text
See cashback alternative
```

```text
See miles alternative
```

```text
Adjust rent amount
```

```text
Start over
```

---

## 11. Disclaimer Copy

### 11.1 General Disclaimer

```text
Estimates are based on available card data and assumptions. Actual rewards, fees, eligibility, and card terms may vary. Please review the official card issuer and payment platform terms before making a transaction or applying for a card.
```

### 11.2 Miles MVP Limitation Disclaimer

```text
This estimate uses the card’s base miles conversion ratio only. Promotional miles offers, welcome bonuses, and limited-time accelerated miles offers are not included.
```

### 11.3 Miles Valuation Disclaimer

```text
Estimated miles value is based on an assumed value per mile. Actual value depends on the miles program, redemption option, availability, taxes, fees, and your personal travel plans.
```

### 11.4 Not Financial Advice Disclaimer

```text
This tool provides estimates only and does not provide financial advice. It does not guarantee card approval, reward eligibility, or final reward amount.
```

---

## 12. Error Copy

### 12.1 Invalid Rent Amount

```text
Please enter a valid rent amount greater than HK$0.
```

### 12.2 No Suitable Strategy

```text
We could not find a suitable card strategy based on your selections.
```

### 12.3 Missing Miles Data

```text
This card is missing miles calculation data, so it is excluded from the estimate.
```

### 12.4 Data Unavailable

```text
Some card data is currently unavailable. Please try again later or compare other options.
```

---

## 13. Promotion Copy Rules

Promotion content may be displayed if available, but MVP calculations must not use promotional miles ratios.

When showing a promotion that is not included in the calculation, include:

```text
Not included in this estimate.
```

Example:

```text
Welcome bonus available. Not included in this estimate.
```

---

## 14. Tone and Style

The tone should be:

- Clear.
- Practical.
- Neutral.
- Helpful.
- Non-promissory.

Avoid:

- Hype.
- Guarantees.
- Financial advice.
- Overly technical wording without explanation.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Content / UX | Initial content and CTA specification created. |
| 2026-05-16 | 0.2.0 | Product / Content | Added miles conversion ratio copy, tooltip, and MVP limitation wording. |
