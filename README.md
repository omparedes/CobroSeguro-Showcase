<p align="center">
  <img src="assets/branding/cobroseguro-banner.svg" alt="CobroSeguro — Tus cobros, estés donde estés." width="100%"/>
</p>

<p align="center">
  <strong>Tus cobros, estés donde estés.</strong>
</p>

<p align="center">
  <strong>🇪🇸 Español</strong> · <a href="README.en.md">🇺🇸 English</a>
</p>

<p align="center">
  <code>Estado: Fase 2B Experimental Completada (v0.3.0-poc003)</code> · <code>Kotlin & Jetpack Compose</code> · <code>Supabase & PostgreSQL RLS</code> · <code>FCM HTTP v1</code>
</p>

---

**CobroSeguro** es una plataforma Android de software propietario diseñada para pequeños comerciantes del Perú que reciben pagos con **Yape**. Permite confirmar cobros al instante mediante notificaciones nativas y locución por voz en español (`TextToSpeech`), tanto en el celular del dueño como en los dispositivos autorizados de sus vendedores, sin compartir credenciales bancarias ni cobrar comisiones por transferencia.

> **Aviso importante**: CobroSeguro es una herramienta independiente de apoyo operativo. **No mueve dinero, no custodia fondos, no accede a APIs bancarias y no certifica operaciones financieras.**

---

## 1. Problema de Negocio

En bodegas, puestos de mercado y comercios con atención en mostrador:
- **Riesgo de comprobantes falsos**: mostrar una captura de pantalla adulterada en el celular del cliente dificulta la verificación rápida en horas punta.
- **Ausencia del propietario o múltiples puntos**: cuando el dueño administra varios establecimientos o no está junto al vendedor, el personal debe llamarlo o pedirle su teléfono para confirmar cada pago.
- **Riesgo de compartir el dispositivo principal**: dejar el celular con la billetera bancaria en manos de terceros expone la cuenta del negocio.

---

## 2. Propuesta de Valor y Modalidades

| Modalidad | Descripción operativa | Beneficio clave |
| :--- | :--- | :--- |
| **Comerciante individual** | El dueño recibe la notificación oficial en su teléfono, se valida la procedencia del paquete y queda un historial local ordenado en céntimos. | Registro inmediato sin mezclar promociones ni texto personal. |
| **Comerciante con altavoz** | Cada cobro válido se anuncia automáticamente en voz alta en español (*"Cobro recibido..."*), incluso con la pantalla bloqueada si el usuario lo autoriza. | Confirmación manos libres mientras atiende al cliente. |
| **Propietario con vendedores remotos** | Los cobros capturados se sincronizan automáticamente a Supabase y se distribuyen por Realtime + FCM HTTP v1 a los celulares autorizados de sus vendedores. | Los vendedores confirman cobros al instante sin tocar el teléfono del dueño. |

---

## 3. Arquitectura Conceptual

<p align="center">
  <img src="assets/architecture/cobroseguro-architecture.svg" alt="Arquitectura Conceptual de CobroSeguro" width="100%"/>
</p>

```mermaid
flowchart LR
    Y["Notificación Yape"] --> O["Android Propietario\n(Captura Autorizada)"]
    O -->|"Persistencia local + TTS"| L["Room + Outbox"]
    L -->|"WorkManager"| S["Backend Supabase\n(Ingestión Autenticada)"]
    S --> DB["PostgreSQL + RLS\n(Aislamiento Multi-negocio)"]
    S -->|"Primer plano"| RT["Supabase Realtime"]
    S -->|"Segundo plano / Cerrada"| FCM["FCM HTTP v1\n(Data-only)"]
    RT --> V["Android Vendedor\n(Deduplicación)"]
    FCM --> V
    V --> N["Notificación Nativa + Voz TTS"]
```

### Flujo conceptual por evento

```mermaid
sequenceDiagram
    participant Yape as Notificación Yape
    participant Owner as Android Propietario
    participant Supa as Supabase (Auth + RLS + DB)
    participant FCM as FCM HTTP v1
    participant Seller as Android Vendedor

    Yape->>Owner: Publica aviso de cobro
    Owner->>Owner: Valida procedencia, extrae importe (céntimos) y descarta PII
    Owner->>Supa: Sincronización autenticada (Outbox / WorkManager)
    Supa->>Supa: Verifica JWT, membresía, dispositivo e idempotencia
    par Primer plano
        Supa-->>Seller: Evento Realtime
    and Segundo plano / App cerrada
        Supa->>FCM: Mensaje data-only a dispositivos autorizados
        FCM-->>Seller: Despierta servicio de mensajería
    end
    Seller->>Seller: Deduplica, aplica privacidad y anuncia por TTS
```

