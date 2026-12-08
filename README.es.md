# CobroSeguro — Showcase

**Asistente de avisos de cobro en tiempo real y con privacidad por diseño para pequeños comercios en el Perú.**

> **Aviso importante**: CobroSeguro es una herramienta independiente de apoyo operativo. **No mueve dinero, no custodia fondos, no accede a APIs bancarias y no certifica operaciones financieras.**

---

## 1. Problemática Comercial
En bodegas, puestos de mercado y pequeños comercios del Perú, los clientes pagan con **Yape** directamente al celular del dueño. Cuando el dueño no está frente al mostrador o trabaja con vendedores, el personal debe consultar constantemente si el pago llegó, generando demoras o riesgos al compartir un teléfono con acceso bancario.

## 2. Propuesta de Valor
CobroSeguro permite que los celulares autorizados de los vendedores reciban **alertas visuales y anuncios por voz en español (Text-to-Speech)** en segundos cuando ingresa un cobro en el teléfono del propietario, sin compartir credenciales bancarias, sin comisiones por transferencia y sin almacenar datos personales de los clientes.

## 3. Funcionalidades Demostradas (`0.3.0-poc003` Experimental)
- **Aplicación Android única con roles**: `Propietario` (captura y sincronización) y `Vendedor` (avisos e historial) en una interfaz Material 3.
- **Captura y sincronización autónoma**: basada en `NotificationListenerService` oficial de Android, persistencia transaccional local y `WorkManager`.
- **Entrega en segundo plano y pantalla bloqueada**: combinación de Realtime (primer plano) y notificaciones push **FCM HTTP v1** (segundo plano, app cerrada y pantalla bloqueada), con deduplicación persistente entre canales.
- **Privacidad por diseño**: descarte de texto bruto, nombres de pagadores, OTP y códigos de verificación antes de persistir o sincronizar; ocultación de importe en pantalla bloqueada activada por defecto y control independiente para voz bloqueada.
- **Locución por voz en español**: configurable por rol usando `TextToSpeech` nativo (preferencia offline).

## 4. Arquitectura Conceptual y Stack
- **Móvil**: Kotlin, Jetpack Compose (Material 3), Room, WorkManager, Coroutines, Android `TextToSpeech`.
- **Backend**: Supabase (Auth, PostgreSQL con Row Level Security, Edge Functions, Realtime).
- **Push**: Firebase Cloud Messaging (HTTP v1, resolución de destinatarios en servidor sin tópicos públicos).

Ver [Resumen Conceptual de Arquitectura](docs/architecture-overview.md).

## 5. Resultados Experimentales Verificados
- **Pruebas automatizadas**: `43/43` unitarias Android, `18/18` Edge Functions, `19/19` aserciones de seguridad RLS (`pgTAP`), Lint y compilación exitosos.
- **Validación física en 2 dispositivos**: comprobada en Android 15 y Android 16 con aplicaciones cerradas, pantallas bloqueadas y sin conexión USB, registrando latencias observadas `< 2.1 s` (captura a servidor) y `< 200 ms` (despacho FCM) en las pruebas correlacionadas.

## 6. Estado del Producto y Autoría
- **Estado**: Desarrollo privado activo (Fase 2B experimental completada; preparando piloto controlado e incorporación guiada). El código fuente es propietario y reside en un repositorio privado.
- **Autor y titular**: **Oscar Martin Paredes Morales**
- **Desarrollo asistido por IA**: Construido con asistencia de agentes de inteligencia artificial bajo dirección arquitectónica, revisión de seguridad y validación física humana.
- **Idioma**: [English](README.md)
