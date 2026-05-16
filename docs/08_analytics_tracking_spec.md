---
doc_id: DOC-008
title: Analytics & Tracking Specification
version: 0.1.0
status: Draft
owner: Product Analytics Lead
reviewers:
  - Product Lead
  - Engineering Lead
  - Privacy Reviewer
approvers:
  - Product Owner
  - Data Owner
last_updated: 2026-05-16
---

# Analytics & Tracking Specification

## 1. Purpose

This document defines analytics events for measuring user flow, product performance, and conversion.

The tool should track behavior without collecting unnecessary personal data.

---

## 2. Tracking Principles

- Track events, not sensitive personal identity.
- Do not store full card numbers.
- Do not ask for card numbers.
- Use anonymous session ID where needed.
- Make event names consistent.
- Include enough context for funnel analysis.

---

## 3. Core Funnel Events

| Event Name | Trigger |
| --- | --- |
| `tool_viewed` | User sees the tool |
| `rent_amount_entered` | User enters valid rent amount |
| `reward_preference_selected` | User selects reward preference |
| `effort_tolerance_selected` | User selects effort tolerance |
| `card_selection_started` | User opens card selection |
| `card_selection_completed` | User completes card selection |
| `calculation_completed` | Result is generated |
| `result_viewed` | User sees result page |
| `plan_detail_opened` | User opens a plan detail |
| `primary_cta_clicked` | User clicks primary CTA |
| `secondary_cta_clicked` | User clicks secondary CTA |
| `flow_abandoned` | User leaves before result, if detectable |

---

## 4. Event Payloads

### 4.1 `tool_viewed`

```json
{
  "source": "web",
  "page_url": "/rent-reward-tool"
}
```

---

### 4.2 `rent_amount_entered`

```json
{
  "rent_bucket": "15000_24999",
  "currency": "HKD"
}
```

Do not send exact rent amount unless explicitly approved.

---

### 4.3 `reward_preference_selected`

```json
{
  "reward_preference": "compare"
}
```

---

### 4.4 `effort_tolerance_selected`

```json
{
  "effort_tolerance": "balanced"
}
```

---

### 4.5 `card_selection_completed`

```json
{
  "owned_card_count": 2,
  "selected_card_ids": ["card_a", "card_b"],
  "selection_state": "selected"
}
```

If privacy is a concern, omit `selected_card_ids`.

---

### 4.6 `calculation_completed`

```json
{
  "plan_count": 3,
  "recommended_plan_type": "recommended",
  "net_value_bucket": "100_499",
  "service_fee_coverage_bucket": "100_199_percent",
  "has_missing_cards": true,
  "has_miles_plan": true
}
```

---

### 4.7 `primary_cta_clicked`

```json
{
  "cta_label": "Apply for this card",
  "cta_type": "card_application",
  "plan_id": "recommended_cashback",
  "card_id": "card_a"
}
```

---

## 5. Suggested Buckets

### 5.1 Rent Buckets

```text
0_7999
8000_14999
15000_24999
25000_39999
40000_59999
60000_plus
```

---

### 5.2 Net Value Buckets

```text
negative
0_99
100_499
500_999
1000_plus
```

---

### 5.3 Coverage Buckets

```text
0_49_percent
50_99_percent
100_199_percent
200_plus_percent
```

---

## 6. Conversion Metrics

Primary conversion metrics:

- Result view rate.
- Primary CTA click rate.
- App download CTA click rate.
- Card application CTA click rate.
- Existing-card start CTA click rate.

Secondary metrics:

- Completion by rent bucket.
- Completion by effort tolerance.
- Plan selected by user type.
- Missing-card CTA performance.
- Miles strategy engagement.

---

## 7. Privacy Requirements

The analytics implementation must not collect:

- Credit card number.
- HKID or identity number.
- Bank login.
- User address.
- Exact rent amount unless approved.
- Personal income.
- Credit score.

---

## 8. Debug Tracking

In development mode, analytics events may be logged to console.

In production mode, console logging should be disabled unless debug flag is enabled.


---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Product Analytics / Engineering | Initial draft created. |
