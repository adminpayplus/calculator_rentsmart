---
doc_id: DOC-005
title: Card & Promotion Data Management Specification
version: 0.1.0
status: Draft
owner: Data Lead
reviewers:
  - Product Lead
  - Engineering Lead
  - Compliance Reviewer
approvers:
  - Data Owner
  - Product Owner
last_updated: 2026-05-16
---

# Card & Promotion Data Management Specification

## 1. Purpose

This document defines how credit card and promotion data should be structured, maintained, validated, and consumed.

Card and promotion data must be separate from UI code and calculation logic.

---

## 2. Data Management Principles

### 2.1 Separation of Concerns

Card data should not be hard-coded into UI components.

Promotion rules should not be hard-coded into calculation logic.

---

### 2.2 Traceability

Each card rule and promotion should include a source reference where possible.

Sources may include:

- Bank website.
- Official terms and conditions.
- Internal manual verification.
- Affiliate partner data.

---

### 2.3 Versioning

Data should support versioning or last updated timestamp.

The system should know when data was last reviewed.

---

### 2.4 Expiry Handling

Promotions must include start and end dates where applicable.

Expired promotions should not be used in active calculations unless explicitly allowed for testing.

---

## 3. Card Data Model

### 3.1 Card Object

```json
{
  "card_id": "hsbc_red",
  "card_name": "HSBC Red Credit Card",
  "issuer": "HSBC",
  "network": "Visa",
  "reward_type": ["cashback"],
  "status": "active",
  "application_url": "https://example.com",
  "image_url": "",
  "last_updated": "2026-01-01",
  "source_url": "https://example.com/terms",
  "notes": ""
}
```

### 3.2 Required Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `card_id` | string | yes | Unique stable ID |
| `card_name` | string | yes | Display name |
| `issuer` | string | yes | Bank or issuer |
| `reward_type` | array | yes | `cashback`, `miles`, `points` |
| `status` | string | yes | `active`, `inactive`, `hidden` |
| `last_updated` | date | yes | Last data review date |

---

## 4. Reward Rule Model

A card may have multiple reward rules.

```json
{
  "rule_id": "hsbc_red_online_cashback",
  "card_id": "hsbc_red",
  "rule_type": "cashback",
  "cashback_rate": 0.04,
  "hkd_per_mile": null,
  "spending_cap": 10000,
  "reward_cap": 400,
  "minimum_spend": 0,
  "eligible_categories": ["online"],
  "excluded_categories": [],
  "rent_payment_eligible": "unknown",
  "requires_registration": false,
  "priority": 10,
  "confidence": "medium",
  "notes": ""
}
```

### 4.1 Required Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `rule_id` | string | yes | Unique rule ID |
| `card_id` | string | yes | Related card |
| `rule_type` | string | yes | `cashback`, `miles`, `points` |
| `rent_payment_eligible` | string | yes | `yes`, `no`, `unknown` |
| `confidence` | string | yes | `high`, `medium`, `low` |

---

## 5. Promotion Data Model

```json
{
  "promotion_id": "promo_2026_q1_card_a",
  "card_id": "card_a",
  "promotion_name": "Extra cashback promotion",
  "promotion_type": "cashback_bonus",
  "start_date": "2026-01-01",
  "end_date": "2026-03-31",
  "cashback_rate_bonus": 0.02,
  "bonus_reward_cap": 200,
  "minimum_spend": 3000,
  "requires_registration": true,
  "registration_url": "https://example.com",
  "application_url": "https://example.com/apply",
  "source_url": "https://example.com/terms",
  "status": "active",
  "confidence": "medium",
  "last_updated": "2026-01-01",
  "notes": ""
}
```

---

## 6. Promotion Status

Allowed values:

| Status | Meaning |
| --- | --- |
| `active` | Can be used in calculations |
| `upcoming` | Not yet active |
| `expired` | Should not be used |
| `paused` | Temporarily hidden |
| `draft` | Internal only |
| `archived` | Historical only |

---

## 7. Confidence Level

Each rule should have a confidence level.

| Level | Meaning |
| --- | --- |
| `high` | Official source verified |
| `medium` | Likely valid but needs review |
| `low` | Unverified or uncertain |

Low-confidence rules may be shown with warning or excluded from default recommendation.

---

## 8. Rent Payment Eligibility

Allowed values:

| Value | Meaning |
| --- | --- |
| `yes` | Rent payment is believed eligible |
| `no` | Rent payment is not eligible |
| `unknown` | Eligibility is uncertain |

If eligibility is unknown, the result must show a warning.

---

## 9. Data Source Requirements

Each card or promotion should include:

- Source URL.
- Last updated date.
- Reviewer or update method, if available.
- Notes for edge cases.

---

## 10. Data Validation Rules

Validation should check:

- Required fields are present.
- Dates are valid.
- End date is not before start date.
- Rates are within valid range.
- Caps are non-negative.
- Card IDs referenced by rules exist.
- Expired promotions are not active.
- Duplicate IDs are not allowed.

---

## 11. Data Update Workflow

Suggested workflow:

```text
Collect official source
  ↓
Update card or promotion data
  ↓
Run validation
  ↓
Review calculation impact
  ↓
Approve update
  ↓
Publish to production data source
```

---

## 12. Recommended Storage Options

MVP may use:

- JSON files.
- Google Sheet exported to JSON.
- Headless CMS.
- WordPress custom post type.
- Airtable.
- Database table.

The calculation engine should consume normalized JSON regardless of storage source.

---

## 13. Data Freshness Display

The user-facing result should show:

```text
Card and promotion data last updated: YYYY-MM-DD
```

This can be shown in the result disclaimer area.

---

## 14. Application Links

Application links should be managed in data.

Do not hard-code application links in UI.

Fields:

- `application_url`
- `affiliate_tracking_url`
- `fallback_url`
- `display_cta_label`


---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Data / Product | Initial draft created. |
