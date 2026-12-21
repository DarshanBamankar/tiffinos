# ADR-006: Monorepo Structure and Python/FastAPI Backend

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

TiffinOS is being built by a solo founder who has prior shipping experience with Python (Viaggio and Valify). The system needs a clean, explicit backend API (PostgreSQL, strong validation, migrations, automated testing), a React Native/TypeScript mobile client, shared architectural docs, and strong ecosystem headroom for future multilingual speech/LLM intent extraction—without premature infrastructure complexity.

## Options Considered

1. **Polyrepo (separate backend and mobile repos):** Clear team isolation, but unnecessary coordination overhead (duplicate issue trackers, split PRs, drifting docs) for a solo founder.
2. **TypeScript / Node.js backend (e.g., Fastify):** Single language across backend and mobile with shared types, but gives up existing Python velocity and Python's richer local audio/AI/eval ecosystem.
3. **Go backend:** High runtime throughput and single binary, but throughput is not a bottleneck at TiffinOS's scale; adds boilerplate and weakens AI/voice prototyping speed.
4. **Monorepo with Python + FastAPI backend:** One repository for backend, mobile, and docs; explicit API-first architecture (Pydantic, SQLAlchemy 2.0, Alembic, Pytest, automatic OpenAPI spec); modular monolith with no Redis/queues/microservices until justified.

## Decision

We will adopt **Option 4: A monorepo with a Python + FastAPI modular monolith backend** (PostgreSQL, SQLAlchemy 2.0, Pydantic, Alembic, Pytest).

## Consequences

- **Positive:** Leverages proven founder experience for faster, higher-quality shipping; keeps issues, PRs, and ADRs in one place; best ecosystem fit when voice/LLM layers arrive.
- **Negative / Risk:** Maintaining two languages (**Python + TypeScript**) introduces context switching and API type drift unless we generate TypeScript API types from FastAPI's OpenAPI spec. GitHub Actions CI should scope workflows by folder path so mobile edits do not trigger backend runs unnecessarily.