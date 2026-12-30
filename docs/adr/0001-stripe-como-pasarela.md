# ADR-0001: Stripe como pasarela de pagos

- **Estado:** Aceptada
- **Fecha:** 2026-12-15
- **Requerimientos relacionados:** RF-PAY-01 a 08, RF-CHK-05, RF-CRE-10, RNF-03, RNF-13

## Contexto

kipu-commerce necesita cobrar con tarjeta de crédito y débito en línea (RF-PAY-01). La pasarela debe permitir:

- Probar el flujo completo **sin dinero real**: pagos exitosos, rechazados, que requieren autenticación 3D Secure y reembolsos.
- Confirmar los pagos por **webhooks firmados**, porque un pedido nunca debe marcarse como pagado solo porque el frontend lo diga (RF-PAY-02, RN-08).
- Evitar cobros duplicados con **claves de idempotencia** (RF-CHK-05).
- Mantener los datos de tarjeta fuera del sistema para no cargar con el cumplimiento PCI (RNF-03).
- Ofrecer buena documentación y SDK para Node.js.

La tienda es ecuatoriana, lo que abre la pregunta de si conviene una pasarela local.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| **Stripe** | Modo prueba completo con tarjetas de prueba para cada escenario; webhooks firmados; idempotencia nativa; reembolsos por API; enlaces de pago; documentación y SDK de referencia en la industria | No está disponible para empresas registradas en Ecuador |
| PayPhone / Kushki (locales) | Pensadas para comercios ecuatorianos; liquidación local | Menos documentación pública y entornos de prueba más limitados |
| PayPal | Muy conocido por los compradores | Flujo de redirección menos integrado al checkout; una experiencia de desarrollo menos uniforme |

## Decisión

Se usa **Stripe**, con Payment Intents para el cobro con tarjeta y webhooks para confirmar el pago. Durante el desarrollo funciona en **modo prueba**.

Stripe queda detrás de la interfaz `PaymentGateway` (`apps/api/src/integrations/payments/`), con `StripeGateway` como primera implementación (RF-PAY-06, RNF-13). Ningún módulo de dominio importa el SDK de Stripe directamente.

## Consecuencias

**Positivas**
- Todo el ciclo de pago se puede probar sin una cuenta comercial activa ni dinero real.
- Los webhooks firmados, la idempotencia y los reembolsos vienen resueltos por la plataforma; el trabajo propio se concentra en integrarlos bien (tabla `payment_webhook_events`, decisión 2.5 del modelo de datos).
- Los datos de tarjeta nunca pasan por la API de kipu-commerce, así que el alcance PCI es mínimo.

**Negativas y riesgos**
- **Stripe no acepta comercios registrados en Ecuador.** Para cobrar dinero real con un comercio registrado en Ecuador habrá que integrar una pasarela local antes de salir a producción. Esta es la razón principal de la abstracción `PaymentGateway`: agregar `PayPhoneGateway` o `KushkiGateway` no debería tocar `orders`, `checkout` ni `credit`.
- Las tarifas de Stripe se cobran en dólares y por transacción; no aplican mientras se use solo el modo prueba.

**Cuándo revisar esta decisión**
- Antes de salir a producción con un comercio ecuatoriano: se escribe un nuevo ADR para la pasarela local, que reemplazaría o complementaría a este.
