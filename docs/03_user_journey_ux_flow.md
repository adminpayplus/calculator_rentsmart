---
doc_id: DOC-003
title: User Journey, UX Flow & Specification
version: 0.1.1
status: Draft
owner: Product Lead
reviewers:
  - Engineering Lead
  - Design Lead
  - QA Lead
approvers:
  - Product Owner
  - Engineering Owner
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

This document defines the required user journey, decision points, UX rules, and expected behaviors.

It does **not** require each step to be implemented as a separate screen. Developers and designers may implement the flow using pages, sections, cards, modals, progressive disclosure, or other suitable UI patterns, as long as the required flow logic and UX requirements are met.

---

## 2. Design Principles

### 2.1 Ask One Thing at a Time

Each step should focus on one primary decision or input.

Avoid overwhelming users by showing all inputs at once, especially on small screens.

Implementation may group multiple steps visually if the experience remains clear and easy to follow.

---

### 2.2 Show Value Early

After the rent amount is entered, the system may show an estimated reward range.

Example:

```text
Based on this rent, you may earn HK$X to HK$Y in monthly reward value.
```

This is an estimate and should be labeled as such.

The estimate should help motivate the user to continue without implying a guaranteed result.

---

### 2.3 Avoid Dead Ends

Every path must lead to a result, recommendation, explanation, or fallback.

Examples:

- User has no card.
- User is unsure about card ownership.
- User prefers cashback, but the cashback result is weak.
- User rent is too high for cashback caps.
- User skips optional inputs.
- Required promotion data is unavailable.

---

### 2.4 Action-Oriented Results

The result experience must include clear next actions.

The primary CTA should match the user’s state and recommended strategy.

Do not show results without giving the user a clear next step.

---

### 2.5 Guidance Over Fixed Layout

The flow should provide structured guidance without limiting the final visual implementation.

The required steps define what information must be collected, calculated, explained, or recommended.

They do not define mandatory page boundaries or screen boundaries.

For example, the implementation may present:

- One step per page.
- Multiple steps on one page.
- A guided wizard.
- Inline expandable sections.
- A conversational flow.
- A progressive form.
- A comparison-first interface.

All implementations must still preserve the intended order, clarity, validation rules, and decision logic.

---

## 3. Main User Flow

The recommended logical flow is:

