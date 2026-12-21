# ADR-001: Hybrid Meal Materialization with Explicit Pending State

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

In TiffinOS, most customers receive the same fixed meal every day, yet historical bills must never silently change when a customer's plan, price, or schedule is edited later. Meals also have distinct real-world outcomes (fulfilled, cancelled before prep, cancelled after prep and reassigned, or cancelled after prep and wasted). At the same time, an owner may occasionally miss opening the app on a busy day.

## Options Considered

1. **Purely virtual (exceptions only):** Compute every day on the fly from the recurring schedule and overrides. Simple storage, but editing schedules/prices silently rewrites past bills unless every rule is time-versioned, and there is no clean record for fulfillment outcomes.
2. **Always materialized (nightly job):** Pre-generate rows for every customer/day/meal automatically. Easy historical lookups, but introduces a fragile background scheduler and bulk-update headaches when future schedules change.
3. **Hybrid with auto-confirmation:** Compute future days dynamically and auto-mark past days as delivered. Low friction, but risks silently overbilling customers when the kitchen was closed or the owner simply forgot to record a cancellation.
4. **Hybrid with explicit `pending` state:** Compute future days from recurring schedules; materialize concrete meal records when modified, added ad-hoc, or confirmed. Unconfirmed past meals remain `pending` until explicitly confirmed.

## Decision

We will adopt **Option 4: Hybrid materialization with an explicit `pending` state**. No meal is silently assumed fulfilled or billed without confirmation.

## Consequences

- **Positive:** Historical bills remain immutable once confirmed; no background cron job is needed in V1; missing/unconfirmed data stays visible instead of causing silent overbilling.
- **Negative / Risk:** Daily confirmation adds friction unless the UI provides a fast **1-tap batch confirm** ("Confirm Tuesday Dinner — 12 meals"). Billing views must also explicitly flag any unconfirmed `pending` meals inside a cycle instead of hiding or counting them.