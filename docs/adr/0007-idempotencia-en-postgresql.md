# ADR-0007: Idempotencia en PostgreSQL en lugar de Redis

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Requerimientos relacionados:** RF-CHK-05, RF-CHK-08, RF-PAY-01, RF-PAY-02, RNF-06, RNF-08
- **Detalle del flujo:** `docs/02-modelo-datos.md`, decisión 2.5 y tabla `idempotency_keys`

## Contexto

`POST /checkout` crea un pedido cada vez que se llama, así que no es idempotente por naturaleza. Las peticiones repetidas son inevitables: doble clic, reintentos de la red móvil, timeouts. El caso más peligroso es cuando el servidor creó el pedido pero la respuesta se perdió, y el cliente reintenta sin saber si funcionó.

El estándar de la industria es el header `Idempotency-Key`: el cliente envía una clave única por intento, y el servidor guarda la respuesta asociada a esa clave para devolverla en los reintentos. Hay que decidir dónde guardar las claves.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| Redis (`SET key NX EX`) | Muy rápido; expiración automática; ya está en el stack por BullMQ | Redis y PostgreSQL son sistemas separados, sin una transacción común: si el proceso muere entre el `COMMIT` del pedido y la escritura en Redis, el reintento crea un **segundo pedido** |
| Redis como primera capa + índice único en PostgreSQL | Rapidez de Redis y garantía final en la base de datos | Dos mecanismos que mantener y sincronizar para el mismo problema |
| **Tabla `idempotency_keys` en PostgreSQL** | La clave y el pedido se guardan en la **misma transacción**: o los dos, o ninguno | Hay que limpiar las claves vencidas con un job; algo más lenta que Redis |

## Decisión

Las claves se guardan en la tabla **`idempotency_keys` de PostgreSQL**, dentro de la misma transacción que crea el pedido. Redis se usa solo para BullMQ.

Reglas:

- Angular genera la clave (UUID) **por intento de compra** y la envía en el header `Idempotency-Key`. Sin clave, la API responde `400`.
- Se registra con `INSERT ... ON CONFLICT DO NOTHING`, que verifica e inserta en un solo paso atómico. Si otra petición con la misma clave está en curso, PostgreSQL hace esperar a la segunda; si espera más de 5 segundos (`lock_timeout`), la API responde `409` con `Retry-After`.
- Misma clave con un body distinto (SHA-256 del body normalizado): `422`.
- **Se guardan las respuestas definitivas** (`2xx` y `4xx`) y **nunca las transitorias** (`5xx`, timeouts), para que el cliente pueda reintentar después de un fallo del servidor. Como un `4xx` revierte la transacción del pedido, esa respuesta se guarda en una segunda transacción corta.
- La clave incluye a su dueño (`owner_id`: usuario o invitado), para que nadie lea la respuesta de otro adivinando una clave.
- Las claves vencen a las 24 horas y un job diario de BullMQ las borra.

La idempotencia se complementa con otras tres capas, cada una para un caso distinto:

| Caso | Protección |
| --- | --- |
| Dos pestañas con claves distintas sobre el mismo carrito | `orders.cart_id` con índice único parcial: un pedido activo por carrito |
| Reintento de la llamada a Stripe | Clave de idempotencia propia de Stripe: un solo cargo |
| Webhooks repetidos | `payment_webhook_events.provider_event_id` único |

## Consecuencias

**Positivas**
- **No hay ventana de desincronización**: si algo falla a mitad de camino, PostgreSQL revierte la transacción completa, la clave desaparece con ella y el reintento empieza limpio.
- Un solo mecanismo, fácil de razonar y de probar con tests e2e de peticiones duplicadas y concurrentes (RNF-08).
- Sin infraestructura nueva.

**Negativas y riesgos**
- Las llamadas externas (como Stripe) **no pueden ir dentro de esa transacción**, porque la mantendrían abierta varios segundos con la fila bloqueada. El pago se crea en un paso aparte, `POST /orders/{id}/payment`, protegido por la clave de idempotencia de Stripe.
- Hace falta el job de limpieza de claves vencidas.
- Cada checkout hace una escritura extra en PostgreSQL. Con el volumen esperado es irrelevante.

**Cuándo revisar esta decisión**
- Si la idempotencia se necesita en operaciones que no escriben en PostgreSQL. Ahí la transacción común no existe y Redis vuelve a ser la opción razonable.
