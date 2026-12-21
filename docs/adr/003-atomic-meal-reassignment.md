# ADR-003: Atomic Meal Reassignment Linking

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

In real kitchen operations, customers sometimes cancel after cooking has already started (e.g., after 6:00 PM for dinner). Billing depends on what actually happened to the cooked meal: if it can be given to another customer, the original customer is **not** billed; if it cannot be reassigned (wasted), the original customer **is** billed. The recipient pays **their own** price plan, not the original customer's price.

## Options Considered

1. **Set cancelled meal quantity to `0`:** Loses the distinction between food saved (cancelled before prep), cooked food reassigned, and cooked food wasted (still billable).
2. **Two separate manual edits (cancel Rahul, then add Amit):** Easy to implement individually, but risks partial failure—leaving Rahul unbilled and Amit uncharged if the second step fails or is forgotten.
3. **Linked meal statuses inside one atomic transaction:** Model explicit statuses (`cancelled_after_prep_reassigned`, `cancelled_after_prep_wasted`), link the reassigned record to the recipient's `fulfilled` record, and perform both updates inside a single database transaction.

## Decision

We will adopt **Option 3: Explicit cancellation-outcome statuses with atomic reassignment linking**. The original customer is not billed; the recipient is billed at their own active price on that service date.

## Consequences

- **Positive:** Financial accountability for every cooked meal is preserved; no cooked meal can silently go unbilled due to partial writes; audit history reflects real kitchen events.
- **Negative / Risk:** Reassignment logic—and especially reversing/correcting a mistaken reassignment later—is more complex than updating a single row.