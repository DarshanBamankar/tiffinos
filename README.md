# TiffinOS

A mobile-first operating system for small tiffin and home-food subscription businesses, built to replace manual post-delivery Excel logging and error-prone flexible billing—evolving toward a voice-first workflow.

## The Problem

Small tiffin businesses juggle recurring meals, last-minute cancellations, reassigned cooked meals, and per-customer billing dates (e.g., 1st, 10th of the month). Recording changes manually after deliveries leads to missed entries and inaccurate bills.

## Status & V1 Scope

**Current stage:** Engineering foundation & backend core design.

V1 focuses on replacing daily Excel tracking with reliable, auditable data:

- Customer records with fixed default meal plans, fulfillment mode (pickup/delivery), and per-customer billing anchor days.
- Lightweight catalog items for rare add/remove meal adjustments.
- Daily meal records with explicit confirmation (`pending` until confirmed), price snapshots, and atomic cancellation reassignment.
- Derived per-customer billing cycle summaries and immutable change history.

Voice interaction (push-to-talk, multilingual) and hands-free experiments follow **after** the core engine is validated in daily use.

## Tech Stack

- **Repository:** Monorepo (`backend`, `mobile`, `docs`)
- **Backend:** Python, FastAPI, PostgreSQL, SQLAlchemy 2.0, Pydantic, Alembic, Pytest
- **Code Quality & CI:** Ruff, Mypy/Pyright, GitHub Actions
- **Mobile Client:** React Native (Expo, TypeScript) — *built after the backend core*

## Documentation

Architectural decisions are recorded as ADRs under `docs/adr/`.

## Development Workflow

Changes follow a lightweight branch-and-PR workflow with [Conventional Commits](https://www.conventionalcommits.org/) and pull requests linked to issues. Setup and local development instructions will be added alongside the backend tooling setup.