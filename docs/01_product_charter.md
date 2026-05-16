---
doc_id: DOC-001
title: Project Charter
version: 0.2.0
status: Draft
owner: Product Owner
reviewers:
  - Product Lead
  - Engineering Lead
  - UX Lead
approvers:
  - Product Owner
last_updated: 2026-05-16
---

# Project Charter

## 1. Product Name

Rental Rewards Strategy Tool

---

## 2. Product Summary

Rental Rewards Strategy Tool helps users evaluate whether paying rent by credit card is worthwhile and, if so, which credit card strategy offers the best estimated reward outcome.

The product compares cashback, miles, and mixed reward strategies based on:

- Monthly rent amount.
- Card reward mechanics.
- Service fee.
- User reward preference.
- Existing card ownership.
- Effort tolerance.
- Card eligibility and promotion data where available.

The tool is designed to provide a practical recommendation, not merely a raw calculation.

---

## 3. Problem Statement

Rent is one of the largest recurring monthly expenses for many users. If rent can be paid by credit card, it may generate meaningful rewards such as cashback or air miles.

However, users face several problems:

1. Credit card reward rules are difficult to compare.
2. Service fees can reduce or eliminate reward value.
3. Cashback and miles are not directly comparable unless a miles valuation assumption is used.
4. Different miles cards use different spending-to-mile conversion ratios.
5. Promotions and welcome offers may be attractive but are complex and frequently changing.
6. Users may not know whether their existing cards are good enough.
7. Users may not know whether applying for a new card is worth the effort.

The product addresses these problems by presenting a structured, transparent recommendation based on clear assumptions.

---

## 4. Target Users

Primary users:

- Renters who can pay rent through a rent payment platform.
- Credit card users who want to maximize rewards.
- Users comparing cashback versus air miles.
- Users deciding whether to use an existing card or apply for a new card.

Secondary users:

- Performance marketing teams.
- Card partnership teams.
- Content and SEO teams.
- Product teams operating rent payment or financial comparison platforms.

---

## 5. Product Goals

The product aims to:

1. Help users identify whether paying rent by card is financially worthwhile.
2. Recommend a clear card strategy based on reward preference and effort tolerance.
3. Compare cashback and miles strategies transparently.
4. Show service fee impact clearly.
5. Support card-specific base miles conversion ratios.
6. Avoid misleading users with unsupported promotional or welcome-offer calculations.
7. Drive users toward a practical next action.
8. Create a reusable calculation and recommendation framework.

---

## 6. Product Principles

### 6.1 Transparency

Every recommendation should show the assumptions behind the result.

Examples:

- Rent amount.
- Service fee.
- Cashback rate.
- Cashback cap.
- Base miles conversion ratio.
- Estimated miles earned.
- Miles valuation assumption, if used.

---

### 6.2 Practicality

The product should recommend what the user can realistically do next.

Examples:

- Use an existing card.
- Compare another reward type.
- View card details.
- Apply for a missing card.
- Download the rent payment app.
- Save the strategy.

---

### 6.3 Separation of Reward Types

Cashback and miles are different reward types and should be calculated separately.

Cashback is calculated in HKD value.

Miles are calculated as miles earned using a spending-to-mile conversion ratio.

Miles should only be converted into an estimated HKD value if a miles valuation assumption is explicitly configured and shown.

---

### 6.4 Fee Awareness

The service fee must always be visible in result views.

A reward strategy should not be presented as beneficial unless the service fee impact is considered.

---

### 6.5 No False Precision

The product should avoid overclaiming certainty.

Use wording such as:

- Estimated reward.
- May earn.
- Based on current assumptions.
- Subject to card issuer terms.
- Excluding promotional miles offers in MVP.

Avoid wording such as:

- Guaranteed reward.
- Definitely earn.
- Best card for everyone.

---

### 6.6 Miles Calculation Transparency

When showing miles rewards, the product must clearly show the spending-to-miles conversion ratio used for the calculation.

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

Different cards may have different base conversion ratios, such as:

- HK$6 = 1 mile.
- HK$5 = 1 mile.
- HK$4 = 1 mile.

