---
doc_id: DOC-004
title: Calculation Logic Specification
version: 0.1.0
status: Draft
owner: Engineering Lead
reviewers:
  - Product Lead
  - Data Lead
  - QA Lead
approvers:
  - Engineering Owner
  - Product Owner
last_updated: 2026-05-16
---

# User Journey, UX Flow & Specification

## 1. UX Goal

The UX must guide users from uncertainty to action.

The user should finish the flow knowing:

1. Whether paying rent by card is worth it.
2. Which strategy is suitable.
3. Which cards are needed.
4. What to do next.

---

## 2. Design Principles

### 2.1 Ask One Thing at a Time

Each step should focus on one decision.

Avoid showing all inputs at once on small screens.

---

### 2.2 Show Value Early

After the rent amount is entered, the system may show an estimated reward range.

Example:

```text
Based on this rent, you may earn HK$X to HK$Y in monthly reward value.
```

This is an estimate and should be labeled as such.

---

### 2.3 Avoid Dead Ends

Every path must lead to a result or fallback.

Examples:

- User has no card.
- User is unsure about card ownership.
- User prefers cashback, but the cashback result is weak.
- User rent is too high for cashback caps.

---

### 2.4 Action-Oriented Results

The result page must include clear CTAs.

The primary CTA should match the user’s state.

---

## 3. Main User Flow

```text
Landing
  ↓
Rent amount input
  ↓
Reward preference
  ↓
Effort tolerance
  ↓
Existing card selection
  ↓
Strategy results
  ↓
Plan detail
  ↓
CTA action
```

---

## 4. Step Specification

### Step 1: Landing

#### Purpose

Explain the tool and encourage the user to start.

#### Required Content

- Short headline.
- One-sentence value proposition.
- Start input or start button.
- Basic disclaimer link.

#### Example Copy

```text
Find the best way to earn cashback or miles when paying rent.
```

---

### Step 2: Rent Amount Input

#### User Input

Monthly rent amount.

#### Required Fields

| Field | Type | Required |
| --- | --- | --- |
| `monthly_rent` | number | yes |

#### Validation

Invalid if:

- Empty.
- Not a number.
- Less than or equal to zero.

#### Error Copy

```text
Please enter a valid monthly rent amount.
```

#### UX Notes

- Currency default is **HKD**.
- Use clear formatting.
- Do not ask for card details at this stage.

---

### Step 3: Reward Preference

#### User Input

Reward preference.

#### Options

| Value | Label |
| --- | --- |
| `cashback` | Cash rewards |
| `miles` | Miles |
| `compare` | Help me compare |

Default:

- `compare`

#### UX Notes

- Explain options briefly.
- Do not over-explain miles valuation at this step.

---

### Step 4: Effort Tolerance

#### User Input

Maximum number of cards the user is willing to use.

#### Options

| Value | Label |
| --- | --- |
| `simple` | 1 card, simplest |
| `balanced` | 2 to 3 cards, balanced |
| `maximize` | 4 or more cards, maximize value |

#### UX Notes

This step controls recommendation complexity.

The system should respect this input unless showing an optional higher-value alternative.

---

### Step 5: Existing Card Selection

#### User Input

Cards owned by the user.

#### Required Behavior

- Search card by name.
- Filter by bank, if available.
- Quick-select popular cards.
- Allow unknown state.

#### Options

Special values:

| Value | Meaning |
| --- | --- |
| `unsure` | User is not sure |
| `none` | User does not own listed cards |

#### UX Notes

Do not force exact card ownership before showing results.

---

### Step 6: Results Overview

#### Required Result Cards

The result page should show up to three cards:

1. Simplest plan.
2. Recommended plan.
3. Highest value plan.

If fewer than three valid plans exist, show fewer.

#### Each Result Card Must Show

| Item | Required |
| --- | --- |
| Plan name | yes |
| Short explanation | yes |
| Number of cards | yes |
| Estimated reward value | yes |
| Service fee | yes |
| Net value | yes |
| Service fee coverage rate | yes |
| Missing cards | if applicable |
| Primary CTA | yes |