Ver [Resumen Conceptual de Arquitectura](docs/architecture-overview.md) para más detalles de diseño y privacidad.

---

## 4. Stack Tecnológico

| Tecnología | Función dentro de CobroSeguro |
| :--- | :--- |
| **Kotlin + Android SDK** | Lenguaje principal de la app cliente única (`minSdk 29`, `targetSdk 36`) para roles Propietario y Vendedor. |
| **Jetpack Compose (Material 3)** | Interfaz declarativa por rol, configuración de preferencias y flujo guiado. |
| **Room** | Persistencia local transaccional (`payment_events`, `outbox_events`, historial remoto cacheado). |
| **WorkManager** | Cola resiliente en segundo plano con reintentos exponenciales y recuperación periódica. |
| **Android TextToSpeech** | Locución de importes en español (preferencia offline) con control independiente en pantalla bloqueada. |
| **Supabase (Auth + Edge Functions + Realtime)** | Autenticación de usuarios, ingestión autenticada en servidor y streaming en primer plano. |
| **PostgreSQL + RLS** | Aislamiento estricto multi-negocio e idempotencia por evento. |
| **Firebase Cloud Messaging (HTTP v1)** | Despacho `data-only` hacia destinatarios autorizados en segundo plano, app cerrada o pantalla bloqueada. |
| **GitHub Actions** | Integración continua automática para pruebas unitarias, lint y compilación. |

---

## 5. Resultados Experimentales Verificados (`v0.3.0-poc003`)

- **Pruebas automatizadas (`80/80 PASS`)**:
  - `43/43` pruebas unitarias Android (`testDebugUnitTest`, incluyendo Robolectric y Room).
  - `18/18` pruebas de Edge Functions (`node --test`).
  - `19/19` aserciones de seguridad PostgreSQL RLS (`pgTAP`).
  - `lintDebug`, `assembleDebug` y `assembleDebugAndroidTest` exitosos.
- **Validación física en 2 dispositivos (Android 15 y Android 16)**:
  - **6 cobros exitosos** confirmados por el propietario en la jornada final de validación.
  - **3 cobros autónomos** correlacionados individualmente con aplicaciones cerradas, pantallas bloqueadas, sin conexión USB y locución TTS en ambos celulares, registrando latencias de captura a PostgreSQL de **`2012 ms`**, **`1202 ms`** y **`771 ms`** (promedio aproximado: **`1.33 s`**).
  - Recepción visual y por voz comprobada con pantallas bloqueadas y deduplicación sin duplicados entre Realtime y FCM.

> *Nota metodológica*: Estas mediciones corresponden a pruebas experimentales controladas en dos dispositivos reales y no constituyen una garantía estadística de disponibilidad comercial. Las latencias de captura a PostgreSQL miden la persistencia en servidor, distinta de la latencia total hasta el dispositivo vendedor.

---

## 6. Estado del Producto y Hoja de Ruta

- **Completado**: Núcleo local y validación de procedencia (`PoC-001B`), sincronización Supabase + Realtime (`PoC-002`), distribución push FCM HTTP v1 + voz configurable + estabilización autónoma (`PoC-003C`).
- **En progreso / Próximos hitos**:
  - Asistente guiado de configuración inicial sin conocimientos técnicos (`MVP-001`).
  - Vinculación segura de vendedores mediante invitaciones QR temporales (`MVP-002`).
  - Seguridad operativa en caja y control atómico de avisos (`MVP-003`).
  - Pruebas prolongadas de jornada completa (`1 h / 8 h / 24 h`) y piloto controlado con comerciantes (`MVP-005`).

---

## 7. Autoría y Propiedad Intelectual

- **Creador y titular**: **Oscar Martin Paredes Morales** — desarrollado en **Lima, Perú**.
- **Desarrollo asistido por IA**: Construido con asistencia de agentes de inteligencia artificial bajo dirección arquitectónica, revisión de seguridad y validación física humana.
- **Licencia**: **Software Propietario — Todos los derechos reservados** ([LICENSE](LICENSE)). El código fuente, esquema SQL, parser y lógica de sincronización se mantienen en un repositorio privado.
