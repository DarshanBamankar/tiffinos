# ADR-004: Calendar-Anchored Billing Cycles with Month-End Clamping

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

Tiffin businesses using TiffinOS bill customers flexibly on different days of the month (e.g., 1st, 10th, etc.). Billing windows must never skip a day or double-bill a boundary day across months of different lengths (28, 29, 30, or 31 days).

## Options Considered

1. **Literal "30 days before due date":** Drops a day in every 31-day month (e.g., May 1 is never billed for a June 1 cycle).
2. **True rolling 30-day blocks:** Gap-free, but the customer's payment date drifts earlier after every 31-day month, creating confusion for both owner and customer.
3. **Calendar-anchored `(prev_anchor, curr_anchor]` interval with month-end clamping:** Resolve each month's anchor date as `min(anchor_day, last_day_of_month)` and include meals strictly after the previous anchor through the current anchor inclusive (e.g., anchor `10` → Apr 11 through May 10 inclusive).

## Decision

We will adopt **Option 3: Left-open, right-closed calendar-anchored billing intervals `(prev_anchor, curr_anchor]` with month-end clamping**.

## Consequences

- **Positive:** Mathematically guarantees zero skipped days and zero double-billed days; payment dates stay predictable; shorter months like February clamp cleanly.
- **Negative / Risk:** Boundary math requires thorough unit tests for anchor days `1`, `29`, `30`, `31`, and leap years. Confirm explicitly in domain tests whether `anchor_day = 1` customers expect Apr 2–May 1 or the previous full calendar month (Apr 1–Apr 30).