---
doc_id: DOC-007
title: Platform Integration Specification
version: 0.1.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Lead
  - Frontend Lead
  - Backend Lead
  - DevOps Lead
approvers:
  - Engineering Owner
  - Product Owner
last_updated: 2026-05-16
---

# Platform Integration Specification

## 1. Purpose

This document defines how the product should be implemented across different platforms without locking business logic to one frontend or CMS.

Target platforms may include:

- Custom web app.
- Mobile app.
- Webflow.
- WordPress.
- Embedded widget.
- Backend API.

---

## 2. Architecture Principle

Business logic must be platform-independent.

Recommended separation:

```text
Data source
  ↓
Calculation engine
  ↓
API or client adapter
  ↓
Frontend UI
  ↓
Analytics and CTA tracking
```

---

## 3. Core Modules

### 3.1 Calculation Engine

Responsible for:

- Reading normalized card and promotion data.
- Generating candidate plans.
- Calculating reward, fee, and net value.
- Ranking plans.
- Returning structured output.

Should not handle:

- UI rendering.
- Analytics tracking.
- CMS-specific logic.

---

### 3.2 Data Adapter

Responsible for:

- Loading card data.
- Loading promotion data.
- Normalizing external data source format.
- Validating data before use.

Possible sources:

- JSON file.
- Google Sheet export.
- WordPress.
- Airtable.
- CMS API.
- Database.

---

### 3.3 UI Layer

Responsible for:

- User input.
- Step navigation.
- Result presentation.
- CTA display.
- Error states.

Should consume structured calculation output.

---

### 3.4 Tracking Layer

Responsible for:

- Emitting analytics events.
- Tracking CTA clicks.
- Tracking flow completion.
- Supporting A/B tests, if needed.

---

## 4. Suggested API Contract

### 4.1 Request

```json
{
  "rent_amount": 20000,
  "currency": "HKD",
  "reward_preference": "compare",
  "effort_tolerance": "balanced",
  "owned_card_ids": ["card_a", "card_b"],
  "assumptions": {
    "service_fee_rate": 0.015,
    "mile_value": 0.1
  }
}
```

### 4.2 Response

```json
{
  "plans": [
    {
      "plan_id": "recommended_cashback",
      "plan_type": "recommended",
      "title": "Recommended Cashback Plan",
      "description": "Balanced reward and simplicity.",
      "cards_required": ["card_a", "card_b"],
      "missing_cards": [],
      "allocations": [
        {
          "card_id": "card_a",
          "amount": 10000,
          "reward_type": "cashback",
          "reward_value": 400
        }
      ],
      "total_cashback": 400,
      "total_miles": 0,
      "total_miles_value": 0,
      "service_fee": 300,
      "net_value": 100,
      "coverage_rate": 1.33,
      "primary_cta": {
        "label": "Start with this plan",
        "type": "app_download",
        "url": "https://example.com"
      },
      "warnings": []
    }
  ],
  "recommended_plan_id": "recommended_cashback",
  "assumptions": {
    "service_fee_rate": 0.015,
    "mile_value": 0.1,
    "data_last_updated": "2026-01-01"
  },
  "disclaimers": []
}
```

---

## 5. Webflow Implementation Notes

If implemented in Webflow:

- Keep calculation logic in external JavaScript module or API.
- Do not manually duplicate card rules inside Webflow elements.
- Use Webflow only for layout, styling, and static content.
- Load data from JSON or API.
- Track CTA clicks with data attributes.

---

## 6. WordPress Implementation Notes

If implemented in WordPress:

Possible approaches:

- Shortcode widget.
- Custom block.
- Plugin.
- Embedded React/Vue widget.
- API-backed form.

Recommended:

- Store card and promotion data as custom post types or external JSON.
- Keep calculation logic in plugin module or external API.
- Avoid coupling logic to theme templates.

---

## 7. Mobile App Implementation Notes

If implemented in mobile app:

- Use same calculation API or shared logic package.
- Store only necessary local cache.
- Keep data freshness visible.
- CTA may deep link to payment flow or card application page.

---

## 8. Embedded Widget Requirements

The widget should support:

- Mounting into a container element.
- Configurable service fee rate.
- Configurable CTA links.
- Configurable theme tokens.
- Event callbacks for analytics.

Example:

```javascript
RentalRewardTool.mount("#reward-tool", {
  serviceFeeRate: 0.015,
  mileValue: 0.1,
  ctaLinks: {
    appDownload: "https://example.com/download"
  },
  onEvent: function(eventName, payload) {
    console.log(eventName, payload);
  }
});
```

---

## 9. Environment Configuration

Use environment-specific config for:

- API base URL.
- Data source URL.
- Analytics ID.
- CTA URLs.
- Feature flags.
- Debug mode.

Do not hard-code production URLs inside business logic.

---

## 10. Feature Flags

Recommended feature flags:

| Flag | Purpose |
| --- | --- |
| `enable_miles_strategy` | Show miles calculations |
| `enable_promotions` | Include promotions |
| `enable_card_application_cta` | Show apply card CTA |
| `enable_result_sharing` | Show share result |
| `enable_debug_breakdown` | Show internal calculation details |

---

## 11. Security Notes

- Do not expose private API keys in frontend.
- Validate all user input.
- Sanitize CMS-provided content.
- Avoid storing personal data unless required.
- Use HTTPS for API calls.

---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Engineering | Initial draft created. |
