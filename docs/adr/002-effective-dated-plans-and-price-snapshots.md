# ADR-002: Effective-Dated Recurring Plans and Price Snapshots

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

Each customer in TiffinOS has a custom recurring meal price plan (e.g., ₹80/₹70/₹60 combos) and occasional item adjustments (e.g., rice & dal ₹30, chapati ₹15). Under ADR-001, a past meal may remain `pending` for a day or two before confirmation. If a price plan changes before that pending day is confirmed—or a month later—historical bills must still reflect the price active on the meal's service date.

## Options Considered

1. **Update prices in place:** Overwrite the customer's current plan price. Simple, but permanently destroys historical prices and corrupts unconfirmed past days.
2. **Nightly cron job to freeze pending prices:** Snapshot prices automatically each night. Works, but adds scheduler infrastructure, retry logic, and timezone failure modes we do not need in V1.
3. **Block price edits while days are pending:** Force owners to confirm all past meals before editing a price. Safe, but creates frustrating UX during busy hours.
4. **Effective-dated plan rows + price snapshots:** Never overwrite historical prices. When a plan changes, close the old row (`effective_to`) and insert a new row (`effective_from`). Copy the resolved unit price onto the meal record when materialized/confirmed.

## Decision

We will adopt **Option 4: Effective-dated recurring plans with price snapshotting on materialized meal records** (and item adjustments).

## Consequences

- **Positive:** Historical pricing is exact for any date without requiring a background job; confirmed meal records are self-contained and fast to aggregate for billing.
- **Negative / Risk:** Queries must filter by effective date ranges (`effective_from <= date <= effective_to`), and database constraints/validation must prevent overlapping active plan periods for the same customer and meal type.