The product must not assume a universal miles earning rate.

For MVP, only the card’s base miles conversion ratio is supported. Promotional miles ratios, welcome-offer ratios, and limited-time accelerated miles earning are excluded from calculation.

---

## 7. MVP Scope

### 7.1 MVP Includes

The MVP includes:

- Rent amount input.
- Reward preference selection.
- Effort tolerance selection.
- Existing card selection.
- Service fee calculation.
- Cashback reward calculation.
- Base spending-to-miles conversion ratio for miles cards.
- Miles calculation using card-specific base conversion ratios.
- Display of the miles conversion ratio used in each miles result.
- Mixed cashback and miles recommendation where applicable.
- Result cards with clear assumptions.
- Missing-card recommendation handling.
- Basic CTA logic.
- Basic card and promotion data model.
- Basic analytics tracking.
- AI coding guidelines for implementation consistency.

---

### 7.2 MVP Excludes

The MVP excludes:

- Payment execution.
- User login and account management.
- Real-time card issuer API integration.
- Real-time reward eligibility verification.
- Guaranteed card approval.
- Personalized financial advice.
- Automated card application.
- Full backend admin panel unless required by implementation.
- Promotional miles conversion ratios.
- Welcome-offer miles conversion ratios.
- Limited-time accelerated miles earning.
- Complex tiered miles earning rules.
- Bonus miles campaign calculation.

---

## 8. Non-Goals

The product is not intended to:

- Guarantee final reward amount.
- Replace official card issuer terms.
- Provide regulated financial advice.
- Execute rent payment directly within the calculator.
- Automatically apply for credit cards on behalf of users.
- Model every issuer-specific edge case in MVP.
- Calculate promotional miles or welcome-offer miles in MVP.

---

## 9. Success Metrics

Potential success metrics include:

- Calculator completion rate.
- Result page view rate.
- CTA click-through rate.
- Card detail click-through rate.
- App download click-through rate.
- Existing card usage recommendation rate.
- New card application intent rate.
- Miles strategy engagement rate.
- Cashback versus miles strategy selection rate.
- User return rate.
- User satisfaction or helpfulness rating.

---

## 10. Key Risks

| Risk | Description | Mitigation |
| --- | --- | --- |
| Incorrect reward assumptions | Card reward rules may change or be misunderstood | Maintain card data update process and show disclaimers |
| Misleading miles valuation | Miles have subjective value | Show miles as miles first; show HKD estimate only with visible assumption |
| Overcomplex MVP | Too many reward edge cases can delay launch | Limit MVP to base cashback and base miles conversion ratio |
| Promotion volatility | Promotions and welcome offers change frequently | Exclude promotional miles ratios from MVP calculation |
| User confusion | Users may not understand fee impact or miles ratio | Use clear copy, tooltips, and examples |
| Data maintenance burden | Card and promotion data require updates | Define data ownership and verification frequency |

---

## 11. Stakeholders

| Role | Responsibility |
| --- | --- |
| Product Owner | Owns product scope, requirements, and prioritization |
| Product Lead | Reviews strategy and business alignment |
| Engineering Lead | Owns technical feasibility and implementation quality |
| UX Lead | Owns user journey and interface behavior |
| Content Lead | Owns copy, disclaimers, and CTA wording |
| Data Owner | Owns card and promotion data quality |
| Product Analytics Lead | Owns funnel and event measurement |
| QA Lead | Owns test coverage and acceptance validation |

---

## 12. Future Enhancements

Potential post-MVP enhancements include:

- Promotional miles conversion ratio calculation.
- Welcome-offer miles bonus calculation.
- Limited-time accelerated miles earning.
- Tiered miles earning rules.
- Merchant-category-specific earn rules.
- User account and saved strategies.
- Real-time card eligibility checking.
- Real-time issuer terms monitoring.
- Admin dashboard for card and promotion data.
- Dynamic mile valuation by loyalty program.
- Multi-month rent planning.
- Split payment optimization.
- Personalized card application recommendations.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial project charter created. |
| 2026-05-16 | 0.2.0 | Product / Engineering | Added base spending-to-miles conversion ratio requirement for miles strategy. |