---

## 5. Result Card Types

### 5.1 Simplest Plan

#### Purpose

Give a low-friction option.

#### Suitable For

- Beginner users.
- Low-rent users.
- Users who select simple effort tolerance.

#### UX Message

```text
Best if you want the easiest setup.
```

---

### 5.2 Recommended Plan

#### Purpose

Primary conversion plan.

#### Suitable For

- Most users.
- Users willing to use 2 to 3 cards.
- Users where value and simplicity are balanced.

#### UX Message

```text
Recommended balance of reward and simplicity.
```

---

### 5.3 Highest Value Plan

#### Purpose

Show maximum value.

#### Suitable For

- Advanced users.
- High-rent users.
- Miles users.
- Users who select maximize effort tolerance.

#### UX Message

```text
Best if you want to maximize reward value.
```

---

## 6. Plan Detail View

When the user opens a plan, show:

1. Payment allocation.
2. Card-by-card calculation.
3. Service fee breakdown.
4. Net value.
5. Required actions.
6. Missing card handling.
7. Disclaimer.

### Example Structure

```text
Plan: Recommended Cashback Plan

Step 1: Pay HK$10,000 with Card A
Step 2: Pay HK$12,000 with Card B

Estimated cashback: HK$680
Service fee: HK$330
Estimated net gain: HK$350

Next action:
Download app and follow this payment split.
```

---

## 7. Missing Card UX

If the user lacks a required card, show two options.

### Option A: Use Existing Cards

```text
You can start with your existing cards.
Estimated net value: HK$X.
```

### Option B: Apply for Missing Card

```text
Apply for Card A to increase estimated monthly value to HK$Y.
```

Both options should be visible.

Do not force application as the only path.

---

## 8. Low-Rent UX

Trigger when:

- Net value is below the configured threshold.
- Rent amount is below the configured low-rent threshold.

Suggested message:

```text
Your rent amount is relatively low. A simple one-card setup may be better than using many cards for a small extra reward.
```

UX behavior:

- Prioritize simple plan.
- Show annualized value.
- Avoid complex multi-card recommendation unless clearly beneficial.

---

## 9. High-Rent UX

Trigger when:

- Rent amount is above the configured high-rent threshold.
- Cashback caps reduce service fee coverage.
- Cashback-only plan has weak net value.

Suggested message:

```text
Your rent amount is high, so cashback caps may limit total value. A mixed cashback and miles strategy may work better.
```

UX behavior:

- Show service fee coverage.
- Show mixed strategy.
- Show effective cost per mile, if relevant.

---

## 10. CTA Rules

### Primary CTA Selection

Primary CTA should depend on state.

| State | Primary CTA |
| --- | --- |
| User owns required cards | Start with this plan |
| User missing key card | Apply for missing card |
| User has no card | View recommended cards |
| User is high-rent and miles suitable | View miles strategy |
| User is unsure | Save or view guide |

### Secondary CTA Examples

- Compare another plan.
- View calculation details.
- Save result.
- Share result.
- Read disclaimer.

---

## 11. Error and Empty States

### No Valid Card Found

```text
We could not find a suitable card from your selected cards. You can still view recommended cards or try a different reward preference.
```

### Calculation Failed

```text
We could not calculate the result. Please check your inputs and try again.
```

### Promotion Data Unavailable

```text
Some promotion data is currently unavailable. The estimate is based on standard reward rules.
```

---

## 12. Mobile UX Requirements

The flow must work well on mobile.

Requirements:

- Large tap targets.
- Single-column layout.
- Sticky primary CTA on result detail, if appropriate.
- Avoid wide tables.
- Use expandable sections for detailed calculations.


---

# Change Log

| Date | Version | Changed By | Change Summary |
|---|---:|---|---|
| 2026-05-16 | 0.1.0 | Product / UX | Initial draft created. |