```text
Landing / entry point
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

This flow represents the expected decision sequence.

It does not mean each item must be a separate screen.

Developers may combine, split, or progressively reveal parts of the flow if doing so improves usability and does not skip required logic.

---

## 4. Step Specification

## Step 1: Landing / Entry Point

### Purpose

Explain the tool and encourage the user to start.

### Required Content

- Short headline.
- One-sentence value proposition.
- Start input or start button.
- Basic disclaimer link.

### Example Copy

```text
Find the best way to earn cashback or miles when paying rent.
```

### UX Notes

- The landing experience should quickly communicate value.
- The user should understand that the tool provides an estimate or recommendation.
- The start action should be obvious.
- The landing step may be combined with the rent amount input if appropriate.

---

## Step 2: Rent Amount Input

### Purpose

Collect the user’s monthly rent amount.

This is the minimum required input for generating meaningful estimates.

### User Input

Monthly rent amount.

### Required Fields

| Field | Type | Required |
| --- | --- | ---: |
| `monthly_rent` | Number | Yes |

### Validation

Invalid if:

- Empty.
- Not a number.
- Less than or equal to zero.

### Error Copy

```text
Please enter a valid monthly rent amount.
```

### UX Notes

- Currency default is HKD.
- Use clear currency formatting.
- Do not ask for card details at this stage.
- After valid input, the system may show an early estimated reward range.
- This step may appear as a standalone input, inline module, or part of a guided flow.

---

## Step 3: Reward Preference

### Purpose

Understand the user’s preferred reward type.

### User Input

Reward preference.

### Options

| Value | Label |
| --- | --- |
| `cashback` | Cash rewards |
| `miles` | Miles |
| `compare` | Help me compare |

Default:

```text
compare
```

### UX Notes

- Explain options briefly.
- Do not over-explain miles valuation at this step.
- If the user selects `compare`, the system should consider both cashback and miles strategies.
- This step should guide recommendation logic but should not block fallback recommendations.

---

## Step 4: Effort Tolerance

### Purpose

Understand how much complexity the user is willing to accept.

This controls how many cards or actions the system should recommend.

### User Input

Maximum number of cards the user is willing to use.

### Options

| Value | Label |
| --- | --- |
| `simple` | 1 card, simplest |
| `balanced` | 2 to 3 cards, balanced |
| `maximize` | 4 or more cards, maximize value |

### UX Notes

- This step controls recommendation complexity.
- The system should respect this input unless showing an optional higher-value alternative.
- Do not force a complex plan on a user who selects `simple`.
- If a higher-value plan requires more effort, label it clearly as an optional alternative.

---

## Step 5: Existing Card Selection

### Purpose

Understand which cards the user already owns.

This allows the system to distinguish between immediately usable plans and plans requiring new card applications.

### User Input

Cards owned by the user.

### Required Behavior

- Search card by name.
- Filter by bank, if available.
- Quick-select popular cards.
- Allow unknown state.
- Allow user to continue without exact card ownership.

### Options

Special values:

| Value | Meaning |
| --- | --- |
| `unsure` | User is not sure |
| `none` | User does not own listed cards |

### UX Notes

- Do not force exact card ownership before showing results.
- If the user selects `unsure`, results should still be generated using general recommendations.
- If the user selects `none`, the system should focus on recommended cards and application-oriented CTAs.
- Existing-card information should improve personalization but should not be treated as a hard blocker.

---

## Step 6: Strategy Results

### Purpose

Present suitable strategy options based on the user’s inputs.

The result experience should help the user compare simplicity, value, service fee impact, and required cards.

### Required Result Options

The result experience should show up to three plan types:

1. Simplest plan.
2. Recommended plan.
3. Highest value plan.

If fewer than three valid plans exist, show fewer.

These are result types, not mandatory visual cards. The implementation may display them as cards, rows, tabs, sections, accordions, or another suitable comparison format.

### Each Result Option Must Show

| Item | Required |
| --- | ---: |
| Plan name | Yes |
| Short explanation | Yes |
| Number of cards | Yes |
| Estimated reward value | Yes |
| Service fee | Yes |
| Net value | Yes |
| Service fee coverage rate | Yes |
| Missing cards | If applicable |
| Primary CTA | Yes |

### UX Notes

- The recommended plan should be visually or structurally emphasized.
- The user should be able to understand why each plan is shown.
- Avoid presenting too many similar options.
- If results are weak or negative, explain this clearly and provide a fallback.
- Results should remain action-oriented.

---

## 5. Result Option Types

### 5.1 Simplest Plan

#### Purpose

Give a low-friction option.

#### Suitable For

- Beginner users.
- Low-rent users.
- Users who select `simple` effort tolerance.
- Users with limited existing cards.

#### UX Message

```text
Best if you want the easiest setup.
```

#### UX Notes

- Prioritize clarity over maximum value.
- Avoid unnecessary multi-card allocation.
- If the simplest plan has lower value, explain the trade-off briefly.

---

### 5.2 Recommended Plan

#### Purpose

Present the primary balanced plan.

This should usually be the main conversion plan.

#### Suitable For

- Most users.
- Users willing to use 2 to 3 cards.
- Users where value and simplicity are balanced.

#### UX Message

```text
Recommended balance of reward and simplicity.
```

#### UX Notes

- This plan should be emphasized as the default recommendation when valid.
- It should balance net value, effort, missing cards, and user preference.
- It should not simply be the highest-value plan if that plan is too complex for the user’s stated tolerance.

---

### 5.3 Highest Value Plan

#### Purpose

Show the strategy with maximum estimated value.

#### Suitable For

- Advanced users.
- High-rent users.
- Miles users.
- Users who select `maximize` effort tolerance.

#### UX Message

```text
Best if you want to maximize reward value.
```

#### UX Notes

- Clearly disclose extra complexity.
- Show if more cards are required.
- Show if the plan exceeds the user’s selected effort tolerance.
- If the plan depends on miles valuation, make the assumption visible.

---

## 6. Plan Detail

When the user opens or expands a plan, show:

- Payment allocation.
- Card-by-card calculation.
- Service fee breakdown.
- Net value.
- Required actions.
- Missing card handling.
- Disclaimer.

This may be implemented as a detail page, drawer, modal, expanded section, or inline detail area.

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

### UX Notes

- Use step-by-step payment instructions for clarity.
- Show enough calculation detail for trust.
- Avoid overwhelming users with formulas unless they request details.
- Include disclaimers near assumptions and estimates.
- Make the next action clear after the detail explanation.

---

## 7. Missing Card UX

If the user lacks a required card, show two paths.

### Option A: Use Existing Cards

```text
You can start with your existing cards.
Estimated net value: HK$X.
```

### Option B: Apply for Missing Card

```text
Apply for Card A to increase estimated monthly value to HK$Y.
```

Both options should be visible when applicable.

Do not force application as the only path.

### UX Notes

- Clearly distinguish between “available now” and “requires new card.”
- If applying for a card creates significantly higher value, explain the difference.
- If the user has no cards, focus on recommended cards without blocking the flow.
- If the user is unsure which cards they own, provide a guide or save option.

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
- Explain that convenience may be more important than maximizing small differences.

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
- Explain when cashback caps reduce total value.
- Provide a higher-value alternative if available.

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
- Change inputs.
- View recommended cards.

### UX Notes

- There should be one clear primary CTA for the recommended path.
- Secondary CTAs should not compete visually with the primary CTA.
- CTA wording should reflect the actual user state.
- Do not use a generic CTA if a more specific action is known.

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

### No Positive Net Value

```text
Based on the current assumptions, the estimated reward does not fully cover the service fee. You may still compare cards or try a different strategy.
```

### UX Notes

- Error states should explain what happened.
- Provide a recovery action where possible.
- Avoid technical error messages.
- Do not leave the user without a next step.

---

## 12. Mobile UX Requirements

The flow must work well on mobile.

Requirements:

- Large tap targets.
- Single-column layout where appropriate.
- Sticky primary CTA on result detail, if appropriate.
- Avoid wide tables.
- Use expandable sections for detailed calculations.
- Keep each visible decision area focused.
- Avoid showing too many result options at once on small screens.

Implementation should optimize for mobile clarity without changing required flow logic.

---

## 13. Implementation Flexibility

Developers and designers may choose the most suitable UI structure.

Allowed implementation patterns include, but are not limited to:

- Multi-step wizard.
- Single-page progressive form.
- Conversational assistant-style flow.
- Accordion-based flow.
- Result-first flow after minimum input.
- Sidebar or drawer-based plan detail.
- Mobile-first stacked layout.
- Desktop comparison layout.

However, the implementation must preserve:

- Required data collection.
- Validation rules.
- Recommendation logic.
- Fallback handling.
- Result transparency.
- User-state-based CTAs.
- Clear guidance from input to action.

The specification should be treated as required product behavior, not as a fixed screen-by-screen wireframe.

---

# Change Log

| Date | Version | Changed By | Change Summary |
| --- | ---: | --- | --- |
| 2026-05-16 | 0.1.1 | Product / UX | Revised wording to use flow steps instead of fixed screens; clarified that steps define required behavior and guidance, not mandatory visual screen boundaries. |
| 2026-05-16 | 0.1.0 | Product / UX | Initial draft created. |
