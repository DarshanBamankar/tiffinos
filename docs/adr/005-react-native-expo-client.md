# ADR-005: React Native (Expo) for Mobile Client

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

TiffinOS is a mobile-first product used by owners throughout the day—often between cooking and deliveries—and is expected to evolve toward push-to-talk voice and eventually investigate hands-free wake-word interaction on both Android and iOS. Core business logic must remain decoupled from any single device or OS.

## Options Considered

1. **Mobile-first React Web / PWA:** Fastest path to V1 and zero app-store friction, but standard PWAs cannot reliably support always-on background wake-word detection on Android/iOS and offer weaker native audio/background control.
2. **Separate native apps (Kotlin + Swift):** Maximum OS capability, but doubles frontend engineering effort for a solo founder.
3. **React Native with Expo (TypeScript):** Single cross-platform TypeScript codebase, true native mobile UX, and a viable path to native audio/background modules later while keeping all business logic in the backend API.

## Decision

We will adopt **Option 3: React Native (Expo, TypeScript)** from day one as a thin client consuming our backend REST API, built after the core backend engine is validated.

## Consequences

- **Positive:** True Android/iOS UX from one codebase; stronger long-term runway for native audio recording and wake-word R&D without a client rewrite.
- **Negative / Risk:** Higher build/release overhead than deploying a web URL. Expo Go is sufficient for V1 CRUD screens, but custom native audio or wake-word modules later will require an **Expo Development Build** (and native build tooling).