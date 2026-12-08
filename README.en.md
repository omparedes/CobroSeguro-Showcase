<p align="center">
  <img src="assets/branding/cobroseguro-banner.svg" alt="CobroSeguro — Tus cobros, estés donde estés." width="100%"/>
</p>

<p align="center">
  <strong>Your payments, wherever you are.</strong> *(Tus cobros, estés donde estés.)*
</p>

<p align="center">
  <a href="README.md">🇪🇸 Español</a> · <strong>🇺🇸 English</strong>
</p>

<p align="center">
  <code>Status: Experimental Phase 2B Complete (v0.3.0-poc003)</code> · <code>Kotlin & Jetpack Compose</code> · <code>Supabase & PostgreSQL RLS</code> · <code>FCM HTTP v1</code>
</p>

---

**CobroSeguro** is a proprietary Android platform built for small retail merchants in Peru who accept **Yape** payments. It enables instant native visual notifications and Spanish Text-to-Speech (TTS) payment announcements on both the business owner's phone and authorized seller devices—without sharing banking credentials or charging per-transfer commissions.

> **Important Disclaimer**: CobroSeguro is an independent merchant assistance tool. **It does not move money, hold funds, access banking APIs, or certify financial transactions.**

---

## 1. Business Problem

In neighborhood shops, market stalls, and counter-based small businesses:
- **Risk of forged payment screenshots**: visually inspecting a customer's phone screen during rush hours is slow and error-prone.
- **Owner absence or multi-counter operations**: when the owner steps away or manages multiple stalls, staff must repeatedly ask the owner to verify incoming payments.
- **Risk of sharing the primary banking phone**: handing over a phone logged into a mobile wallet exposes the merchant's funds.

---

## 2. Value Proposition & Modes

| Mode | Operational Description | Key Benefit |
| :--- | :--- | :--- |
| **Solo Merchant** | The owner's phone detects official incoming payment notifications, validates package provenance, and records integer-cent amounts locally. | Clean local ledger free of promotional noise or raw PII. |
| **Merchant with Voice Speaker** | Each valid payment is spoken aloud in Spanish via `TextToSpeech`, including lockscreen support when explicitly enabled by the user. | Hands-free confirmation while serving customers. |
| **Owner + Remote Sellers** | Captured events sync automatically to Supabase and fan out via Realtime + FCM HTTP v1 to authorized seller devices. | Sellers confirm payments instantly without touching the owner's phone. |

---

## 3. Conceptual Architecture

<p align="center">
  <img src="assets/architecture/cobroseguro-architecture.svg" alt="CobroSeguro Conceptual Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
    Y["Yape Notification"] --> O["Owner Android App\n(Authorized Capture)"]
    O -->|"Local Persistence + TTS"| L["Room + Outbox"]
    L -->|"WorkManager"| S["Supabase Backend\n(Authenticated Ingestion)"]
    S --> DB["PostgreSQL + RLS\n(Multi-Tenant Isolation)"]
    S -->|"Foreground"| RT["Supabase Realtime"]
    S -->|"Background / Closed"| FCM["FCM HTTP v1\n(Data-only)"]
    RT --> V["Seller Android App\n(Deduplication)"]
    FCM --> V
    V --> N["Native Notification + Spanish TTS"]
```

### Conceptual Event Sequence

```mermaid
sequenceDiagram
    participant Yape as Yape Notification
    participant Owner as Owner Android
    participant Supa as Supabase (Auth + RLS + DB)
    participant FCM as FCM HTTP v1
    participant Seller as Seller Android

    Yape->>Owner: Posts payment notification
    Owner->>Owner: Verifies provenance, extracts integer cents, discards PII
    Owner->>Supa: Authenticated sync (Outbox / WorkManager)
    Supa->>Supa: Validates JWT, membership, device & idempotency
    par Foreground
        Supa-->>Seller: Realtime stream event
    and Background / App closed
        Supa->>FCM: Data-only message to authorized devices
        FCM-->>Seller: Wakes messaging service
    end
    Seller->>Seller: Deduplicates, applies privacy rules & speaks TTS
```

See [Conceptual Architecture Overview](docs/architecture-overview.md) for privacy and design highlights.

---

## 4. Tech Stack

| Technology | Role in CobroSeguro |
| :--- | :--- |
| **Kotlin + Android SDK** | Primary language for the single client app (`minSdk 29`, `targetSdk 36`) supporting Owner and Seller roles. |
| **Jetpack Compose (Material 3)** | Role-based declarative UI, notification/voice preferences, and guided setup. |
| **Room** | Transactional local persistence (`payment_events`, `outbox_events`, cached remote notices). |
| **WorkManager** | Resilient background sync queue with exponential backoff and periodic recovery. |
| **Android TextToSpeech** | Spanish amount announcements (offline-preferred) with independent lockscreen controls. |
| **Supabase (Auth + Edge Functions + Realtime)** | User authentication, server-side authenticated ingestion, and foreground streaming. |
| **PostgreSQL + RLS** | Strict multi-business isolation and server-side idempotency. |
| **Firebase Cloud Messaging (HTTP v1)** | Server-resolved `data-only` push delivery for background, closed-app, and locked-screen states. |
| **GitHub Actions** | Automated CI running Android unit tests, lint, debug builds, and Edge Function tests. |

---

## 5. Verified Experimental Results (`v0.3.0-poc003`)

- **Automated Test Suites (`80/80 PASS`)**:
  - `43/43` Android unit tests (`testDebugUnitTest`, including Robolectric and Room).
  - `18/18` Supabase Edge Function tests (`node --test`).
  - `19/19` PostgreSQL RLS security assertions (`pgTAP`).
  - `lintDebug`, `assembleDebug`, and `assembleDebugAndroidTest` passing.
- **Physical 2-Device E2E Validation (Android 15 & Android 16)**:
  - **6 successful transfers** confirmed by the owner during the final validation run.
  - **3 autonomous transfers** individually correlated with closed apps, locked screens, no USB connection, and TTS voice on both phones—recording capture-to-PostgreSQL ingestion latencies of **`2012 ms`**, **`1202 ms`**, and **`771 ms`** (approx. **`1.33 s`** average).
  - Visual and voice reception verified on locked screens with zero Realtime/FCM duplicates.

> *Methodological note*: These metrics come from controlled experimental trials on two physical devices and do not constitute a statistical SLA for commercial availability. Capture-to-PostgreSQL latency measures server persistence, distinct from end-to-end delivery latency to the seller device.

---

## 6. Product Status & Roadmap

- **Completed**: Local core & package provenance (`PoC-001B`), Supabase sync & Realtime (`PoC-002`), FCM HTTP v1 push + configurable voice + autonomous stabilization (`PoC-003C`).
- **In Progress / Upcoming Milestones**:
  - Guided, non-technical merchant onboarding wizard (`MVP-001`).
  - Temporary QR invitations for secure seller device linking (`MVP-002`).
  - Counter-level operational safety and atomic alert handling (`MVP-003`).
  - Full-day (`1h / 8h / 24h`) stability runs and controlled merchant pilot (`MVP-005`).

---

## 7. Authorship & Intellectual Property

- **Creator & Copyright Holder**: **Oscar Martin Paredes Morales** — developed in **Lima, Peru**.
- **AI-Assisted Development**: Built with assistance from AI coding agents under human architectural direction, security review, and physical testing.
- **License**: **Proprietary Software — All Rights Reserved** ([LICENSE](LICENSE)). Application source code, SQL schema, parser, and sync implementation are maintained in a private repository.
