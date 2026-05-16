---
doc_id: DOC-001
title: Project Charter & Product Positioning
version: 0.1.0
status: Draft
owner: Product Owner
reviewers:
  - Product Lead
  - Engineering Lead
  - UX Lead
approvers:
  - Product Owner
  - Engineering Owner
last_updated: 2026-05-16
---

# Project Charter & Product Positioning

## 1. Project Name

Rental Rewards Strategy Tool

Working names:
- Rent Rewards Calculator
- Rent Payment Reward Planner
- Rental Cashback & Miles Strategy Tool

Final product name can be changed without affecting product logic.

---

## 2. Project Purpose

This project helps users decide the most suitable credit card payment strategy for paying rent.

The product is not only a calculator.  
It is a recommendation tool that converts rent amount, reward preference, card ownership, and effort tolerance into a clear action plan.

The main goal is to help users answer:

1. Is it worth paying rent by card?
2. Which card or card combination should I use?
3. How much reward value can I get after service fee?
4. What should I do next?

---

## 3. Product Positioning

The product should be positioned as:

> A rent payment reward strategy recommender.

It should not be positioned only as:

> A generic cashback calculator.

The product must focus on decision support and user action.

---

## 4. Target Users

### 4.1 Beginner Users

Users who:
- Prefer simple instructions.
- Do not want to compare many credit cards.
- May not understand cashback caps or miles value.
- Want to know whether the service fee is worth paying.

Primary need:

> Tell me the easiest profitable option.

---

### 4.2 Practical Optimizers

Users who:
- Are willing to use 2 to 3 cards if the reward difference is meaningful.
- Prefer cash rewards.
- Want a good balance between value and effort.
- Are likely to take action if the result is clear.

Primary need:

> Give me the best practical setup.

---

### 4.3 Advanced / High-Rent Users

Users who:
- Have higher rent amounts.
- May hit cashback caps.
- May be interested in miles.
- Are willing to use mixed strategies.

Primary need:

> Help me combine cashback and miles to maximize value.

---

## 5. Core User Problems

The product must address the following user problems:

1. Users do not want to calculate manually.
2. Users feel using many cards is troublesome.
3. Users may not own the recommended card.
4. Users hesitate when they see service fees.
5. Users do not know what action to take after seeing results.
6. Users do not know where to apply for missing cards.
7. Calculator flow may feel slow or confusing.
8. Low-rent users may feel the reward amount is unattractive.
9. High-rent users may not get enough cashback to offset the full service fee.

---

## 6. Product Principles

### 6.1 Action First

Every result must lead to at least one clear next action.

Examples:
- Start with existing cards.
- Apply for a recommended card.
- Download app.
- View setup guide.
- Compare with a miles strategy.

---

### 6.2 Simplicity Before Maximum Reward

The highest reward option is not always the recommended option.

The recommended option should balance:
- Net value.
- Number of cards.
- User preference.
- Existing card ownership.
- Ease of execution.
- Clarity of next step.

---

### 6.3 Service Fee Transparency

The product must show service fee clearly.

The product should also explain service fee in value terms:

- Reward value.
- Service fee.
- Net gain or net cost.
- Service fee coverage rate.

Do not hide the service fee.

---

### 6.4 Fallback Always Exists

If the user does not own a recommended card, the product must still provide a usable path.

Examples:
- Use existing card option.
- Apply for missing card option.
- See alternative card option.
- Save plan for later.

---

### 6.5 Platform Agnostic

The product must be designed so that it can be implemented on:

- Web app.
- Mobile app.
- Webflow.
- WordPress.
- Embedded widget.
- Future frontend frameworks.

Business logic should not depend on one CMS or frontend platform.

### 6.6 Miles Calculation Transparency

When showing miles rewards, the product must clearly show the spending-to-miles conversion ratio used for the calculation.

Example:

- HK$6 eligible spending = 1 mile
- Displayed ratio: 6:1

Different cards may have different base conversion ratios. The product must not assume a universal miles earning rate.

For MVP, only the card’s base miles conversion ratio is supported. Promotional miles ratios, welcome-offer ratios, and limited-time accelerated miles earning are excluded from MVP.

---

## 7. MVP Scope

### 7.1 MVP Includes

The MVP includes:

- Rent amount input.
- Reward preference selection.
- Effort tolerance selection.
- Existing card selection.
- Basic service fee calculation.
- Cashback strategy result.
- Base spending-to-miles conversion ratio for miles cards.
- Miles calculation using card-specific base conversion ratios.
- Display of the miles conversion ratio used in each miles result.
- Miles strategy result where applicable.
- Mixed cashback and miles recommendation where applicable.
- Result cards with clear CTA.
- Missing card handling.
- Basic card and promotion data model.

---

### 7.2 MVP Excludes

The MVP does not include:

- User login.
- Payment execution.
- Real-time bank API integration.
- Automatic credit card application.
- Personalized financial advice.
- Full credit card comparison platform.
- Guaranteed reward eligibility checking.
- Backend admin system unless required by implementation.
- Promotional miles conversion ratios.
- Welcome-offer miles conversion ratios.
- Limited-time accelerated miles earning.
- Complex tiered miles earning rules.

---

## 8. Success Metrics

Primary metrics:

- Calculator completion rate.
- Result page view rate.
- CTA click rate.
- App download click rate.
- Credit card application click rate.
- Existing-card-start click rate.

Secondary metrics:

- Percentage of users selecting recommended plan.
- Drop-off by step.
- Missing-card CTA conversion.
- Low-rent user engagement.
- High-rent user engagement with miles strategy.

---

## 9. Non-Goals

This product should not:

- Recommend credit cards as financial advice.
- Guarantee approval for any card.
- Guarantee reward eligibility.
- Hide fees.
- Force users to apply for new cards.
- Require users to understand complex reward rules before seeing value.
- Be tied permanently to Webflow, WordPress, or any single platform.

---

## 10. Compliance and Disclaimer Direction

The product must include clear disclaimers where relevant:

- Rewards, fees, caps, and promotion terms may change.
- Final reward eligibility depends on card issuer terms.
- The tool provides estimation only.
- Users should review official issuer terms before applying or making transactions.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Product / Engineering | Initial draft created. |
| 2026-05-16 | 0.2.0 | Product / Engineering | Added base spending-to-miles conversion ratio requirement for miles strategy. |
