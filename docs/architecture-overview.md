# Conceptual Architecture Overview — CobroSeguro

## High-Level Flow
1. **Local Detection (Owner Device)**: Android's official `NotificationListenerService` observes incoming notifications exclusively from the target payment app after explicit user consent and package signature verification.
2. **Privacy-Preserving Extraction**: A deterministic parser extracts only the integer amount in cents, currency, and technical timestamp—immediately discarding payer names, raw notification text, OTPs, and verification codes.
3. **Transactional Persistence & Outbox**: Events are stored atomically with an outbox entry and queued for automatic background synchronization via `WorkManager`.
4. **Authenticated Server Ingestion & Isolation**: The backend validates the caller's JWT, active business membership, and device authorization, persisting events under strict PostgreSQL Row Level Security (RLS) multi-tenant isolation.
5. **Dual-Channel Distribution (Seller Devices)**:
   - **Foreground**: Supabase Realtime streams new notices directly to the active seller UI.
   - **Background / Locked**: Server-resolved FCM HTTP v1 data-only messages wake the seller client to display native notifications and optional Spanish TTS voice announcements.
6. **Client Deduplication & Freshness**: A persistent deduplicator prevents duplicate alerts across Realtime and FCM, while a freshness window ensures delayed historical recoveries do not speak as brand-new payments.
