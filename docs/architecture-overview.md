# Resumen Conceptual de Arquitectura — CobroSeguro

*(Summary in English at the bottom of this document.)*

## Flujo de Alto Nivel
1. **Detección local (Propietario)**: El servicio oficial `NotificationListenerService` de Android observa avisos entrantes únicamente del paquete objetivo tras consentimiento explícito y verificación de firma.
2. **Extracción con privacidad por diseño**: Un analizador determinista extrae solo el importe en céntimos enteros, moneda y marca temporal técnica, descartando inmediatamente nombres de pagadores, texto bruto, OTP y códigos de verificación.
3. **Persistencia transaccional y Outbox**: Los eventos se guardan atómicamente junto con una entrada en cola para sincronización automática en segundo plano mediante `WorkManager`.
4. **Ingestión autenticada y aislamiento multi-negocio**: El backend valida identidad, membresía activa y dispositivo autorizado antes de persistir bajo políticas Row Level Security (RLS) en PostgreSQL.
5. **Distribución multicanal (Vendedor)**:
   - **Primer plano**: Supabase Realtime transmite nuevos avisos en vivo.
   - **Segundo plano / Pantalla bloqueada**: FCM HTTP v1 (`data-only`, resuelto en servidor sin tópicos públicos) despierta al cliente vendedor para mostrar la notificación nativa y anunciar por voz TTS en español.
6. **Deduplicación y frescura**: Un deduplicador persistente evita alertas duplicadas entre Realtime y FCM, mientras una ventana de frescura impide que recuperaciones tardías se anuncien como cobros recién llegados.

---

*(EN) High-level overview: CobroSeguro combines Android `NotificationListenerService` provenance-checked capture, Room + WorkManager transactional outbox sync, Supabase PostgreSQL RLS isolation, and dual-channel delivery (Realtime + FCM HTTP v1 data-only) with persistent cross-channel deduplication and privacy-first lockscreen controls.*
