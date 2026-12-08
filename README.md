# CobroSeguro — Showcase

**Real-time, privacy-first payment alert assistant for small retail merchants in Peru.**

> **Important Disclaimer**: CobroSeguro is an independent merchant assistance tool. It **does not move money, hold funds, access banking APIs, or certify financial transactions**.

---

## 1. The Business Problem
In Peruvian micro-businesses and local markets, customers pay via **Yape** directly to the business owner's phone. When the owner steps away or works with counter staff, sellers must repeatedly ask the owner to check their phone—creating friction, delays, and security risks if a personal banking device is shared.

## 2. Value Proposition
CobroSeguro enables an authorized seller's Android device to receive **instant visual and Spanish voice (Text-to-Speech) payment alerts** the moment the owner's phone receives a Yape payment notification—without sharing banking credentials, without transaction commissions, and without exposing customer personal data.

## 3. Demonstrated Capabilities (`0.3.0-poc003` Experimental Milestone)
- **Single Android App, Role-Based Experience**: `Owner` (capture & synchronization) and `Seller` (alerts & history) roles in one Material 3 application.
- **Autonomous Background Capture & Sync**: Official Android `NotificationListenerService` + transactional local persistence + `WorkManager` background synchronization.
- **Lockscreen & Background Delivery**: Multi-channel delivery combining low-latency WebSocket Realtime (foreground) and **FCM HTTP v1** data-only push notifications (background/closed/locked), with persistent cross-channel deduplication.
- **Privacy by Design**: Raw notification text, customer names, OTPs, and verification codes are discarded before persistence or network transmission; lockscreen amount hiding is enabled by default, with an independent opt-in for lockscreen voice announcements.
- **Offline-First Spanish Voice Alerts**: Configurable per role using Android's native `TextToSpeech` engine.

## 4. High-Level Architecture & Stack
- **Mobile**: Kotlin, Jetpack Compose (Material 3), Room, WorkManager, Kotlin Coroutines, Android `TextToSpeech`.
- **Backend**: Supabase (Auth, PostgreSQL with Row Level Security, Edge Functions, Realtime).
- **Push Delivery**: Firebase Cloud Messaging (HTTP v1, server-resolved recipients — no public topics).

See [Conceptual Architecture Overview](docs/architecture-overview.md) for the high-level data flow.

## 5. Experimental Verification Highlights
- **Automated Test Suites**: `43/43` Android unit tests, `18/18` Edge Function tests, `19/19` PostgreSQL RLS security assertions (`pgTAP`), Android Lint & APK builds passing.
- **Physical 2-Device E2E**: Verified on Android 15 and Android 16 devices with apps closed, screens locked, and no USB connection—achieving `< 2.1 s` capture-to-server ingestion and `< 200 ms` server-to-FCM dispatch in observed trials.

## 6. Product Status & Authorship
- **Status**: Active private development (experimental Phase 2B complete; transitioning toward guided merchant onboarding and controlled pilot). Source code is proprietary and maintained in a private repository.
- **Author & Copyright Holder**: **Oscar Martin Paredes Morales**
- **AI-Assisted Development**: Built with the assistance of AI coding agents under human architectural direction, security review, and physical validation.
- **Language**: [Español](README.es.md)
