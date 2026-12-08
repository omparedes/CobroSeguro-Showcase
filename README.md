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
  <code>Estado: MVP-001 & Rediseño Visual Material 3</code> · <code>Kotlin & Jetpack Compose</code> · <code>Supabase & PostgreSQL RLS</code> · <code>FCM HTTP v1</code>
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

## 3. Galería de Pantallas Reales (Material 3)

Capturas reales tomadas directamente en dispositivos físicos **Android 16 (Propietario)** y **Android 15 (Vendedor)**, sin datos personales ni credenciales expuestas:

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/owner-home.png" alt="Inicio Propietario" width="220"/><br/>
      <sub><strong>Inicio Propietario</strong><br/>Resumen diario, estado de captura y último cobro con voz</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/seller-alerts.png" alt="Avisos Vendedor" width="220"/><br/>
      <sub><strong>Avisos Vendedor</strong><br/>Alertas recibidas, estado Realtime/Push/Voz e historial</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/owner-history.png" alt="Historial de Cobros" width="220"/><br/>
      <sub><strong>Historial de Cobros</strong><br/>Registro en céntimos con filtros de sincronización</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/onboarding-welcome.png" alt="Asistente Paso 1 Bienvenida" width="220"/><br/>
      <sub><strong>Asistente · Paso 1: Rol y Modalidad</strong><br/>Elección simple entre Propietario (local o equipo) y Vendedor</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/onboarding-background.png" alt="Asistente Paso 6 Segundo Plano" width="220"/><br/>
      <sub><strong>Asistente · Paso 6: Segundo Plano y Batería</strong><br/>Guía adaptada por fabricante (ej. Xiaomi / HyperOS)</sub>
    </td>
  </tr>
</table>

---

## 4. Cómo funciona y Guía de Configuración

### Flujo operativo diario (en 4 pasos)
1. **Recepción en el celular del dueño**: Cuando llega una notificación oficial de pago Yape, CobroSeguro valida su procedencia y extrae únicamente el importe y la hora técnica (descartando nombres de clientes y texto completo).
2. **Anuncio local inmediato**: Si el propietario activó el altavoz, el teléfono anuncia el monto en español al instante mediante voz offline (`TextToSpeech`).
3. **Sincronización automática**: En modalidad con equipo, el cobro se guarda localmente y se envía de forma autenticada a la nube sin intervención manual.
4. **Alerta al vendedor**: Cada vendedor autorizado recibe la notificación visual y el anuncio por voz en su propio celular, incluso con la app cerrada y la pantalla bloqueada.

### Instalación y configuración inicial (MVP-001)
> **Estado de distribución**: CobroSeguro se encuentra actualmente en **piloto privado controlado**. La distribución pública en Google Play se habilitará en una etapa posterior tras completar las validaciones prolongadas.

Al abrir la aplicación por primera vez, un **asistente guiado paso a paso** configura el teléfono sin requerir conocimientos técnicos:
1. **Elección de rol y modalidad**: Selecciona **Soy propietario** (*Solo en este celular* o *Con vendedores remotos*) o **Soy vendedor** (solo recepción de alertas, sin necesidad de tener Yape instalado).
2. **Privacidad y consentimiento**: Explica claramente qué información se lee (solo avisos de Yape) y qué se descarta (datos personales y códigos).
3. **Acceso a avisos** *(solo Propietario)*: Abre directamente el ajuste de Android correspondiente e incluye ayuda visual para equipos con restricciones adicionales como Xiaomi / HyperOS.
4. **Cuenta y negocio** *(solo modalidad remota)*: Permite iniciar sesión y vincular el celular al comercio autorizado. *(La vinculación rápida mediante código QR llegará en `MVP-002`.)*
5. **Segundo plano y batería**: Detecta el fabricante del dispositivo y guía los ajustes recomendados (*Sin restricciones* / *Inicio automático*) para evitar cierres del sistema.
6. **Alertas, voz y privacidad**: Configura notificaciones visuales, locución por voz, vibración y si deseas ocultar el monto en pantalla bloqueada, con botón de prueba de voz inmediata.
7. **Comprobación final**: Muestra un resumen visual del estado de cada requisito antes de pasar a la operación diaria.

---

## 5. Arquitectura Conceptual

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

## 6. Stack Tecnológico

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

## 7. Resultados Experimentales Verificados (`MVP-001`)

- **Pruebas automatizadas (`88/88 PASS`)**:
  - `51/51` pruebas unitarias Android (`testDebugUnitTest`, incluyendo Robolectric, Room y lógica de onboarding).
  - `18/18` pruebas de Edge Functions (`node --test`).
  - `19/19` aserciones de seguridad PostgreSQL RLS (`pgTAP`).
  - `lintDebug`, `assembleDebug` y `assembleDebugAndroidTest` exitosos.
- **Validación física en 2 dispositivos (Android 15 y Android 16)**:
  - **6 cobros exitosos** confirmados por el propietario en la jornada de cierre `PoC-003C`.
  - **3 cobros autónomos** correlacionados individualmente con aplicaciones cerradas, pantallas bloqueadas, sin conexión USB y locución TTS en ambos celulares, registrando latencias de captura a PostgreSQL de **`2012 ms`**, **`1202 ms`** y **`771 ms`** (promedio aproximado: **`1.33 s`**).
  - Recepción visual y por voz comprobada con pantallas bloqueadas y deduplicación sin duplicados entre Realtime y FCM.
  - Regresión posterior de onboarding y rediseño visual Material 3 validada directamente en dispositivos físicos.

> *Nota metodológica*: Estas mediciones corresponden a pruebas experimentales controladas en dos dispositivos reales y no constituyen una garantía estadística de disponibilidad comercial. Las latencias de captura a PostgreSQL miden la persistencia en servidor, distinta de la latencia total hasta el dispositivo vendedor.

---

## 8. Estado del Producto y Hoja de Ruta

- **Completado**:
  - Núcleo local y validación de procedencia (`PoC-001B`), sincronización Supabase + Realtime (`PoC-002`), distribución push FCM HTTP v1 + voz configurable (`PoC-003C`).
  - Asistente guiado de configuración inicial sin conocimientos técnicos y rediseño visual Material 3 (`MVP-001`).
- **En progreso / Próximos hitos**:
  - Vinculación segura de vendedores mediante invitaciones QR temporales (`MVP-002`).
  - Seguridad operativa en caja y control atómico de avisos (`MVP-003`).
  - Pruebas prolongadas de jornada completa (`1 h / 8 h / 24 h`) y piloto controlado con comerciantes (`MVP-005`).

---

## 9. Autoría y Propiedad Intelectual

- **Creador y titular**: **Oscar Martin Paredes Morales** — desarrollado en **Lima, Perú**.
- **Desarrollo asistido por IA**: Construido con asistencia de agentes de inteligencia artificial bajo dirección arquitectónica, revisión de seguridad y validación física humana.
- **Licencia**: **Software Propietario — Todos los derechos reservados** ([LICENSE](LICENSE)). El código fuente, esquema SQL, parser y lógica de sincronización se mantienen en un repositorio privado.
