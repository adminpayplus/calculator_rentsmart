---
doc_id: DOC-006
title: Content, Messaging & CTA Specification
version: 0.1.0
status: Draft
owner: Content Lead
reviewers:
  - Product Lead
  - UX Lead
  - Compliance Reviewer
approvers:
  - Product Owner
  - Content Owner
last_updated: 2026-05-16
---

# Content, Messaging & CTA Specification

## 1. Purpose

This document defines content rules for user-facing messages, result explanations, CTAs, and disclaimers.

The goal is to keep copy clear, action-oriented, and consistent.

---

## 2. Voice and Tone

The product voice should be:

- Clear.
- Practical.
- Trustworthy.
- Direct.
- Non-technical.
- Not overly promotional.

Avoid:

- Long financial jargon.
- Overpromising.
- Hiding assumptions.
- Making guaranteed claims.

---

## 3. Key Messaging Rules

### 3.1 Use Net Value

Always show reward value after service fee where possible.

Preferred:

```text
Estimated reward: HK$620
Service fee: HK$300
Estimated net gain: HK$320
```

Avoid showing only:

```text
Cashback rate: 3%
```

---

### 3.2 Explain Why a Plan Is Recommended

Each recommended plan should include a short reason.

Example:

```text
Recommended because it gives most of the reward value while only using 2 cards.
```

---

### 3.3 Do Not Hide Trade-Offs

If a plan is more complex, say so.

Example:

```text
This plan gives higher value but requires 4 cards.
```

---

### 3.4 Make Missing Card Paths Clear

If the user does not own a card, show both:

- Existing card path.
- Apply card path.

---

## 4. CTA Types

### 4.1 Primary CTAs

Allowed primary CTA labels:

- Start with this plan
- Download app
- Apply for this card
- View recommended cards
- View miles strategy
- Use existing cards
- Continue

---

### 4.2 Secondary CTAs

Allowed secondary CTA labels:

- View calculation details
- Compare other plans
- Save result
- Share result
- Read terms
- Change inputs

---

## 5. CTA Selection Rules

| User State | Primary CTA |
| --- | --- |
| Owns all required cards | Start with this plan |
| Missing recommended card | Apply for this card |
| No suitable card | View recommended cards |
| Prefers miles | View miles strategy |
| Unsure card ownership | Use existing cards or view guide |
| Mobile app available | Download app |

---

## 6. Result Card Copy Template

```text
[Plan Name]

[Short description]

Estimated reward: HK$[amount]
Service fee: HK$[amount]
Estimated net gain: HK$[amount]

Why this plan:
[Reason]

Next step:
[CTA]
```

---

## 7. Low-Rent Message Template

```text
Your rent amount is relatively low. A simple one-card setup may be more practical than splitting payment across many cards.

We show the annual value so you can better compare the benefit.
```

---

## 8. High-Rent Message Template

```text
Your rent amount is high, so cashback caps may limit total value.

A mixed cashback and miles strategy may help offset the service fee while earning more reward value on the remaining rent.
```

---

## 9. Service Fee Message Template

If net value is positive:

```text
Your estimated reward is higher than the service fee.
```

If net value is negative but miles are earned:

```text
The cashback may not fully cover the service fee, but the remaining cost can be viewed as the cost of earning miles.
```

If net value is negative and no miles are earned:

```text
This setup may not be worthwhile based on the current assumptions.
```

---

## 10. Missing Card Message Template

```text
You do not currently have all cards needed for this plan.

You can start with your existing cards, or apply for the missing card to unlock higher estimated value.
```

---

## 11. Disclaimer Template

```text
The result is an estimate based on available card and promotion data. Rewards, fees, caps, and eligibility rules may change. Please check the official card issuer terms before applying for a card or making a payment.
```

---

## 12. Prohibited Claims

Do not say:

- Guaranteed cashback.
- Guaranteed approval.
- Always the best card.
- No risk.
- Free money.
- Official bank recommendation unless authorized.

Use:

- Estimated.
- Based on current assumptions.
- May.
- Usually.
- Check official terms.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Content / Product | Initial draft created. |

