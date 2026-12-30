# Modelo de datos — E-commerce B2C + B2B

Modelo de datos de PostgreSQL para las **etapas 1 (Fundaciones) y 2 (MVP de venta B2C)**, más un esbozo de las tablas de B2B y crédito (etapas 3 y 5) para que el diseño actual no las bloquee. Incluye el soporte de idiomas (español e inglés) del módulo I18N. Los nombres de tablas y campos están en inglés; las explicaciones, en español. Los IDs `RF-*`, `RN-*` y `RNF-*` remiten a `01-requerimientos.md`.

## Índice

1. [Convenciones](#1-convenciones)
2. [Decisiones de diseño](#2-decisiones-de-diseño)
3. [Enums](#3-enums)
4. [Identidad y cuentas (etapa 1)](#4-identidad-y-cuentas-etapa-1)
5. [Catálogo e inventario (etapa 2)](#5-catálogo-e-inventario-etapa-2)
6. [Carrito, cupones y envíos (etapa 2)](#6-carrito-cupones-y-envíos-etapa-2)
7. [Pedidos y pagos (etapa 2)](#7-pedidos-y-pagos-etapa-2)
8. [Notificaciones (etapa 1)](#8-notificaciones-etapa-1)
9. [Esbozo: B2B y crédito (etapas 3 y 5)](#9-esbozo-b2b-y-crédito-etapas-3-y-5)
10. [Índices](#10-índices)
11. [Resumen de tablas](#11-resumen-de-tablas)

---

## 1. Convenciones

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Tablas | `snake_case`, en plural | `order_items` |
| Columnas | `snake_case`, en singular | `unit_price_cents` |
| Clave primaria | `id` de tipo `uuid` (v7) | `id uuid` |
| Clave foránea | `<entidad en singular>_id` | `order_id` |
| Montos | Enteros en centavos con sufijo `_cents` | `total_cents integer` |
| Porcentajes | Puntos básicos con sufijo `_bps` (1 % = 100) | `rate_bps = 1500` (15 %) |
| Booleanos | Prefijo `is_` o `allow_` | `is_active`, `allow_backorder` |
| Fechas con hora (instantes) | `timestamptz`, sufijo `_at` | `paid_at` |
| Días del calendario | `date`, sufijo `_date` | `due_date` |
| Zonas horarias | `text` con nombre IANA, nunca un offset | `America/Guayaquil` |
| Teléfonos | `text` en formato E.164 | `+593991234567` |
| Auditoría | Toda tabla mutable tiene `created_at` y `updated_at` | |
| Borrado lógico | `deleted_at` o `status = 'archived'`, nunca `DELETE` si hay pedidos asociados (RN-07) | |
| Enums | Enums de PostgreSQL (`pgEnum` en Drizzle), valores en inglés y `snake_case` | `pending_payment` |
| Traducciones | Tabla `<entidad>_translations` con PK compuesta `(<entidad>_id, locale)` | `product_translations` |
| Idioma | Columna `locale` de tipo enum `locale` | `locale = 'es'` |

En Drizzle, cada tabla vive en el módulo de NestJS al que pertenece (por ejemplo `src/modules/orders/orders.schema.ts`) y un `schema/index.ts` las reexporta para Drizzle Kit.

---

## 2. Decisiones de diseño

Estas decisiones se repiten en todo el modelo. Conviene entenderlas antes de leer las tablas.

### 2.1 UUID v7 como clave primaria

- **Por qué UUID y no `serial`:** los IDs no son adivinables (`/orders/124` no revela que existe el pedido 123) y se pueden generar en la aplicación antes de insertar, lo que simplifica las transacciones.
- **Por qué v7 y no v4:** el UUID v7 empieza con la marca de tiempo, así que los valores nuevos quedan ordenados. Con v4, totalmente aleatorio, cada inserción cae en un lugar distinto del índice B-tree y lo fragmenta.
- Se generan con `uuidv7()` en PostgreSQL 18 o en la aplicación (paquete `uuid`) si la versión de PostgreSQL es anterior.
- Para mostrar al usuario se usan códigos legibles aparte, como `order_number` (`2026-000123`).

### 2.2 Montos en centavos (RN-06)

`0.1 + 0.2` no es `0.3` en punto flotante. Guardar `$19.99` como el entero `1999` elimina los errores de redondeo en sumas, descuentos e IVA. Los cálculos se hacen con enteros en el dominio y solo se formatea a dólares al mostrar. `integer` alcanza hasta unos 21 millones de dólares por campo, suficiente para esta tienda.

### 2.3 Copias inmutables en el pedido (RN-03, RF-ORD-01, RF-ORD-09)

Un pedido es un documento histórico: si mañana cambia el precio de un producto, la dirección del cliente o la tarifa de IVA, el pedido de ayer no debe cambiar. Por eso `orders` y `order_items` **copian** los valores en lugar de solo referenciarlos:

- `order_items` guarda `product_name`, `sku`, `unit_price_cents`, la base imponible y la tarifa de IVA aplicada. Mantiene `variant_id` solo como referencia para reportes.
- `orders` guarda la dirección de envío como `jsonb` y los datos de facturación en columnas propias, porque el SRI los necesitará tal como estaban al comprar.

### 2.4 Stock: existencia y reservado (RF-INV-01 a 03)

Cada variante tiene dos contadores en `inventory_levels`, una tabla aparte de `product_variants` para que solo el módulo `inventory` escriba el stock:

- `stock_on_hand`: unidades físicas en bodega.
- `stock_reserved`: unidades apartadas por checkouts que esperan pago.
- **Disponible para vender** = `stock_on_hand − stock_reserved`.

Al crear el pedido se incrementa `stock_reserved` y se crea una fila en `stock_reservations` con vencimiento a 15 minutos. Si el pago se confirma, se descuentan ambos contadores **en la misma transacción que marca el pedido como pagado** (RN-16); si vence, un job cancela el pedido y libera la reserva (decisión 2.13). Todo movimiento deja rastro en `inventory_movements`, de modo que la existencia siempre se puede reconstruir y auditar.

La concurrencia se controla con un `UPDATE` condicional en la misma transacción:

```sql
UPDATE inventory_levels
SET stock_reserved = stock_reserved + :qty
WHERE variant_id = :variantId
  AND (stock_on_hand - stock_reserved) >= :qty;
-- 0 filas afectadas = no hay stock suficiente
```

### 2.5 Idempotencia (RF-CHK-05, RF-CHK-08, RF-PAY-01, RF-PAY-02)

`POST /checkout` no es idempotente por naturaleza: cada llamada crea un pedido. Los reintentos son inevitables (doble clic, red móvil, timeouts), así que la API debe reconocer una petición repetida. La protección tiene cuatro capas, cada una para un caso distinto:

| Caso | Capa que lo frena |
| --- | --- |
| Doble clic o reintento con la **misma** `Idempotency-Key` | Tabla `idempotency_keys`: devuelve la respuesta guardada |
| Misma clave con un body **distinto** | `idempotency_keys.request_hash`: responde `422` |
| Dos pestañas o recarga: claves **distintas** del mismo carrito | `orders.cart_id` con índice único parcial: un pedido activo por carrito |
| Reintento de la llamada a Stripe | Clave de idempotencia propia de Stripe: un solo cargo |
| Eventos de webhook repetidos | `payment_webhook_events.provider_event_id` único |

**Por qué la tabla vive en PostgreSQL y no en Redis.** La clave y el pedido se guardan **en la misma transacción**: o se guardan los dos, o ninguno. Con Redis serían dos sistemas sin transacción común, y un proceso que muere entre el `COMMIT` del pedido y la escritura en Redis permitiría un pedido duplicado. Redis queda solo para BullMQ.

**Flujo de `POST /checkout`:**

1. Leer el header `Idempotency-Key` (obligatorio: sin él, `400`) y calcular el SHA-256 del body **normalizado** (propiedades del JSON ordenadas, para que `{"a":1,"b":2}` y `{"b":2,"a":1}` den el mismo hash).
2. `BEGIN` y `SET LOCAL lock_timeout = '5s'`.
3. Intentar registrar la clave de forma atómica:

   ```sql
   INSERT INTO idempotency_keys (key, owner_id, endpoint, request_hash, expires_at, ...)
   VALUES (...)
   ON CONFLICT (key, owner_id) DO NOTHING
   RETURNING key;
   ```

   - **Se insertó:** es una petición nueva; seguir al paso 4.
   - **0 filas:** la clave ya existe. Si el hash es distinto, `422`. Si es igual, devolver `response_code` y `response_body` guardados, sin ejecutar nada.
   - **Se agotó el `lock_timeout`:** otra petición con la misma clave está en curso y aún no confirma su transacción. PostgreSQL hace esperar a la segunda hasta que la primera termine; si tarda más de 5 s, se responde `409` con `Retry-After: 2`.
4. Crear el pedido, sus líneas, la reserva de stock y, si hay cupón, el uso apartado (sección 6.4). La inserción en `orders` choca con el índice único de `cart_id` si el carrito ya tiene un pedido activo: se responde `409` con el pedido existente para que Angular lleve al cliente a pagarlo (RF-CHK-08).
5. Guardar la respuesta (`201` y el pedido) en la fila de `idempotency_keys` y hacer `COMMIT`.

**Qué respuestas se guardan:** las definitivas, para que un reintento reciba lo mismo, y nunca las transitorias, para que el cliente pueda reintentar:

| Respuesta | ¿Se guarda? | Cómo |
| --- | --- | --- |
| `201` pedido creado | Sí | En la misma transacción del pedido (paso 5) |
| `4xx` definitivos (sin stock, cupón inválido, datos inválidos) | Sí | La transacción del pedido se revierte y luego, en una **transacción aparte y corta**, se inserta la clave con esa respuesta |
| `5xx` y timeouts | **No** | La transacción se revierte y la clave desaparece con ella: el reintento empieza limpio |

**Stripe va fuera de la transacción.** Una llamada externa puede tardar segundos y mantendría la transacción abierta y la fila bloqueada. El pedido se crea primero; después, `POST /orders/{id}/payment` crea el PaymentIntent enviando a Stripe la clave de idempotencia `order-{id}-attempt-{n}`, de modo que un reintento por timeout devuelve el mismo PaymentIntent en lugar de un segundo cargo.

**Errores comunes que este diseño evita:** usar el `user_id` como clave (un usuario hace muchas compras distintas; aquí el usuario es solo el espacio de nombres `owner_id`), guardar claves sin expiración (`expires_at` a 24 horas y un job diario de limpieza) y aplicar la clave a peticiones `GET`, que ya son idempotentes.

### 2.6 Búsqueda (RF-CAT-05, RF-CAT-10, RF-I18N-09)

- `product_translations.search_vector` es una columna `tsvector` **generada** a partir del nombre y la descripción traducidos. PostgreSQL la mantiene actualizada sola. Cada fila usa la configuración de su idioma: `spanish` para `es` y `english` para `en`, así "camisas" se reduce a "camis" y "shirts" a "shirt".
- Índice GIN sobre `search_vector` para el full-text e índices GIN con `gin_trgm_ops` sobre `product_translations.name` y `product_variants.sku` para la tolerancia a errores de escritura y el autocompletado.

**Dos restricciones de las columnas generadas que conviene conocer:**

1. **Solo pueden usar funciones `IMMUTABLE`**, y `unaccent()` está declarada como `STABLE`. La solución habitual es crear una función envoltorio inmutable en la primera migración y usarla en la columna generada:

   ```sql
   CREATE FUNCTION immutable_unaccent(text) RETURNS text
     LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT
     AS $$ SELECT public.unaccent('public.unaccent'::regdictionary, $1) $$;
   ```

2. **Solo pueden leer columnas de su propia fila.** Por eso el nombre de la marca no entra en el `search_vector`. La marca se filtra con el facet de RF-CAT-04, y si más adelante hace falta buscar por marca, el vector se mantiene con un trigger en lugar de una columna generada.

Así queda la columna en SQL:

```sql
search_vector tsvector GENERATED ALWAYS AS (
  to_tsvector(
    CASE locale WHEN 'es' THEN 'spanish'::regconfig ELSE 'english'::regconfig END,
    immutable_unaccent(coalesce(name, '') || ' ' || coalesce(description, ''))
  )
) STORED
```

Las búsquedas deben usar la misma configuración e `immutable_unaccent()` sobre el texto del usuario, o no coincidirán.

### 2.7 Índices únicos parciales

Para reglas como "un solo domicilio por defecto por usuario" no hace falta lógica en el servicio: un índice único parcial lo garantiza en la base de datos.

```sql
CREATE UNIQUE INDEX addresses_one_default_shipping
  ON addresses (user_id) WHERE is_default_shipping;
```

### 2.8 Emails sin distinción de mayúsculas

`users.email` y `coupons.code` usan el tipo `citext` (extensión de PostgreSQL), así `Juan@Mail.com` y `juan@mail.com` son el mismo valor para el índice único sin tener que normalizar en cada consulta.

### 2.9 Extensiones de PostgreSQL necesarias

`citext`, `unaccent`, `pg_trgm`. Se activan en la primera migración (`CREATE EXTENSION IF NOT EXISTS ...`), junto con la función `immutable_unaccent()` de la decisión 2.6.

### 2.10 Traducciones del catálogo (RF-I18N-04, RF-I18N-05, RN-13)

**Patrón: una tabla de traducciones por entidad.** La tabla principal guarda lo que no depende del idioma (precio, estado, relaciones) y `<entidad>_translations` guarda los textos, una fila por idioma:

```
products                      product_translations
┌──────────┬───────────┐      ┌────────────┬────────┬──────────────┬────────────────┐
│ id       │ status    │      │ product_id │ locale │ name         │ slug           │
├──────────┼───────────┤      ├────────────┼────────┼──────────────┼────────────────┤
│ 0193...  │ published │ ───► │ 0193...    │ es     │ Camisa azul  │ camisa-azul    │
└──────────┴───────────┘      │ 0193...    │ en     │ Blue shirt   │ blue-shirt     │
                              └────────────┴────────┴──────────────┴────────────────┘
```

**Por qué este patrón y no otros:**

| Alternativa | Problema |
| --- | --- |
| Columnas por idioma (`name_es`, `name_en`) | Agregar un idioma obliga a migrar todas las tablas |
| Un `jsonb` con todos los idiomas (`name: {"es": ..., "en": ...}`) | No se puede indexar el slug por idioma como único, y el full-text por idioma se complica |
| Una tabla genérica para todas las entidades (`translations(entity, entity_id, field, locale, value)`) | Pierde las claves foráneas y el tipado; las consultas se vuelven difíciles de leer |
| **Tabla de traducciones por entidad** | Agregar un idioma es insertar filas; el slug es único por idioma; cada idioma tiene su `search_vector` |

**Regla de respaldo (RN-13).** La traducción al español es obligatoria: el servicio la exige al crear la entidad. La traducción al inglés es opcional y, si falta, se muestra la española. Se resuelve en una sola consulta con dos `LEFT JOIN`:

```sql
SELECT p.id,
       coalesce(t_req.name, t_es.name) AS name,
       coalesce(t_req.slug, t_es.slug) AS slug
FROM products p
LEFT JOIN product_translations t_req ON t_req.product_id = p.id AND t_req.locale = :locale
JOIN      product_translations t_es  ON t_es.product_id  = p.id AND t_es.locale  = 'es'
WHERE p.status = 'published';
```

**Traducciones incompletas (RF-I18N-05):** son las entidades sin fila en `en`, con un `LEFT JOIN ... WHERE t_en.product_id IS NULL`. No requiere columnas extra.

**Slugs por idioma:** `/es/productos/camisa-azul` y `/en/products/blue-shirt` apuntan al mismo producto. Al cambiar de idioma, el frontend busca el slug del otro idioma por el `id` del producto, que también sirve para generar las etiquetas `hreflang` (RF-I18N-02).

**Qué no se traduce:** marcas (son nombres propios), tarifas de impuestos y cupones (solo los ve el admin), y los datos tributarios (siempre en español para el SRI).

### 2.11 Fechas y zonas horarias (RNF-16, RN-14)

Un instante es uno solo, pero cada reloj lo muestra distinto: las 20:00 UTC son las 15:00 en Quito, las 14:00 en Galápagos y las 21:00 en Madrid. La regla es **guardar el instante en UTC y convertirlo a la hora local solo al mostrarlo**.

| Regla | Aplicación |
| --- | --- |
| Los **instantes** ("cuándo pasó algo") van en `timestamptz` | Todos los `*_at`. Pese a su nombre, `timestamptz` no guarda la zona: guarda el instante en UTC. El tipo `timestamp` sin zona no se usa, porque `2026-12-16 15:00` es ambiguo |
| Los **días del calendario** van en `date` | Fechas de vencimiento del crédito y vigencia de cotizaciones (etapa 3). Un vencimiento del 2 de abril guardado como medianoche UTC se vería en Ecuador como el 1 de abril a las 19:00 |
| El servidor y la base de datos corren en UTC | `TZ=UTC` en los contenedores; ningún cálculo depende de dónde esté el servidor |
| La API habla en ISO 8601 con `Z` | `"placedAt": "2026-12-16T20:00:00.000Z"`. En Drizzle: `timestamp(..., { withTimezone: true, mode: 'date' })` |
| La conversión a hora local se hace al mostrar | Angular: `DatePipe`, que usa la zona del navegador. Emails y PDF: `Intl.DateTimeFormat` con `users.timezone` o, si no existe, la zona de la tienda |
| Idioma ≠ zona horaria | `locale` decide el formato ("16 dic" o "Dec 16"); `timezone` decide la hora |
| Zonas por nombre IANA | `America/New_York` sabe que en verano es UTC−4 y en invierno UTC−5; un offset fijo se equivoca la mitad del año |

**La zona horaria de la tienda (RN-14).** Es `America/Guayaquil`, configurada como variable de entorno `STORE_TIMEZONE` hasta que exista la configuración de la tienda en el admin (RF-ADM-06). Define los días del negocio:

- **Fechas que ingresa el admin:** "el cupón vence el 31 a las 23:59" son las 23:59 de Ecuador, aunque el admin esté de viaje. El formulario interpreta la fecha en `STORE_TIMEZONE` y envía el instante en UTC.
- **Reportes:** el día UTC empieza a las 19:00 de Ecuador, así que "ventas de hoy" debe usar la medianoche de Ecuador:

  ```sql
  WHERE placed_at >= date_trunc('day', now() AT TIME ZONE 'America/Guayaquil')
                       AT TIME ZONE 'America/Guayaquil'
  ```

- **Jobs diarios** (vencimientos y mora del crédito, limpieza): se programan a la medianoche de `STORE_TIMEZONE`, no de UTC.

**SSR:** si una página renderizada en el servidor mostrara horas, el servidor las pintaría en UTC y el navegador en hora local, y Angular reportaría un error de hidratación. Las páginas con fechas (mis pedidos, checkout, admin) se renderizan en el cliente (RNF-12), así que no aplica por ahora.

### 2.12 Teléfonos en formato E.164 (RF-USR-05)

Todos los teléfonos (`users.phone`, `addresses.phone`, `billing_profiles.phone`, `orders.billing_phone` y el de `orders.shipping_address`) se guardan en **E.164**: `+`, código de país y número, sin espacios ni guiones.

| El usuario escribe | País seleccionado | Se guarda |
| --- | --- | --- |
| `099 123 4567` | Ecuador (preseleccionado) | `+593991234567` |
| `(02) 234-5678` | Ecuador | `+59322345678` |
| `305 555 0123` | Estados Unidos | `+13055550123` |

- **Validación:** `libphonenumber-js` en un decorador propio de `class-validator` comprueba que el número sea válido para el país, quita el 0 inicial y lo convierte a E.164.
- **Por qué no asumir Ecuador:** con la tienda en inglés habrá clientes del exterior. E.164 ya incluye el código de país, así que no hace falta otra columna, y es el formato que piden Stripe y los servicios de SMS o WhatsApp.
- **Al mostrar** se formatea según el país: `099 123 4567` o `+1 305-555-0123`.

### 2.13 Confirmación y vencimiento del pago (RN-16, RF-PAY-07, RF-PAY-08)

El pago lo confirma Stripe cuando quiere: puede llegar tarde, repetido o justo cuando vence la reserva. Las dos operaciones que compiten, confirmar y vencer, **bloquean primero la fila del pedido** (`SELECT ... FOR UPDATE`) y revisan su estado, así solo una gana.

**Confirmar un pago** (job que procesa el webhook), en una sola transacción:

1. Bloquear el pedido.
2. Si está en `pending_payment`: marcar el pago como `succeeded` y el pedido como `paid`, consumir la reserva, confirmar el uso del cupón y guardar `processed_at` en el evento. Tras el `COMMIT` se emite `OrderPaid`, que solo dispara reacciones secundarias (email, `sold_count`).
3. Si ya está `cancelled`, o ya lo pagó **otro** PaymentIntent: marcar el pago como `succeeded` y encolar su reembolso completo, con la clave de idempotencia `refund-{payment_id}`. El pedido no cambia de estado.

El evento de un pago que ya consta como `succeeded` o `refunded` no repite ninguno de estos efectos. Si se perdió el encolado de un reembolso, el job periódico lo detecta: pago `succeeded` en un pedido `cancelled`, o un segundo pago `succeeded` del mismo pedido.

**Vencer un pedido** (job con retraso de 15 minutos por pedido):

1. Si el pedido ya no está en `pending_payment`, terminar.
2. Cancelar el PaymentIntent en Stripe, **fuera de la transacción**. Si Stripe responde que ya se cobró o que está en proceso, no se cancela nada: el job se reprograma y el webhook decide.
3. En una transacción: bloquear el pedido, comprobar que sigue en `pending_payment`, cancelarlo, liberar la reserva y devolver el uso del cupón.
4. Tras el `COMMIT`, restaurar el carrito (sección 6.1). Es un paso aparte: si falla, el stock ya quedó liberado.

Un job periódico repasa las reservas vencidas que sigan `active`, por si el job con retraso se perdió. Cuando el cliente cancela un pedido sin pagar se sigue el mismo flujo.

---

## 3. Enums

| Enum | Valores | Usado en |
| --- | --- | --- |
| `locale` | `es`, `en` | `users.locale`, `orders.locale`, `email_logs.locale` y todas las tablas `*_translations` |
| `user_role` | `customer`, `admin`, `operator` | `users.role` |
| `user_status` | `pending_verification`, `active`, `locked`, `disabled` | `users.status` |
| `token_type` | `email_verification`, `password_reset` | `verification_tokens.type` |
| `id_type` | `cedula`, `ruc`, `passport`, `final_consumer` | `billing_profiles.id_type`, `orders.billing_id_type` |
| `product_status` | `draft`, `published`, `archived` | `products.status` |
| `image_status` | `uploading`, `processing`, `ready`, `failed` | `product_images.status` |
| `inventory_movement_type` | `stock_in`, `stock_out`, `adjustment`, `reservation`, `release`, `sale` | `inventory_movements.type` |
| `reservation_status` | `active`, `consumed`, `released` | `stock_reservations.status` |
| `cart_status` | `active`, `merged`, `converted`, `abandoned` | `carts.status` |
| `coupon_type` | `percentage`, `fixed_amount`, `free_shipping` | `coupons.type` |
| `coupon_redemption_status` | `reserved`, `confirmed`, `released` | `coupon_redemptions.status` |
| `customer_segment` | `b2c`, `b2b`, `all` | `coupons.segment` |
| `shipping_method_type` | `flat_rate`, `by_zone`, `store_pickup` | `shipping_methods.type` |
| `order_status` | `pending_approval`, `pending_payment`, `confirmed`, `paid`, `preparing`, `shipped`, `delivered`, `cancelled`, `refunded` | `orders.status`. `pending_approval` y `confirmed` se usan desde la etapa 3 |
| `payment_method` | `card`, `bank_transfer`, `company_credit`, `none` | `orders.payment_method`. `none` es para pedidos con total $0 |
| `invoice_status` | `pending`, `issued`, `failed` | `orders.invoice_status` |
| `payment_provider` | `stripe`, `bank_transfer` | `payments.provider` |
| `payment_status` | `pending`, `succeeded`, `failed`, `refunded`, `partially_refunded` | `payments.status` |
| `email_status` | `queued`, `sent`, `failed` | `email_logs.status` |

**Sobre los roles:** `users.role` cubre los roles de la tienda (cliente, administrador, operador). Los roles dentro de una empresa B2B (comprador, administrador de empresa) no van aquí, sino en `company_members.role` (etapa 3), porque un rol B2B pertenece a la relación usuario–empresa y no al usuario.

---

## 4. Identidad y cuentas (etapa 1)

```mermaid
erDiagram
    users ||--o{ refresh_tokens : "tiene sesiones"
    users ||--o{ verification_tokens : "recibe"
    users ||--o{ addresses : "tiene"
    users ||--o{ billing_profiles : "tiene"

    users {
        uuid id PK
        citext email UK
        text password_hash
        locale locale
        user_role role
        user_status status
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        uuid family_id
        timestamptz expires_at
        timestamptz revoked_at
    }
    verification_tokens {
        uuid id PK
        uuid user_id FK
        token_type type
        text token_hash UK
        timestamptz expires_at
    }
    addresses {
        uuid id PK
        uuid user_id FK
        char country
        text province_code
        text city_code
        boolean is_default_shipping
    }
    billing_profiles {
        uuid id PK
        uuid user_id FK
        id_type id_type
        text id_number
        text legal_name
    }
```

### 4.1 `users` — RF-AUTH-01 a 06, RF-USR-01, RF-USR-04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `email` | `citext` | No | Único |
| `password_hash` | `text` | Sí | Hash argon2 o bcrypt. Nulo si en el futuro entra solo con Google (RF-AUTH-07) |
| `first_name` | `text` | No | |
| `last_name` | `text` | No | |
| `phone` | `text` | Sí | E.164 (decisión 2.12) |
| `locale` | `locale` | No | Idioma preferido. Por defecto el detectado al registrarse, o `es` (RF-I18N-03) |
| `timezone` | `text` | Sí | Zona IANA detectada del navegador al registrarse (`Intl.DateTimeFormat().resolvedOptions().timeZone`). Se usa para las fechas de emails y PDF; si es nula, se usa la de la tienda (decisión 2.11) |
| `role` | `user_role` | No | Por defecto `customer` |
| `status` | `user_status` | No | Por defecto `pending_verification` |
| `email_verified_at` | `timestamptz` | Sí | |
| `failed_login_attempts` | `smallint` | No | Por defecto 0; se reinicia al iniciar sesión con éxito |
| `locked_until` | `timestamptz` | Sí | Bloqueo temporal tras 5 intentos fallidos (RF-AUTH-06) |
| `last_login_at` | `timestamptz` | Sí | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |
| `deleted_at` | `timestamptz` | Sí | Al eliminar la cuenta se anonimizan los datos personales y se conserva la fila por los pedidos (RF-USR-04) |

### 4.2 `refresh_tokens` — RF-AUTH-02, RF-AUTH-04

Cada fila es una sesión. Se guarda el **hash** del token, nunca el token: si alguien lee la base de datos, no puede usar los tokens.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | No | FK → `users` (`ON DELETE CASCADE`) |
| `token_hash` | `text` | No | Único. SHA-256 del token |
| `family_id` | `uuid` | No | Todos los tokens nacidos del mismo inicio de sesión comparten familia |
| `replaced_by_id` | `uuid` | Sí | FK → `refresh_tokens`: el token que lo reemplazó al rotar |
| `expires_at` | `timestamptz` | No | |
| `revoked_at` | `timestamptz` | Sí | Cierre de sesión o detección de reuso |
| `user_agent` | `text` | Sí | Para mostrar "sesiones activas" |
| `ip_address` | `inet` | Sí | |
| `created_at` | `timestamptz` | No | |

**Cómo funciona la rotación:** cada vez que se usa un refresh token, se revoca y se emite uno nuevo de la misma familia. Si alguien presenta un token **ya revocado**, significa que fue robado y reusado: se revoca toda la familia y el usuario debe iniciar sesión de nuevo. "Cerrar todas las sesiones" revoca todas las filas del usuario.

### 4.3 `verification_tokens` — RF-AUTH-01, RF-AUTH-03

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | No | FK → `users` (`ON DELETE CASCADE`) |
| `type` | `token_type` | No | Verificación de email o recuperación de contraseña |
| `token_hash` | `text` | No | Único |
| `expires_at` | `timestamptz` | No | Por ejemplo 24 h para verificación y 1 h para recuperación |
| `used_at` | `timestamptz` | Sí | Un solo uso: si tiene valor, el enlace ya no sirve |
| `created_at` | `timestamptz` | No | |

### 4.4 `addresses` — RF-USR-02

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | No | FK → `users` (`ON DELETE CASCADE`) |
| `label` | `text` | Sí | "Casa", "Oficina" |
| `recipient_name` | `text` | No | Quién recibe |
| `phone` | `text` | No | E.164 (decisión 2.12) |
| `country` | `char(2)` | No | ISO 3166-1. Por defecto `EC` |
| `province` | `text` | No | Provincia o estado, para mostrar e imprimir |
| `province_code` | `text` | Sí | Código INEC de la provincia (`17` = Pichincha). Obligatorio si `country = 'EC'` |
| `city` | `text` | No | Cantón o ciudad, para mostrar e imprimir |
| `city_code` | `text` | Sí | Código INEC del cantón (`1701` = Quito). Obligatorio si `country = 'EC'` |
| `street_line1` | `text` | No | Calle principal y número |
| `street_line2` | `text` | Sí | Calle secundaria |
| `reference` | `text` | Sí | Referencia para el repartidor |
| `postal_code` | `text` | Sí | |
| `is_default_shipping` | `boolean` | No | Índice único parcial: uno por usuario |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**Por qué códigos además del nombre:** el envío por zona compara `province_code` y `city_code`, no el texto. Con texto libre, "Cañar" y "canar" serían zonas distintas. En Ecuador el formulario muestra listas que salen de `@kipu/shared`, y el backend completa los nombres a partir del código.

### 4.5 `billing_profiles` — RF-USR-03, RF-ORD-09

Datos de facturación del cliente. Están separados de `addresses` porque la persona que factura no siempre es la que recibe, y porque el SRI exige campos propios.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | No | FK → `users` (`ON DELETE CASCADE`) |
| `id_type` | `id_type` | No | Cédula, RUC, pasaporte o consumidor final |
| `id_number` | `text` | Sí | Nulo solo para consumidor final. Se valida el dígito verificador de cédula y RUC en el DTO |
| `legal_name` | `text` | No | Nombre o razón social |
| `email` | `citext` | No | A donde llegará la factura electrónica |
| `phone` | `text` | Sí | E.164 (decisión 2.12) |
| `address` | `text` | No | Dirección de facturación en una línea |
| `is_default` | `boolean` | No | Índice único parcial: uno por usuario |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

---

## 5. Catálogo e inventario (etapa 2)

```mermaid
erDiagram
    categories ||--o{ categories : "padre de"
    categories ||--|{ category_translations : "se traduce en"
    categories ||--o{ products : "agrupa"
    brands ||--o{ products : "fabrica"
    tax_rates ||--o{ products : "aplica a"
    products ||--|{ product_translations : "se traduce en"
    products ||--|{ product_variants : "tiene"
    products ||--o{ product_images : "tiene"
    product_images ||--o{ product_image_sizes : "genera"
    attributes ||--|{ attribute_translations : "se traduce en"
    attributes ||--|{ attribute_values : "tiene"
    attribute_values ||--|{ attribute_value_translations : "se traduce en"
    product_variants ||--o{ variant_attribute_values : "se define por"
    attribute_values ||--o{ variant_attribute_values : "usado en"
    product_variants ||--|| inventory_levels : "tiene stock en"
    product_variants ||--o{ inventory_movements : "registra"
    product_variants ||--o{ stock_reservations : "reserva"

    products {
        uuid id PK
        uuid category_id FK
        uuid brand_id FK
        uuid tax_rate_id FK
        product_status status
    }
    product_translations {
        uuid product_id PK
        locale locale PK
        text name
        text slug
        tsvector search_vector
    }
    product_variants {
        uuid id PK
        uuid product_id FK
        text sku UK
        integer price_cents
    }
    inventory_levels {
        uuid variant_id PK
        integer stock_on_hand
        integer stock_reserved
    }
    product_images {
        uuid id PK
        uuid product_id FK
        text original_key
        image_status status
    }
    product_image_sizes {
        uuid id PK
        uuid image_id FK
        smallint width
        text storage_key
    }
```

### 5.1 `categories` — RF-CAT-03

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `parent_id` | `uuid` | Sí | FK → `categories`. Nulo = categoría raíz |
| `depth` | `smallint` | No | 1, 2 o 3. `CHECK (depth BETWEEN 1 AND 3)` limita el árbol a 3 niveles |
| `position` | `integer` | No | Orden entre hermanas |
| `is_active` | `boolean` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Para listar todos los productos de una categoría y sus subcategorías se usa una consulta recursiva (`WITH RECURSIVE`). Con un máximo de 3 niveles es barata.

### 5.1.1 `category_translations` — RF-I18N-04, RF-CAT-09

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `category_id` | `uuid` | No | FK → `categories` (`ON DELETE CASCADE`). PK compuesta |
| `locale` | `locale` | No | PK compuesta |
| `name` | `text` | No | |
| `slug` | `text` | No | Único por `(locale, slug)` |
| `description` | `text` | Sí | |
| `seo_title` | `text` | Sí | RF-CAT-09 |
| `seo_description` | `text` | Sí | RF-CAT-09 |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

### 5.2 `brands` — RF-CAT-01

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `name` | `text` | No | |
| `slug` | `text` | No | Único |
| `is_active` | `boolean` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

### 5.3 `tax_rates` — RF-PRC-05

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `name` | `text` | No | "IVA tarifa general", "IVA 0 %" |
| `rate_bps` | `integer` | No | Tarifa en puntos básicos (1500 = 15 %) |
| `sri_code` | `text` | No | Código de porcentaje de IVA del catálogo del SRI, para la factura electrónica |
| `is_active` | `boolean` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Si el gobierno cambia la tarifa, se crea una tarifa nueva y se reasignan los productos. Como el precio B2C incluye el IVA, el admin decide entonces si mantiene el precio final o lo ajusta. Los pedidos anteriores no se ven afectados porque copiaron la tarifa (decisión 2.3).

### 5.4 `products` — RF-CAT-01, 04, 05, 06, 09

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `category_id` | `uuid` | No | FK → `categories` |
| `brand_id` | `uuid` | Sí | FK → `brands` |
| `tax_rate_id` | `uuid` | No | FK → `tax_rates` |
| `status` | `product_status` | No | Solo `published` aparece en la tienda |
| `allow_backorder` | `boolean` | No | Venta sin stock (RF-INV-05, prioridad C). Por defecto `false` |
| `backorder_eta_days` | `smallint` | Sí | Días estimados de reposición |
| `avg_rating` | `numeric(3,2)` | Sí | Calculado al aprobar reseñas (etapa 4); se guarda para ordenar el listado sin recalcular |
| `review_count` | `integer` | No | Por defecto 0 |
| `sold_count` | `integer` | No | Por defecto 0; se incrementa al pagar un pedido; permite ordenar por "más vendidos" |
| `published_at` | `timestamptz` | Sí | Para ordenar por novedad |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**Una sola categoría por producto:** simplifica filtros, breadcrumbs y SEO. Si más adelante hace falta que un producto aparezca en varias, se agrega una tabla intermedia `product_categories` sin romper lo existente.

**Contadores desnormalizados** (`avg_rating`, `review_count`, `sold_count`): se guardan en el producto para que el listado ordene rápido. Es una duplicación consciente que se actualiza en los mismos eventos que la originan.

### 5.4.1 `product_translations` — RF-I18N-04, RF-CAT-05, RF-CAT-09, RF-I18N-09

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `product_id` | `uuid` | No | FK → `products` (`ON DELETE CASCADE`). PK compuesta |
| `locale` | `locale` | No | PK compuesta |
| `name` | `text` | No | |
| `slug` | `text` | No | Único por `(locale, slug)`; usado en la URL de la ficha |
| `description` | `text` | Sí | |
| `seo_title` | `text` | Sí | RF-CAT-09 |
| `seo_description` | `text` | Sí | RF-CAT-09 |
| `search_vector` | `tsvector` | No | Columna generada con la configuración del idioma de la fila (decisión 2.6) |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Ver la decisión 2.10 para la regla de respaldo y el manejo de slugs.

### 5.5 `product_variants` — RF-CAT-02, RF-PRC-01

Lo que se vende siempre es una variante. Un producto sin talla ni color tiene una sola variante.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `product_id` | `uuid` | No | FK → `products` (`ON DELETE CASCADE`) |
| `sku` | `text` | No | Único. También es el código principal en la factura del SRI |
| `price_cents` | `integer` | No | Precio base B2C, **con IVA incluido**: es el que ve el cliente (RN-15) |
| `compare_at_price_cents` | `integer` | Sí | Precio anterior tachado, también con IVA. `CHECK (compare_at_price_cents > price_cents)` |
| `weight_grams` | `integer` | Sí | Para envíos futuros por peso |
| `position` | `smallint` | No | Orden en la ficha |
| `is_active` | `boolean` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**Por qué el precio se guarda con IVA:** en B2C el precio publicado es el que manda. Si se guardara sin IVA y se sumara al mostrar, una base de $17,38 se vería a $19,99, pero tres unidades darían $59,96 en lugar de $59,97, y algunos precios finales serían imposibles de fijar. Con el precio final guardado, el IVA se extrae de cada línea y siempre cuadra.

Para B2B, el precio base sin IVA se obtiene una sola vez por unidad, `round(price_cents × 10000 / (10000 + rate_bps))`, y sobre él se aplican los descuentos de su lista. Los precios fijos de las listas B2B se guardan sin IVA. El orden de cálculo está en RN-01.

El stock no está aquí: vive en `inventory_levels` (sección 5.9). Al crear una variante, `catalog` llama a `InventoryService` en la misma transacción para crear su fila.

### 5.6 `attributes`, `attribute_values` y `variant_attribute_values` — RF-CAT-02, RF-CAT-04

Modelan "Talla: M" y "Color: Azul" de forma reutilizable, y permiten filtrar el catálogo por atributo.

**`attributes`**

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `code` | `text` | No | Único. Identificador interno que no cambia con el idioma: `size`, `color` |
| `created_at` | `timestamptz` | No | |

**`attribute_translations`** — RF-I18N-04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `attribute_id` | `uuid` | No | FK → `attributes` (`ON DELETE CASCADE`). PK compuesta |
| `locale` | `locale` | No | PK compuesta |
| `name` | `text` | No | "Talla" / "Size" |
| `slug` | `text` | No | Único por `(locale, slug)`. Usado en los filtros de la URL: `?talla=m` / `?size=m` |

**`attribute_values`**

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `attribute_id` | `uuid` | No | FK → `attributes` (`ON DELETE CASCADE`) |
| `code` | `text` | No | Identificador interno: `m`, `blue`. Único por `(attribute_id, code)` |
| `position` | `smallint` | No | Para ordenar S, M, L, XL de forma lógica y no alfabética |

**`attribute_value_translations`** — RF-I18N-04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `attribute_value_id` | `uuid` | No | FK → `attribute_values` (`ON DELETE CASCADE`). PK compuesta |
| `locale` | `locale` | No | PK compuesta |
| `value` | `text` | No | "Azul" / "Blue". Una talla "M" tiene el mismo texto en ambos idiomas, pero igual lleva sus dos filas |

**Por qué un `code` además de la traducción:** el código del backend y los tests necesitan referirse a "el atributo talla" sin depender del idioma, igual que un enum.

**`variant_attribute_values`** (tabla intermedia)

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `variant_id` | `uuid` | No | FK → `product_variants` (`ON DELETE CASCADE`). PK compuesta |
| `attribute_value_id` | `uuid` | No | FK → `attribute_values`. PK compuesta |

### 5.7 `product_images` — RF-CAT-07, RF-CAT-13, RF-CAT-14

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `product_id` | `uuid` | No | FK → `products` (`ON DELETE CASCADE`) |
| `variant_id` | `uuid` | Sí | FK → `product_variants`. Imagen específica de una variante (por ejemplo, el color azul) |
| `original_key` | `text` | No | Ruta del original en R2: `products/{product_id}/{image_id}/original.jpg` |
| `status` | `image_status` | No | `uploading` → `processing` → `ready` o `failed` |
| `mime_type` | `text` | Sí | Detectado del contenido real del archivo, no de la extensión (RF-CAT-14) |
| `size_bytes` | `integer` | Sí | |
| `width` | `smallint` | Sí | Del original |
| `height` | `smallint` | Sí | |
| `position` | `smallint` | No | Orden en la galería; la posición 0 es la principal |
| `retry_count` | `smallint` | No | Por defecto 0; máximo 3 (RF-CAT-13) |
| `error_message` | `text` | Sí | Último error del procesamiento |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**Texto alternativo (`alt`):** no se guarda por imagen. El frontend lo arma con el nombre traducido del producto y la etiqueta de la variante ("Camisa azul, talla M"), así queda en el idioma correcto sin una tabla de traducciones más.

### 5.8 `product_image_sizes` — RF-CAT-12

Una fila por cada miniatura generada con `sharp`.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `image_id` | `uuid` | No | FK → `product_images` (`ON DELETE CASCADE`) |
| `width` | `smallint` | No | 200, 400, 800 o 1600. Único por `(image_id, width)` |
| `height` | `smallint` | No | Calculado manteniendo la proporción |
| `format` | `text` | No | `webp` |
| `storage_key` | `text` | No | `products/{product_id}/{image_id}/400.webp` |
| `size_bytes` | `integer` | No | |
| `created_at` | `timestamptz` | No | |

La URL pública no se guarda: se arma con el dominio del CDN más `storage_key`. Así, si cambia el dominio, no hay que actualizar filas.

### 5.9 `inventory_levels` — RF-INV-01 a 04

Existencias actuales de cada variante. Solo escribe aquí el módulo `inventory`; el catálogo la lee para mostrar la disponibilidad.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `variant_id` | `uuid` | No | PK y FK → `product_variants` (`ON DELETE CASCADE`) |
| `stock_on_hand` | `integer` | No | Por defecto 0. `CHECK (stock_on_hand >= 0)` |
| `stock_reserved` | `integer` | No | Por defecto 0. `CHECK (stock_reserved >= 0)` |
| `low_stock_threshold` | `integer` | No | Alerta de stock bajo (RF-INV-04). Por defecto 5 |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

### 5.10 `inventory_movements` — RF-INV-01

Libro mayor del stock: nunca se edita ni se borra, solo se agregan filas.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `variant_id` | `uuid` | No | FK → `product_variants` |
| `type` | `inventory_movement_type` | No | |
| `quantity` | `integer` | No | Con signo: positivo entra, negativo sale |
| `stock_on_hand_after` | `integer` | No | Existencia resultante; facilita auditar sin recalcular todo el historial |
| `reason` | `text` | Sí | Obligatorio en ajustes manuales ("Conteo físico", "Producto dañado") |
| `order_id` | `uuid` | Sí | FK → `orders` cuando el movimiento viene de una venta o reserva |
| `created_by` | `uuid` | Sí | FK → `users`. Nulo si lo generó el sistema (por ejemplo, el job de liberación) |
| `created_at` | `timestamptz` | No | |

### 5.11 `stock_reservations` — RF-INV-02, RF-INV-03

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `variant_id` | `uuid` | No | FK → `product_variants` |
| `order_id` | `uuid` | No | FK → `orders` (`ON DELETE CASCADE`). El pedido en `pending_payment` que reservó |
| `quantity` | `integer` | No | `CHECK (quantity > 0)` |
| `status` | `reservation_status` | No | `active` → `consumed` (pagado) o `released` (venció o se canceló) |
| `expires_at` | `timestamptz` | No | Creación + 15 minutos con tarjeta; plazo configurable con transferencia (etapa 4) |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Un job de BullMQ se programa por cada pedido para cuando venza la reserva. No basta con mirar si la reserva sigue `active`: el job comprueba el estado del pedido y cancela antes el PaymentIntent. El flujo completo está en la decisión 2.13.

---

## 6. Carrito, cupones y envíos (etapa 2)

```mermaid
erDiagram
    users ||--o{ carts : "tiene"
    carts ||--o{ cart_items : "contiene"
    product_variants ||--o{ cart_items : "agregada en"
    coupons ||--o{ carts : "aplicado en"
    coupons ||--o{ coupon_products : "limita a"
    coupons ||--o{ coupon_categories : "limita a"
    coupons ||--o{ coupon_redemptions : "se usa en"
    shipping_methods ||--o{ shipping_rates : "tiene tarifas"
    shipping_methods ||--|{ shipping_method_translations : "se traduce en"

    carts {
        uuid id PK
        uuid user_id FK
        text guest_token
        uuid coupon_id FK
        cart_status status
    }
    cart_items {
        uuid id PK
        uuid cart_id FK
        uuid variant_id FK
        integer quantity
    }
    coupons {
        uuid id PK
        citext code UK
        coupon_type type
        integer value
    }
    shipping_methods {
        uuid id PK
        shipping_method_type type
        integer price_cents
    }
```

### 6.1 `carts` — RF-CART-01, 02, 05

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | Sí | FK → `users`. Nulo en carritos de invitado |
| `guest_token` | `text` | Sí | Valor de la cookie del invitado. Único solo entre carritos activos |
| `coupon_id` | `uuid` | Sí | FK → `coupons`. Cupón aplicado (vista previa del descuento) |
| `status` | `cart_status` | No | `active`, `merged` (fusionado al iniciar sesión), `converted` (se volvió pedido), `abandoned` |
| `expires_at` | `timestamptz` | Sí | Los carritos de invitado expiran, por ejemplo, a los 30 días |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

`CHECK (user_id IS NOT NULL OR guest_token IS NOT NULL)` garantiza que todo carrito tenga dueño. Dos índices únicos parciales, `(user_id)` y `(guest_token)`, ambos con `WHERE status = 'active'`, aseguran un solo carrito activo por usuario o invitado.

**Restaurar el carrito** si el pedido vence o se cancela sin pagar, para que el cliente pueda reintentar:

- Si el cliente no tiene otro carrito activo, el original vuelve a `active`.
- Si ya empezó otro, los ítems del original se fusionan en el nuevo con la misma regla del inicio de sesión y el original pasa a `merged`. Reactivarlo violaría el índice único.

Se hace en una transacción posterior a la cancelación (decisión 2.13), con reintentos.

**Fusión al iniciar sesión (RF-CART-02):** los ítems del carrito de invitado se suman al carrito del usuario (si la variante ya existe, se suman las cantidades hasta el stock disponible) y el de invitado pasa a `merged`.

### 6.2 `cart_items` — RF-CART-03, RF-CART-04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `cart_id` | `uuid` | No | FK → `carts` (`ON DELETE CASCADE`) |
| `variant_id` | `uuid` | No | FK → `product_variants`. Único por `(cart_id, variant_id)` |
| `quantity` | `integer` | No | `CHECK (quantity > 0)` |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**El carrito no guarda precios.** Se recalculan cada vez que se muestra (RF-CART-04 y RN-02). Así el cliente siempre ve el precio actual y el backend es la única fuente de verdad.

### 6.3 `coupons` — RF-PROMO-01, RF-PROMO-02

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `code` | `citext` | No | Único. `VERANO10` y `verano10` son el mismo |
| `description` | `text` | Sí | Uso interno |
| `type` | `coupon_type` | No | |
| `value` | `integer` | No | En `bps` si es porcentaje (1000 = 10 %), en centavos si es monto fijo, 0 si es envío gratis |
| `max_discount_cents` | `integer` | Sí | Tope para cupones de porcentaje |
| `min_order_cents` | `integer` | Sí | Monto mínimo del pedido |
| `max_uses` | `integer` | Sí | Usos totales. Nulo = ilimitado |
| `max_uses_per_customer` | `integer` | Sí | |
| `used_count` | `integer` | No | Por defecto 0. Usos apartados más confirmados. Se incrementa **al crear el pedido** con `UPDATE ... WHERE max_uses IS NULL OR used_count < max_uses`, para no pasarse con compras simultáneas, y se resta si el pedido vence o se cancela sin pagar |
| `segment` | `customer_segment` | No | B2C, B2B o ambos |
| `starts_at` | `timestamptz` | Sí | |
| `ends_at` | `timestamptz` | Sí | `CHECK (ends_at > starts_at)`. El admin ingresa ambas fechas en la hora de la tienda (RN-14, decisión 2.11) |
| `is_active` | `boolean` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**`coupon_products`** y **`coupon_categories`**: tablas intermedias (`coupon_id`, `product_id`) y (`coupon_id`, `category_id`) con PK compuesta. Si ambas están vacías para un cupón, aplica a todo el catálogo.

### 6.4 `coupon_redemptions` — RF-PROMO-02, RF-PROMO-06

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `coupon_id` | `uuid` | No | FK → `coupons` |
| `order_id` | `uuid` | No | FK → `orders`. Único: un cupón por pedido |
| `user_id` | `uuid` | Sí | FK → `users`. Para validar `max_uses_per_customer` |
| `customer_email` | `citext` | No | Copia del email del pedido. Valida `max_uses_per_customer` en invitados |
| `status` | `coupon_redemption_status` | No | `reserved` al crear el pedido → `confirmed` al pagarse o `released` si vence o se cancela sin pagar |
| `discount_cents` | `integer` | No | Descuento real otorgado |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Se crea **con el pedido**, en la misma transacción. No al aplicar el cupón en el carrito, porque un carrito abandonado no debe consumir usos; ni al pagar, porque varios pedidos pendientes podrían llevarse el último uso. El límite por cliente se cuenta sobre las filas `reserved` y `confirmed` después del `UPDATE` de `coupons`, que bloquea la fila y pone en orden las compras simultáneas.

### 6.5 `shipping_methods` y `shipping_rates` — RF-CHK-03

**`shipping_methods`**

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `code` | `text` | No | Único. Identificador interno: `standard`, `store_pickup` |
| `type` | `shipping_method_type` | No | |
| `price_cents` | `integer` | No | Tarifa fija. En `by_zone` es la tarifa por defecto dentro de Ecuador si la zona no tiene una propia. Con IVA incluido |
| `tax_rate_id` | `uuid` | No | FK → `tax_rates`. Tarifa de IVA del envío |
| `free_over_cents` | `integer` | Sí | Envío gratis sobre este subtotal |
| `estimated_days_min` | `smallint` | Sí | |
| `estimated_days_max` | `smallint` | Sí | |
| `is_active` | `boolean` | No | |
| `position` | `smallint` | No | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**`shipping_method_translations`** — RF-I18N-04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `shipping_method_id` | `uuid` | No | FK → `shipping_methods` (`ON DELETE CASCADE`). PK compuesta |
| `locale` | `locale` | No | PK compuesta |
| `name` | `text` | No | "Envío estándar" / "Standard shipping" |
| `description` | `text` | Sí | "Entrega en 2 a 4 días hábiles" |

**`shipping_rates`** (solo para `by_zone`)

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `shipping_method_id` | `uuid` | No | FK → `shipping_methods` (`ON DELETE CASCADE`) |
| `country` | `char(2)` | No | ISO 3166-1. Por defecto `EC` |
| `province_code` | `text` | Sí | Código INEC. Nulo = todo el país |
| `city_code` | `text` | Sí | Código INEC del cantón. Nulo = toda la provincia |
| `price_cents` | `integer` | No | Con IVA incluido |

Gana la tarifa más específica: cantón, luego provincia, luego país. Un envío fuera de Ecuador exige una tarifa de su país: si no existe, los métodos de envío no se ofrecen para esa dirección.

---

## 7. Pedidos y pagos (etapa 2)

```mermaid
erDiagram
    users ||--o{ orders : "realiza"
    carts ||--o{ orders : "origina"
    orders ||--o{ idempotency_keys : "registrado por"
    orders ||--|{ order_items : "contiene"
    product_variants ||--o{ order_items : "vendida en"
    orders ||--o{ order_status_history : "registra"
    orders ||--o{ payments : "se paga con"
    orders ||--o{ stock_reservations : "reserva"
    orders ||--o| coupon_redemptions : "usa"
    payments ||--o{ payment_webhook_events : "confirmado por"

    orders {
        uuid id PK
        text order_number UK
        uuid user_id FK
        locale locale
        order_status status
        integer total_cents
        id_type billing_id_type
        invoice_status invoice_status
        uuid cart_id FK
    }
    idempotency_keys {
        uuid key PK
        text owner_id PK
        text request_hash
        smallint response_code
        uuid order_id FK
    }
    order_items {
        uuid id PK
        uuid order_id FK
        uuid variant_id FK
        text sku
        integer unit_price_cents
        integer tax_rate_bps
    }
    payments {
        uuid id PK
        uuid order_id FK
        payment_provider provider
        text provider_payment_id UK
        payment_status status
    }
    payment_webhook_events {
        uuid id PK
        text provider_event_id UK
        uuid payment_id FK
    }
```

### 7.1 `orders` — RF-ORD-01 a 04, RF-ORD-09, RF-CHK-01 a 05, RF-CHK-08

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `order_number` | `text` | No | Único. Legible para el cliente: `2026-000123`, generado con una secuencia de PostgreSQL |
| `user_id` | `uuid` | Sí | FK → `users`. Nulo en compras de invitado (RF-CHK-02) |
| `company_id` | `uuid` | Sí | FK → `companies` (etapa 3). Se crea la columna desde ahora para no migrar datos después |
| `cart_id` | `uuid` | Sí | FK → `carts`. Índice único parcial `(cart_id) WHERE status <> 'cancelled'`: un pedido activo por carrito (RF-CHK-08). Nulo en pedidos que no salen de un carrito, como una cotización aceptada (etapa 3) |
| `customer_email` | `citext` | No | A donde se envían las notificaciones, aunque sea invitado |
| `locale` | `locale` | No | Idioma en que se hizo el pedido. Define el idioma de los emails del pedido, sobre todo para invitados (RF-I18N-06, RN-13) |
| `status` | `order_status` | No | Por defecto `pending_payment`. Transiciones válidas controladas en el dominio (RF-ORD-02) |
| `payment_method` | `payment_method` | No | Elegido en el checkout |
| `currency` | `char(3)` | No | `USD` (RN-06) |
| `prices_include_tax` | `boolean` | No | `true` en B2C, `false` en B2B (RN-15). Dice cómo leer el subtotal, el descuento y el envío |
| `subtotal_cents` | `integer` | No | Suma de líneas antes de descuentos |
| `discount_cents` | `integer` | No | Descuento total (cupón y promociones) |
| `shipping_cents` | `integer` | No | Con o sin IVA según `prices_include_tax` |
| `shipping_tax_rate_bps` | `integer` | No | Copia de la tarifa de IVA del envío |
| `shipping_tax_sri_code` | `text` | No | Copia del código de tarifa del SRI |
| `shipping_tax_cents` | `integer` | No | IVA del envío |
| `tax_cents` | `integer` | No | IVA total: el de las líneas más el del envío |
| `total_cents` | `integer` | No | `CHECK (total_cents = subtotal_cents - discount_cents + shipping_cents + CASE WHEN prices_include_tax THEN 0 ELSE tax_cents END)` |
| `coupon_code` | `text` | Sí | Copia del código usado |
| `shipping_method_name` | `text` | No | Copia, en el idioma del pedido |
| `shipping_address` | `jsonb` | Sí | Copia completa de la dirección. Nulo si es retiro en tienda |
| `billing_id_type` | `id_type` | No | **Datos SRI** (RF-ORD-09): copia del perfil de facturación |
| `billing_id_number` | `text` | Sí | Nulo solo para consumidor final |
| `billing_legal_name` | `text` | No | |
| `billing_email` | `citext` | No | |
| `billing_address` | `text` | No | |
| `billing_phone` | `text` | Sí | E.164 (decisión 2.12) |
| `sri_payment_method_code` | `text` | No | Código de forma de pago del catálogo del SRI, derivado del método de pago |
| `payment_term_days` | `smallint` | Sí | Plazo en días. Solo en pedidos a crédito (etapa 3) |
| `invoice_status` | `invoice_status` | No | Por defecto `pending`, listo para la integración futura |
| `invoice_access_key` | `text` | Sí | Clave de acceso de 49 dígitos que asignará el SRI |
| `purchase_order_number` | `text` | Sí | Orden de compra del cliente B2B (RF-CHK-07, etapa 3) |
| `customer_notes` | `text` | Sí | |
| `tracking_number` | `text` | Sí | RF-ORD-05 (etapa 4) |
| `carrier` | `text` | Sí | RF-ORD-05 (etapa 4) |
| `placed_at` | `timestamptz` | No | |
| `paid_at` | `timestamptz` | Sí | |
| `shipped_at` | `timestamptz` | Sí | |
| `delivered_at` | `timestamptz` | Sí | |
| `cancelled_at` | `timestamptz` | Sí | |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

**Por qué la dirección de envío es `jsonb` y la de facturación son columnas:** la de envío solo se muestra y se imprime, nunca se filtra por sus campos internos. La de facturación tiene un formato que el SRI exige campo por campo, así que conviene que el esquema lo valide.

**Máquina de estados:**

```mermaid
stateDiagram-v2
    [*] --> pending_payment
    [*] --> pending_approval : B2B sobre el límite
    [*] --> confirmed : B2B a crédito
    pending_approval --> pending_payment : aprobado, pago inmediato
    pending_approval --> confirmed : aprobado, a crédito
    pending_approval --> cancelled : rechazado
    pending_payment --> paid : webhook de Stripe / confirmación manual / total $0
    pending_payment --> cancelled : reserva vencida / cancela el cliente
    paid --> preparing
    confirmed --> preparing
    confirmed --> cancelled
    paid --> cancelled : cancela el cliente (RF-ORD-04)
    preparing --> shipped
    shipped --> delivered
    paid --> refunded
    preparing --> refunded
    shipped --> refunded
    delivered --> refunded
    cancelled --> [*]
    delivered --> [*]
    refunded --> [*]
```

Cancelar un pedido ya pagado dispara el reembolso en Stripe (etapa 4). Hasta entonces, lo hace el admin manualmente. Los pagos que llegan tarde sí se reembolsan de forma automática desde la etapa 2 (decisión 2.13).

**Pedidos B2B (etapa 3).** `confirmed` significa "aceptado a crédito, aún sin pagar": permite preparar y enviar sin decir que está pagado, y la deuda se sigue en `receivables`. El stock se descuenta al confirmar, en la misma transacción que valida el cupo. Un pedido en `pending_approval` no reserva stock, porque la aprobación puede tardar días: el stock se valida y se reserva al aprobarse.

**Pedidos con total $0 (RF-CHK-09).** Se crean y pasan a `paid` en la misma transacción del checkout, con `payment_method = 'none'` y sin fila en `payments`.

### 7.2 `order_items` — RF-ORD-01, RF-ORD-09

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `order_id` | `uuid` | No | FK → `orders` (`ON DELETE CASCADE`) |
| `variant_id` | `uuid` | Sí | FK → `product_variants` (`ON DELETE SET NULL`). Solo referencia |
| `product_name` | `text` | No | Copia, en el idioma del pedido. Es lo que ve el cliente en sus pedidos y emails |
| `variant_label` | `text` | Sí | Copia, en el idioma del pedido: "Talla M / Azul" o "Size M / Blue" |
| `invoice_description` | `text` | No | Copia **siempre en español** de nombre y variante: "Camisa azul, talla M". Es la descripción de la línea en la factura del SRI (RN-13) |
| `sku` | `text` | No | Copia. Código principal en la factura del SRI |
| `quantity` | `integer` | No | `CHECK (quantity > 0)` |
| `unit_price_cents` | `integer` | No | Precio unitario al momento de la compra, con o sin IVA según `orders.prices_include_tax` |
| `discount_cents` | `integer` | No | Descuento prorrateado a esta línea, en el mismo modo que el precio |
| `net_cents` | `integer` | No | Base imponible de la línea: sin IVA y después del descuento |
| `tax_rate_bps` | `integer` | No | Copia de la tarifa |
| `tax_sri_code` | `text` | No | Copia del código de tarifa del SRI |
| `tax_cents` | `integer` | No | IVA de la línea |
| `line_total_cents` | `integer` | No | `CHECK (line_total_cents = net_cents + tax_cents)` |
| `created_at` | `timestamptz` | No | |

**Cálculo de la línea (RN-15):**

| Modo | Total | Base (`net_cents`) | IVA |
| --- | --- | --- | --- |
| B2C, precios con IVA | `cantidad × precio − descuento` | `round(total × 10000 / (10000 + tarifa_bps))` | `total − base` |
| B2B, precios sin IVA | `base + IVA` | `cantidad × precio − descuento` | `round(base × tarifa_bps / 10000)` |

Ejemplo B2C con IVA del 15 %: 3 × $19,99 = $59,97; base $52,15; IVA $7,82. El envío se calcula igual.

**Por qué dos textos por línea:** si un cliente compra en inglés, su historial y sus emails deben decir "Blue shirt", pero la factura electrónica del SRI debe decir "Camisa azul". Guardar ambos al crear el pedido evita depender de que la traducción siga existiendo cuando se emita la factura.

**Por qué el descuento se prorratea por línea:** el SRI calcula el IVA por línea, después del descuento. Si un cupón de $10 aplica a un pedido con productos de distinta tarifa, cada línea debe saber cuánto descuento le corresponde para que el IVA cuadre.

### 7.3 `order_status_history` — RF-ORD-03

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `order_id` | `uuid` | No | FK → `orders` (`ON DELETE CASCADE`) |
| `from_status` | `order_status` | Sí | Nulo en la creación |
| `to_status` | `order_status` | No | |
| `changed_by` | `uuid` | Sí | FK → `users`. Nulo si fue el sistema (webhook, job) |
| `note` | `text` | Sí | |
| `created_at` | `timestamptz` | No | |

### 7.4 `payments` — RF-PAY-01 a 04

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `order_id` | `uuid` | No | FK → `orders` |
| `provider` | `payment_provider` | No | |
| `provider_payment_id` | `text` | Sí | Único. ID del PaymentIntent de Stripe (`pi_...`). Nulo en transferencias |
| `amount_cents` | `integer` | No | |
| `refunded_cents` | `integer` | No | Por defecto 0 (reembolsos en etapa 4) |
| `currency` | `char(3)` | No | |
| `status` | `payment_status` | No | |
| `failure_reason` | `text` | Sí | Mensaje de Stripe si falló |
| `transfer_receipt_key` | `text` | Sí | Ruta del comprobante en el bucket **privado** de R2 (RF-PAY-04, etapa 4) |
| `confirmed_by` | `uuid` | Sí | FK → `users`. Operador que confirmó una transferencia |
| `provider_data` | `jsonb` | Sí | Respuesta relevante de Stripe (método de pago, últimos 4 dígitos, marca). Nunca el número de tarjeta |
| `created_at` | `timestamptz` | No | |
| `updated_at` | `timestamptz` | No | |

Un pedido puede tener varios pagos: por ejemplo, un primer intento fallido y un segundo exitoso.

### 7.5 `payment_webhook_events` — RF-PAY-02

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `provider` | `payment_provider` | No | |
| `provider_event_id` | `text` | No | Único. ID del evento de Stripe (`evt_...`) |
| `type` | `text` | No | `payment_intent.succeeded`, `charge.refunded`, etc. |
| `payment_id` | `uuid` | Sí | FK → `payments`, una vez identificado |
| `payload` | `jsonb` | No | Evento completo, para depurar y reprocesar |
| `processed_at` | `timestamptz` | Sí | Nulo = recibido pero aún no procesado |
| `error` | `text` | Sí | |
| `received_at` | `timestamptz` | No | |

**Flujo del webhook:** (1) verificar la firma de Stripe; (2) insertar el evento con `ON CONFLICT DO NOTHING`; (3) encolar su procesamiento en BullMQ, salvo que el evento ya exista con `processed_at`; (4) responder 200. Responder rápido evita que Stripe reintente por tiempo de espera.

**Un evento guardado no es un evento procesado.** Si el proceso cae entre los pasos 2 y 3, el reintento de Stripe encuentra la fila sin `processed_at` y la vuelve a encolar. Además, un job cada minuto encola los eventos sin procesar con más de un minuto de antigüedad (RF-PAY-08). Encolar dos veces es inofensivo: el job bloquea la fila del evento y termina si ya tiene `processed_at`.

### 7.6 `idempotency_keys` — RF-CHK-05

Registro de las peticiones con `Idempotency-Key` y su respuesta, para devolverla en los reintentos. El flujo completo está en la decisión 2.5. Una fila existe solo cuando hay una respuesta definitiva que devolver; mientras la primera petición está en curso, su fila aún no está confirmada y PostgreSQL hace esperar a los duplicados.

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `key` | `uuid` | No | La clave que genera Angular por intento de compra. PK compuesta |
| `owner_id` | `text` | No | `user:{id}` o `guest:{guest_token}`. PK compuesta. Evita que un usuario lea la respuesta de otro adivinando su clave |
| `endpoint` | `text` | No | `POST /api/v1/checkout`. Impide reutilizar una clave en otro endpoint |
| `request_hash` | `text` | No | SHA-256 del body normalizado. Misma clave con hash distinto: `422` |
| `response_code` | `smallint` | No | `201` o un `4xx` definitivo; nunca `5xx` |
| `response_body` | `jsonb` | No | La respuesta exacta que se devuelve en los reintentos |
| `order_id` | `uuid` | Sí | FK → `orders` (`ON DELETE SET NULL`). El pedido creado, si lo hubo; útil para soporte |
| `created_at` | `timestamptz` | No | |
| `expires_at` | `timestamptz` | No | `created_at` + 24 horas. Un job diario de BullMQ borra las vencidas |

---

## 8. Notificaciones (etapa 1)

### 8.1 `email_logs` — RF-NOTIF-01, RF-NOTIF-02

El envío lo coordina BullMQ (con sus propios reintentos), pero se deja registro en la base de datos para soporte y depuración: "¿le llegó el correo al cliente?".

| Campo | Tipo | Nulo | Descripción |
| --- | --- | --- | --- |
| `id` | `uuid` | No | PK |
| `user_id` | `uuid` | Sí | FK → `users` |
| `to_email` | `citext` | No | |
| `template` | `text` | No | `order_confirmation`, `password_reset`, ... Cada plantilla existe en `es` y `en` |
| `locale` | `locale` | No | Idioma en que se envió (RF-I18N-06) |
| `related_entity` | `text` | Sí | `order`, `user` |
| `related_id` | `uuid` | Sí | |
| `status` | `email_status` | No | |
| `provider_message_id` | `text` | Sí | ID que devuelve Resend |
| `error` | `text` | Sí | |
| `attempts` | `smallint` | No | |
| `created_at` | `timestamptz` | No | |
| `sent_at` | `timestamptz` | Sí | |

---

## 9. Esbozo: B2B y crédito (etapas 3 y 5)

Solo nombres y relaciones. Los campos se detallan al empezar la etapa 3. Lo importante ahora es que `orders.company_id`, `orders.payment_term_days`, `orders.payment_method` y los estados `pending_approval` y `confirmed` ya existen, así que no se prevén cambios en el modelo de pedidos.

```mermaid
erDiagram
    companies ||--|{ company_members : "tiene"
    users ||--o{ company_members : "pertenece a"
    price_lists ||--o{ companies : "asignada a"
    price_lists ||--o{ price_list_items : "contiene"
    product_variants ||--o{ volume_price_tiers : "escalas"
    companies ||--o{ quotes : "solicita"
    quotes ||--|{ quote_items : "contiene"
    companies ||--o| credit_accounts : "tiene"
    credit_accounts ||--o{ receivables : "genera"
    orders ||--o| receivables : "origina"
    credit_accounts ||--o{ credit_payments : "recibe"
    credit_payments ||--o{ payment_allocations : "se aplica en"
    receivables ||--o{ payment_allocations : "cubierta por"
    receivables ||--o{ late_fee_charges : "genera mora"
```

| Tabla | Propósito | Requerimientos |
| --- | --- | --- |
| `companies` | Empresa B2B: RUC, razón social, estado de la solicitud, lista de precios asignada, ruta de documentos en el bucket privado | RF-B2B-01, 02, 04 |
| `company_members` | Relación usuario–empresa con rol (`buyer`, `company_admin`) y límite de aprobación | RF-B2B-03, 05 |
| `price_lists` / `price_list_items` | Listas de precios: precio fijo o porcentaje de descuento por producto o categoría | RF-PRC-02 |
| `volume_price_tiers` | Escalas por volumen y cantidad mínima o múltiplo de empaque | RF-PRC-03, 04 |
| `quotes` / `quote_items` | Cotizaciones con estado, precios ajustados y vigencia (`valid_until_date` de tipo `date`, decisión 2.11) | RF-QUO-01 a 04 |
| `credit_accounts` | Cupo, plazo, saldo y estado; la fila que se bloquea con `SELECT ... FOR UPDATE` | RF-CRE-01, 03 |
| `receivables` | Cuenta por cobrar de cada pedido a crédito: monto, `due_date` (tipo `date`, decisión 2.11) y saldo | RF-CRE-02, 04 |
| `credit_payments` | Pagos recibidos de la empresa | RF-CRE-05, 10 |
| `payment_allocations` | A qué deudas (y a qué parte: mora o capital) se aplicó cada pago | RF-CRE-07, RN-10 |
| `late_fee_charges` | Cargos de mora, separados de la deuda original | RF-CRE-08, RN-11 |

---

## 10. Índices

Además de las PK, las FK y los `UNIQUE` ya indicados en cada tabla:

| Tabla | Índice | Para qué |
| --- | --- | --- |
| `product_translations` | GIN `(search_vector)` | Búsqueda full-text por idioma (RF-CAT-05, RF-I18N-09) |
| `product_translations` | GIN `(name gin_trgm_ops)` | Tolerancia a errores y autocompletado (RF-CAT-05, 10) |
| `product_translations` | Único `(locale, slug)` | Resolver la URL de la ficha en cada idioma |
| `category_translations` | Único `(locale, slug)` | Resolver la URL de la categoría en cada idioma |
| `attribute_translations` | Único `(locale, slug)` | Resolver los filtros de la URL en cada idioma |
| `product_variants` | GIN `(sku gin_trgm_ops)` | Búsqueda por SKU parcial |
| `products` | `(status, category_id, published_at DESC)` | Listado de la tienda por categoría y novedad |
| `products` | `(status, sold_count DESC)` | Orden por más vendidos |
| `product_variants` | `(product_id)` | Variantes de un producto |
| `addresses` | Único parcial `(user_id) WHERE is_default_shipping` | Un domicilio por defecto |
| `billing_profiles` | Único parcial `(user_id) WHERE is_default` | Un perfil de facturación por defecto |
| `carts` | Único parcial `(user_id) WHERE status = 'active'` | Un carrito activo por usuario |
| `carts` | Único parcial `(guest_token) WHERE status = 'active'` | Un carrito activo por invitado |
| `coupon_redemptions` | `(coupon_id, user_id)` y `(coupon_id, customer_email)` | Usos por cliente |
| `payment_webhook_events` | `(received_at) WHERE processed_at IS NULL` | Job de recuperación de webhooks |
| `stock_reservations` | `(status, expires_at) WHERE status = 'active'` | Job de liberación de reservas vencidas |
| `orders` | Único parcial `(cart_id) WHERE status <> 'cancelled'` | Un pedido activo por carrito (RF-CHK-08) |
| `orders` | `(user_id, placed_at DESC)` | "Mis pedidos" |
| `idempotency_keys` | `(expires_at)` | Job diario de limpieza de claves vencidas |
| `orders` | `(status, placed_at DESC)` | Gestión de pedidos en el admin |
| `inventory_movements` | `(variant_id, created_at DESC)` | Historial de stock de una variante |
| `refresh_tokens` | `(user_id) WHERE revoked_at IS NULL` | Sesiones activas |
| `product_images` | `(product_id, position)` | Galería ordenada |

---

## 11. Resumen de tablas

| # | Tabla | Módulo NestJS | Etapa |
| --- | --- | --- | --- |
| 1 | `users` | `users` | 1 |
| 2 | `refresh_tokens` | `auth` | 1 |
| 3 | `verification_tokens` | `auth` | 1 |
| 4 | `addresses` | `users` | 1 |
| 5 | `billing_profiles` | `users` | 1 |
| 6 | `categories` | `catalog` | 2 |
| 7 | `category_translations` | `catalog` | 2 |
| 8 | `brands` | `catalog` | 2 |
| 9 | `tax_rates` | `pricing` | 2 |
| 10 | `products` | `catalog` | 2 |
| 11 | `product_translations` | `catalog` | 2 |
| 12 | `product_variants` | `catalog` | 2 |
| 13 | `attributes` | `catalog` | 2 |
| 14 | `attribute_translations` | `catalog` | 2 |
| 15 | `attribute_values` | `catalog` | 2 |
| 16 | `attribute_value_translations` | `catalog` | 2 |
| 17 | `variant_attribute_values` | `catalog` | 2 |
| 18 | `product_images` | `catalog` | 2 |
| 19 | `product_image_sizes` | `catalog` | 2 |
| 20 | `inventory_levels` | `inventory` | 2 |
| 21 | `inventory_movements` | `inventory` | 2 |
| 22 | `stock_reservations` | `inventory` | 2 |
| 23 | `carts` | `cart` | 2 |
| 24 | `cart_items` | `cart` | 2 |
| 25 | `coupons` | `promotions` | 2 |
| 26 | `coupon_products` | `promotions` | 2 |
| 27 | `coupon_categories` | `promotions` | 2 |
| 28 | `coupon_redemptions` | `promotions` | 2 |
| 29 | `shipping_methods` | `shipping` | 2 |
| 30 | `shipping_method_translations` | `shipping` | 2 |
| 31 | `shipping_rates` | `shipping` | 2 |
| 32 | `orders` | `orders` | 2 |
| 33 | `order_items` | `orders` | 2 |
| 34 | `order_status_history` | `orders` | 2 |
| 35 | `payments` | `payments` | 2 |
| 36 | `payment_webhook_events` | `payments` | 2 |
| 37 | `idempotency_keys` | `common/idempotency` | 2 |
| 38 | `email_logs` | `notifications` | 1 |

Las tablas de reseñas, lista de deseos, auditoría y reembolsos desde el panel (etapa 4) se diseñan al llegar a esa etapa.
