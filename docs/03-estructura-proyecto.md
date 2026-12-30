# Estructura del proyecto — kipu-commerce

Organización del monorepo `kipu-commerce`: dónde vive cada pieza, por qué está ahí y las reglas para que el código siga ordenado a medida que crece. Complementa a `01-requerimientos.md` (qué construir) y `02-modelo-datos.md` (cómo se guardan los datos).

## Índice

1. [Vista general del monorepo](#1-vista-general-del-monorepo)
2. [Archivos de la raíz](#2-archivos-de-la-raíz)
3. [Backend: `apps/api`](#3-backend-appsapi)
4. [Frontend: `apps/web`](#4-frontend-appsweb)
5. [Código compartido: `packages/shared`](#5-código-compartido-packagesshared)
6. [Variables de entorno](#6-variables-de-entorno)
7. [Convenciones de código y Git](#7-convenciones-de-código-y-git)
8. [Cómo crear el esqueleto paso a paso](#8-cómo-crear-el-esqueleto-paso-a-paso)

---

## 1. Vista general del monorepo

```
kipu-commerce/
├── apps/
│   ├── api/                    # Backend NestJS (monolito modular)
│   └── web/                    # Frontend Angular 22 (tienda + /admin, SSR)
├── packages/
│   └── shared/                 # Tipos, enums y constantes compartidos (@kipu/shared)
├── docs/
│   ├── 01-requerimientos.md
│   ├── 02-modelo-datos.md
│   ├── 03-estructura-proyecto.md
│   └── adr/                    # Registros de decisiones de arquitectura
├── .github/
│   └── workflows/
│       └── ci.yml              # Lint, pruebas y build en cada push y PR
├── docker-compose.yml          # PostgreSQL + Redis para desarrollo local
├── pnpm-workspace.yaml         # Declara qué carpetas son paquetes del monorepo
├── package.json                # Scripts que orquestan todo el monorepo
├── tsconfig.base.json          # Opciones de TypeScript comunes
├── eslint.config.mjs           # Reglas de lint comunes
├── .prettierrc                 # Formato de código
├── .editorconfig
├── .nvmrc                      # Versión de Node.js
├── .gitignore
└── README.md
```

**Gestor del monorepo:** pnpm workspaces. Cada app usa su propia CLI (`nest`, `ng`) y pnpm se encarga de instalar las dependencias una sola vez y de enlazar `@kipu/shared` en las dos apps. Si el CI se vuelve lento, se agrega Turborepo encima sin cambiar la estructura.

**Cómo se relacionan los paquetes:**

```mermaid
flowchart LR
    web["apps/web<br/>Angular"] -->|importa tipos| shared["packages/shared<br/>@kipu/shared"]
    api["apps/api<br/>NestJS"] -->|importa tipos| shared
    web -->|HTTP /api/v1| api
    api --> pg[(PostgreSQL)]
    api --> redis[(Redis<br/>BullMQ)]
    api --> r2[(Cloudflare R2)]
    api --> stripe[Stripe]
    api --> resend[Resend]
```

`shared` no depende de nadie. `web` y `api` dependen de `shared`, pero **nunca uno del otro**: se comunican solo por HTTP.

---

## 2. Archivos de la raíz

### 2.1 `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### 2.2 `package.json` (raíz)

La raíz no tiene código, solo scripts que ejecutan tareas en todos los paquetes:

```json
{
  "name": "kipu-commerce",
  "private": true,
  "packageManager": "pnpm@<versión instalada>",
  "engines": { "node": "^22.22.3 || ^24.15.0 || >=26.0.0" },
  "scripts": {
    "build:shared": "pnpm --filter @kipu/shared build",
    "dev": "pnpm build:shared && pnpm --parallel --filter @kipu/shared --filter api --filter web dev",
    "build": "pnpm -r build",
    "lint": "pnpm build:shared && pnpm -r lint",
    "test": "pnpm build:shared && pnpm -r test",
    "format": "prettier --write .",
    "db:generate": "pnpm build:shared && pnpm --filter api db:generate",
    "db:migrate": "pnpm build:shared && pnpm --filter api db:migrate",
    "db:seed": "pnpm build:shared && pnpm --filter api db:seed"
  }
}
```

- `pnpm -r <script>` ejecuta el script en todos los paquetes que lo tengan.
- `pnpm --filter api <script>` lo ejecuta solo en `apps/api`.
- `build:shared` compila `@kipu/shared` antes que nada, porque las apps y Drizzle Kit lo importan ya compilado (sección 5).
- `.nvmrc` contiene `26`. El rango de `engines` es el que exige Angular 22.

### 2.3 `docker-compose.yml`

Solo para desarrollo local. En producción, la base de datos y Redis serán servicios administrados (ver la decisión abierta de despliegue).

```yaml
services:
  postgres:
    image: postgres:18-alpine      # 18 trae uuidv7() nativo
    environment:
      POSTGRES_USER: kipu
      POSTGRES_PASSWORD: kipu
      POSTGRES_DB: kipu
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql]   # desde la 18 ya no es .../data

  redis:
    image: redis:8-alpine
    command: ["redis-server", "--maxmemory-policy", "noeviction"]  # requerido por BullMQ
    ports: ["6379:6379"]

volumes:
  pgdata:
```

### 2.4 `.github/workflows/ci.yml`

Pasos del pipeline, en orden:

1. Instalar pnpm y la versión de Node.js de `.nvmrc`, y luego `pnpm install --frozen-lockfile`.
2. Levantar PostgreSQL y Redis como servicios del job.
3. `pnpm lint`
4. `pnpm db:migrate`, contra la base de datos del job.
5. `pnpm test`, con pruebas unitarias y e2e.
6. `pnpm build`

Los pasos 3 a 5 compilan antes `@kipu/shared` a través de los scripts de la raíz.

---

## 3. Backend: `apps/api`

### 3.1 Estructura general

```
apps/api/
├── src/
│   ├── main.ts                     # Arranque: cookies, CORS, Helmet, validación, Swagger, rawBody
│   ├── app.module.ts               # Importa los módulos de infraestructura y de dominio
│   │
│   ├── config/                     # Configuración tipada y validada al arrancar
│   │   ├── env.validation.ts       # Falla el arranque si falta una variable
│   │   ├── app.config.ts
│   │   ├── database.config.ts
│   │   ├── redis.config.ts
│   │   ├── stripe.config.ts
│   │   ├── storage.config.ts
│   │   ├── mail.config.ts
│   │   └── store.config.ts         # STORE_TIMEZONE, moneda, datos de la tienda
│   │
│   ├── database/
│   │   ├── database.module.ts      # Provee la instancia de Drizzle (DRIZZLE) a toda la app
│   │   ├── schema.ts               # Reexporta los esquemas de todos los módulos
│   │   ├── migrations/             # Generadas por Drizzle Kit; se versionan en Git
│   │   └── seeds/                  # Datos de ejemplo: categorías, productos, admin inicial
│   │
│   ├── common/                     # Piezas transversales, sin lógica de negocio
│   │   ├── decorators/             # @CurrentUser, @Roles, @Public, @Idempotent, @IsE164Phone
│   │   ├── guards/                 # JwtAuthGuard, RolesGuard, CsrfGuard
│   │   ├── filters/                # Filtro global de excepciones (formato de error uniforme)
│   │   ├── interceptors/           # Logging con ID de correlación, serialización
│   │   ├── pipes/
│   │   ├── idempotency/            # Tabla idempotency_keys y servicio (decisión 2.5 del modelo)
│   │   └── utils/                  # money.ts (centavos), dates.ts (zona de la tienda), hash.ts
│   │
│   ├── integrations/               # Adaptadores a servicios externos (patrón strategy, RNF-13)
│   │   ├── payments/               # PaymentGateway (interfaz) + StripeGateway
│   │   ├── storage/                # StorageService (interfaz) + R2StorageService
│   │   ├── mail/                   # MailService + ResendMailService + plantillas es/en
│   │   └── queue/                  # Configuración de BullMQ y nombres de colas
│   │
│   ├── modules/                    # Un módulo por dominio de negocio (RNF-01)
│   │   ├── auth/
│   │   ├── users/
│   │   ├── catalog/
│   │   ├── pricing/
│   │   ├── inventory/
│   │   ├── cart/
│   │   ├── promotions/
│   │   ├── shipping/
│   │   ├── checkout/
│   │   ├── orders/
│   │   ├── payments/
│   │   ├── notifications/
│   │   └── reports/
│   │
│   └── i18n/                       # Traducciones de mensajes de la API (nestjs-i18n)
│       ├── es/
│       │   ├── errors.json
│       │   └── validation.json
│       └── en/
│           ├── errors.json
│           └── validation.json
│
├── test/                           # Pruebas e2e (checkout, pagos, idempotencia, concurrencia)
├── drizzle.config.ts               # Dónde están los esquemas y dónde generar migraciones
├── Dockerfile
├── .env.example
├── nest-cli.json
├── package.json
└── tsconfig.json
```

**La diferencia entre `common/`, `integrations/` y `modules/`:**

| Carpeta | Qué contiene | Pregunta para decidir |
| --- | --- | --- |
| `common/` | Herramientas que usa cualquier módulo | ¿Lo necesitaría cualquier API, no solo un e-commerce? |
| `integrations/` | Código que habla con un servicio externo | ¿Cambiaría si cambio de proveedor (Stripe, R2, Resend)? |
| `modules/` | Reglas de negocio de kipu-commerce | ¿Lo entendería un dueño de tienda? |

### 3.2 Módulos de dominio

| Módulo | Requerimientos | Tablas que le pertenecen | Etapa |
| --- | --- | --- | --- |
| `auth` | AUTH | `refresh_tokens`, `verification_tokens` | 1 |
| `users` | USR, ADM-04 | `users`, `addresses`, `billing_profiles` | 1 |
| `catalog` | CAT, I18N-04/05/09 | `categories`, `brands`, `products`, `product_variants`, `attributes`, `attribute_values`, `variant_attribute_values`, `product_images`, `product_image_sizes` y sus `*_translations` | 2 |
| `pricing` | PRC | `tax_rates` (listas de precios B2B en etapa 3) | 2 |
| `inventory` | INV | `inventory_levels`, `inventory_movements`, `stock_reservations` | 2 |
| `cart` | CART | `carts`, `cart_items` | 2 |
| `promotions` | PROMO | `coupons`, `coupon_products`, `coupon_categories`, `coupon_redemptions` | 2 |
| `shipping` | CHK-03 | `shipping_methods`, `shipping_method_translations`, `shipping_rates` | 2 |
| `checkout` | CHK | Ninguna propia: orquesta los demás módulos | 2 |
| `orders` | ORD | `orders`, `order_items`, `order_status_history` | 2 |
| `payments` | PAY | `payments`, `payment_webhook_events` | 2 |
| `notifications` | NOTIF, I18N-06 | `email_logs` | 1 |
| `reports` | ADM-05/08 | Ninguna propia: solo consultas de lectura | 4 |
| `companies` | B2B | `companies`, `company_members` | 3 |
| `quotes` | QUO | `quotes`, `quote_items` | 3 |
| `credit` | CRE | `credit_accounts`, `receivables`, `credit_payments`, `payment_allocations`, `late_fee_charges` | 3 y 5 |
| `reviews`, `wishlist` | REV, WISH | Se diseñan en la etapa 4 | 4 |

Los módulos de etapas posteriores no se crean hasta llegar a ellas.

### 3.3 Estructura interna de un módulo

Todos los módulos siguen la misma forma. Ejemplo con `orders`:

```
modules/orders/
├── orders.module.ts                # Declara providers y exporta OrdersService
├── orders.schema.ts                # Tablas Drizzle: orders, order_items, order_status_history
├── orders.repository.ts            # Consultas a SUS tablas (Drizzle)
├── orders.service.ts               # Casos de uso: crear, cancelar, cambiar estado
├── orders.controller.ts            # Rutas de la tienda: GET /api/v1/orders, ...
├── admin-orders.controller.ts      # Rutas del admin: GET /api/v1/admin/orders, ...
├── dto/
│   ├── order-response.dto.ts
│   ├── update-order-status.dto.ts
│   └── list-orders-query.dto.ts
├── domain/                         # Lógica pura: sin NestJS, sin base de datos
│   ├── order-status.machine.ts     # Transiciones válidas (RF-ORD-02)
│   └── order-totals.ts             # Cálculo de totales e IVA por línea
├── events/
│   ├── order-paid.event.ts         # Lo emite orders tras el COMMIT
│   └── order-cancelled.event.ts
└── __tests__/
    ├── order-status.machine.spec.ts
    └── order-totals.spec.ts
```

**El flujo de una petición, capa por capa:**

```mermaid
flowchart LR
    C[Controller] -->|DTO validado| S[Service]
    S -->|reglas de negocio| D[domain/]
    S -->|leer y escribir| R[Repository]
    R --> DB[(PostgreSQL)]
    S -->|publica| E[Eventos]
```

| Capa | Responsabilidad | No debe |
| --- | --- | --- |
| **Controller** | Recibir HTTP, validar el DTO, aplicar guards, llamar al service, devolver la respuesta | Tener lógica de negocio ni consultar la base de datos |
| **Service** | Orquestar un caso de uso: transacciones, llamar al dominio, al repository y a otros módulos | Construir SQL ni conocer detalles de HTTP |
| **domain/** | Reglas puras: calcular totales, validar transiciones, aplicar un cupón | Importar NestJS, Drizzle ni nada con efectos |
| **Repository** | Consultas Drizzle a las tablas del módulo | Tomar decisiones de negocio |

**Por qué `domain/` está separado:** las reglas más delicadas (precios, IVA, cupones, aplicación de pagos FIFO, mora) quedan como funciones puras. Se prueban con tests unitarios rápidos, sin base de datos ni mocks, y RNF-08 pide justamente esas pruebas.

**Por qué no una arquitectura hexagonal completa:** con interfaces y adaptadores para cada repository, el proyecto duplicaría archivos sin un beneficio real, porque Drizzle y PostgreSQL no se van a reemplazar. El patrón de adaptadores se usa solo donde sí hay proveedores intercambiables: `integrations/` (RNF-13).

### 3.4 Reglas entre módulos

1. **Cada tabla tiene un solo dueño.** Solo el repository de `orders` escribe en `orders`. Si `checkout` necesita crear un pedido, llama a `OrdersService`.
2. **Un módulo usa a otro a través de su service exportado**, nunca de su repository.
3. **Lo que debe cumplirse junto va en una transacción; lo demás, en eventos** (`@nestjs/event-emitter`). Cada evento tiene un solo emisor y se publica después del `COMMIT`:

   ```mermaid
   flowchart LR
       P[payments<br/>webhook de Stripe] -->|"markPaid(tx)"| O[orders<br/>estado: paid]
       O -->|"consumeReservation(tx)"| I[inventory<br/>consume la reserva]
       O -->|"confirmRedemption(tx)"| PR[promotions<br/>confirma el cupón]
       O -.->|OrderPaid| N[notifications<br/>email de confirmación]
       O -.->|OrderPaid| C[catalog<br/>sold_count]
   ```

   Línea continua: llamada directa dentro de la misma transacción. Línea punteada: evento. El stock y los cupones **no** dependen de un evento, porque los eventos en memoria se pierden si el proceso cae, y un pedido pagado quedaría con su reserva sin consumir (RN-16). Las llamadas van en un solo sentido, `payments` → `orders` → `inventory` y `promotions`, así que no hay dependencias circulares.
4. **Las consultas de lectura pueden unir tablas de varios módulos** (por ejemplo, el reporte de ventas en `reports`), pero nunca escribir en ellas.
5. **`checkout` es un orquestador:** no tiene tablas propias. Coordina `cart`, `pricing`, `promotions`, `shipping`, `inventory` y `orders` dentro de una transacción, junto con la idempotencia. También es dueño del job que vence los pedidos sin pagar (`checkout/jobs/expire-order.processor.ts`), porque necesita a `payments`, `orders` y `cart` a la vez (decisión 2.13 del modelo).

### 3.5 Base de datos con Drizzle

- **Cada módulo define sus tablas** en `<módulo>.schema.ts`. `database/schema.ts` las reexporta para que Drizzle Kit las encuentre:

  ```ts
  // database/schema.ts
  export * from '../modules/users/users.schema';
  export * from '../modules/catalog/catalog.schema';
  export * from '../modules/orders/orders.schema';
  // ...
  ```

- **Los enums vienen de `@kipu/shared`**, así la base de datos y el frontend usan los mismos valores (sección 5):

  ```ts
  import { ORDER_STATUSES } from '@kipu/shared';
  export const orderStatus = pgEnum('order_status', ORDER_STATUSES);
  ```

- **Migraciones:** `pnpm db:generate` compara los esquemas con la última migración y genera el SQL en `database/migrations/`. Se revisa ese SQL antes de aplicarlo con `pnpm db:migrate`. Las migraciones se suben a Git y **nunca se editan** después de aplicarse en un ambiente compartido: si algo está mal, se crea una migración nueva.
- **La primera migración** activa las extensiones (`citext`, `unaccent`, `pg_trgm`) y crea la función `immutable_unaccent()` (decisión 2.6 del modelo).
- **Transacciones:** el service abre la transacción con `db.transaction(async (tx) => ...)` y pasa `tx` a los repositories que participan.

### 3.6 Rutas de la API

| Prefijo | Para quién | Ejemplo |
| --- | --- | --- |
| `/api/v1/...` | Tienda (público o cliente con sesión) | `GET /api/v1/products?category=camisas` |
| `/api/v1/admin/...` | Roles `admin` y `operator` | `PATCH /api/v1/admin/orders/:id/status` |
| `/api/v1/webhooks/...` | Servicios externos (sin sesión; se verifica la firma) | `POST /api/v1/webhooks/stripe` |
| `/api/docs` | Swagger | Solo fuera de producción |
| `/api/health` | Health check (RNF-09) | |

El webhook de Stripe necesita el **body sin procesar** para verificar la firma: se habilita con `rawBody: true` en `main.ts`.

---

## 4. Frontend: `apps/web`

### 4.1 Estructura general

```
apps/web/
├── src/
│   ├── main.ts                     # Arranque en el navegador
│   ├── main.server.ts              # Arranque en el servidor (SSR)
│   ├── server.ts                   # Servidor de SSR
│   ├── styles.scss
│   ├── locale/                     # Traducciones de la interfaz (@angular/localize)
│   │   ├── messages.xlf            # Textos fuente en español (generado con ng extract-i18n)
│   │   └── messages.en.xlf         # Traducción al inglés
│   └── app/
│       ├── app.ts                  # Componente raíz
│       ├── app.config.ts           # Providers: router, HttpClient, hidratación, zoneless
│       ├── app.config.server.ts
│       ├── app.routes.ts           # Rutas raíz con lazy loading de tienda y admin
│       ├── app.routes.server.ts    # Modo de render por ruta (RNF-12)
│       │
│       ├── core/                   # Singletons de toda la app
│       │   ├── auth/               # AuthStore (signals), guards de sesión y de rol
│       │   ├── http/               # Interceptores: credenciales, CSRF, idioma, errores
│       │   ├── i18n/               # Selector de idioma y detección inicial
│       │   └── config/             # URL de la API, llave pública de Stripe
│       │
│       ├── shared/                 # Piezas reutilizables sin lógica de negocio
│       │   ├── ui/                 # Botones, inputs, modal, paginador, toast
│       │   ├── pipes/              # money (centavos → $), phone (E.164 → formato local)
│       │   └── validators/         # Teléfono, cédula y RUC
│       │
│       ├── layouts/
│       │   ├── store-layout/       # Header, buscador, carrito, footer
│       │   └── admin-layout/       # Menú lateral y barra superior del admin
│       │
│       └── features/
│           ├── store/
│           │   ├── home/
│           │   ├── catalog/        # Listado, filtros, ficha de producto, autocompletado
│           │   ├── cart/
│           │   ├── checkout/
│           │   ├── account/        # Perfil, direcciones, facturación, mis pedidos
│           │   └── auth/           # Login, registro, verificar email, recuperar contraseña
│           └── admin/
│               ├── dashboard/
│               ├── products/
│               ├── categories/
│               ├── inventory/
│               ├── orders/
│               ├── customers/
│               ├── coupons/
│               └── shipping/
│
├── angular.json                    # Incluye la configuración de i18n: es (fuente) y en
├── package.json
└── tsconfig.json
```

### 4.2 Estructura interna de una feature

Ejemplo con la ficha de producto. Los nombres siguen la guía de estilo actual de Angular, que ya no usa sufijos como `.component`:

```
features/store/catalog/
├── catalog.routes.ts               # Rutas de la feature (lazy loading)
├── data/
│   ├── catalog-api.ts              # Llamadas HTTP con httpResource
│   └── catalog-filters.store.ts    # Estado de filtros con signals
├── product-list/
│   ├── product-list.ts
│   ├── product-list.html
│   └── product-list.scss
├── product-detail/
│   ├── product-detail.ts
│   ├── product-detail.html
│   └── product-detail.scss
└── components/                     # Piezas usadas solo en esta feature
    ├── product-card/
    ├── variant-selector/
    └── search-autocomplete/        # RxJS: debounceTime + switchMap (RF-CAT-10)
```

**Regla de dependencias:** `features/` puede importar de `core/` y `shared/`; `shared/` no importa de `features/`; una feature no importa de otra. Si dos features necesitan lo mismo, ese algo pasa a `shared/`.

### 4.3 Rutas, render e idioma

**Rutas raíz** (`app.routes.ts`): la tienda y el admin se cargan bajo demanda.

```ts
export const routes: Routes = [
  { path: 'admin', canMatch: [roleGuard('admin', 'operator')],
    loadChildren: () => import('./features/admin/admin.routes') },
  { path: '', loadChildren: () => import('./features/store/store.routes') },
];
```

**Modo de render por ruta** (`app.routes.server.ts`, RNF-12):

| Rutas | Modo | Por qué |
| --- | --- | --- |
| Términos, quiénes somos | `Prerender` | Contenido estático: se genera una vez al compilar |
| Inicio, catálogo, ficha de producto | `Server` | Necesitan SEO y datos actuales |
| Carrito, checkout, cuenta, `/admin/**` | `Client` | Son privadas, no necesitan SEO y muestran fechas locales (decisión 2.11 del modelo) |

**Idioma:** con `@angular/localize`, `ng build` genera un build por idioma, servidos bajo `/es/` y `/en/`. Los textos de las plantillas se marcan con el atributo `i18n` y, en TypeScript, con `$localize`. El contenido del catálogo no está en los archivos `.xlf`: viene traducido desde la API.

---

## 5. Código compartido: `packages/shared`

```
packages/shared/
├── src/
│   ├── enums/
│   │   ├── order-status.ts
│   │   ├── locale.ts
│   │   ├── user-role.ts
│   │   └── ...                     # Uno por enum del modelo de datos
│   ├── contracts/                  # Formas de las respuestas de la API
│   │   ├── product.ts
│   │   ├── order.ts
│   │   └── api-error.ts
│   ├── constants/
│   │   ├── image-sizes.ts          # [200, 400, 800, 1600] (RF-CAT-12)
│   │   ├── http-headers.ts         # 'Idempotency-Key'
│   │   └── ecuador-divisions.ts    # Provincias y cantones con su código INEC
│   └── index.ts
├── package.json                    # "name": "@kipu/shared"
└── tsconfig.json
```

**Cómo definir un enum para que lo usen la base de datos y Angular:**

```ts
// packages/shared/src/enums/order-status.ts
export const ORDER_STATUSES = [
  'pending_approval', 'pending_payment', 'confirmed', 'paid', 'preparing',
  'shipped', 'delivered', 'cancelled', 'refunded',
] as const;

export type OrderStatus = (typeof ORDER_STATUSES)[number];
// 'pending_approval' | 'pending_payment' | ... (un tipo unión)
```

- El backend lo pasa a `pgEnum` (sección 3.5).
- Angular usa el tipo `OrderStatus` para tipar sus datos y el arreglo para armar, por ejemplo, el filtro de estados del admin.

**Por qué un arreglo `as const` y no un `enum` de TypeScript:** los `enum` de TypeScript generan código JavaScript extra y no se pueden pasar directamente a `pgEnum`. Un arreglo `as const` es JavaScript normal y TypeScript deduce de él el tipo exacto.

**Qué no va aquí:** esquemas de Drizzle, DTOs con decoradores de `class-validator`, servicios de NestJS o componentes de Angular. Todo eso arrastraría dependencias de un lado al otro. `shared` debe tener **cero dependencias**.

**Cómo lo consumen las apps:** en el `package.json` de `api` y de `web` se agrega `"@kipu/shared": "workspace:*"`. pnpm crea un enlace a la carpeta local, sin publicar nada en npm.

**Cómo se compila:** `tsc` genera JavaScript y tipos en `dist/`, y el `package.json` apunta ahí:

```json
{
  "name": "@kipu/shared",
  "private": true,
  "type": "module",
  "exports": { ".": { "types": "./dist/index.d.ts", "default": "./dist/index.js" } },
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "dev": "tsc -p tsconfig.json --watch --preserveWatchOutput"
  }
}
```

`dist/` no se sube a Git; por eso los scripts de la raíz lo compilan primero.

---

## 6. Variables de entorno

`apps/api/.env.example` se sube a Git con todas las variables, sin valores reales. El `.env` real nunca se sube: está en `.gitignore`. La API valida las variables al arrancar y se detiene con un mensaje claro si falta alguna, así un error de configuración aparece al desplegar y no en medio de una compra.

| Variable | Ejemplo | Para qué |
| --- | --- | --- |
| `NODE_ENV` | `development` | |
| `PORT` | `3000` | |
| `APP_URL` | `http://localhost:4200` | Enlaces en los emails |
| `CORS_ORIGIN` | `http://localhost:4200` | Origen permitido |
| `DATABASE_URL` | `postgres://kipu:kipu@localhost:5432/kipu` | |
| `REDIS_URL` | `redis://localhost:6379` | BullMQ |
| `JWT_ACCESS_SECRET` | | Firma del token de acceso |
| `JWT_REFRESH_SECRET` | | Firma del refresh token |
| `COOKIE_DOMAIN` | `localhost` | Cookies de sesión |
| `STORE_TIMEZONE` | `America/Guayaquil` | RN-14 |
| `STRIPE_SECRET_KEY` | `sk_test_...` | Modo prueba en desarrollo |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` | Verificar la firma de los webhooks |
| `R2_ACCOUNT_ID` | | |
| `R2_ACCESS_KEY_ID` | | |
| `R2_SECRET_ACCESS_KEY` | | |
| `R2_PUBLIC_BUCKET` | `kipu-public` | Imágenes de productos |
| `R2_PRIVATE_BUCKET` | `kipu-private` | Comprobantes y documentos B2B |
| `CDN_BASE_URL` | | Dominio público de las imágenes |
| `RESEND_API_KEY` | `re_...` | |
| `MAIL_FROM` | `Kipu <no-reply@...>` | |

El frontend solo necesita valores públicos: la URL de la API y la llave **pública** de Stripe (`pk_test_...`). Van en `core/config/`. Ninguna clave secreta llega nunca al frontend.

---

## 7. Convenciones de código y Git

### 7.1 Nombres

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Carpetas y archivos | `kebab-case` | `order-status.machine.ts` |
| Clases | `PascalCase` | `OrdersService` |
| Variables y funciones | `camelCase` | `calculateOrderTotals` |
| Constantes globales | `UPPER_SNAKE_CASE` | `ORDER_STATUSES` |
| Tablas y columnas | `snake_case` en inglés | `order_items.unit_price_cents` |
| Propiedades en TypeScript y JSON | `camelCase` | `unitPriceCents` (Drizzle traduce de `snake_case`) |
| Código | Inglés | Nombres de variables, funciones y comentarios |
| Documentación y textos visibles | Español (fuente) e inglés (traducción) | `docs/`, archivos `.xlf` y `i18n/` |

### 7.2 Git

- **Ramas:** `main` siempre funciona y se protege. El trabajo va en ramas `feat/<tema>`, `fix/<tema>` o `docs/<tema>` y entra por pull request, aunque trabajes solo: deja historial y hace correr el CI.
- **Commits convencionales**, con el módulo como alcance:

  ```
  feat(checkout): add idempotency key handling
  fix(cart): merge guest cart on login
  docs(model): add timezone decision
  test(orders): cover status transitions
  ```

  Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.
- **Un pull request por funcionalidad**, que toque `api`, `web` y `shared` juntos si hace falta: es la ventaja del monorepo.

---

## 8. Cómo crear el esqueleto paso a paso

Requisitos: Node.js 26, pnpm, Docker y las CLIs de Angular y NestJS. Cada paso termina con algo que se puede comprobar.

**Paso 1. Crear el repositorio y el workspace**

```bash
mkdir kipu-commerce && cd kipu-commerce
git init
pnpm init
echo "26" > .nvmrc
```

Crea `pnpm-workspace.yaml` (sección 2.1), ajusta el `package.json` de la raíz (sección 2.2) y agrega `.gitignore` con `node_modules`, `dist`, `.env` y `.angular`.

**Paso 2. Crear el backend**

```bash
nest new api --directory apps/api --package-manager pnpm --skip-git --skip-install
```

`--skip-git` evita un repositorio Git dentro de otro; `--skip-install` deja la instalación para el final, desde la raíz.

**Paso 3. Crear el frontend**

```bash
ng new web --directory apps/web --ssr --style scss --package-manager pnpm --skip-git --skip-install
```

**Paso 4. Crear el paquete compartido**

```bash
mkdir -p packages/shared/src
```

Agrega su `package.json` (sección 5), un `src/index.ts` y su `tsconfig.json` con `outDir: "dist"` y `declaration: true`, y en `apps/api` y `apps/web` agrega la dependencia `"@kipu/shared": "workspace:*"`.

**Paso 5. Instalar todo desde la raíz**

```bash
pnpm install
```

Comprobación: debe existir un solo `pnpm-lock.yaml`, en la raíz.

**Paso 6. Levantar la infraestructura local**

```bash
docker compose up -d
```

Comprobación: `docker compose ps` muestra `postgres` y `redis` en ejecución.

**Paso 7. Agregar i18n al frontend**

```bash
cd apps/web && ng add @angular/localize
```

Configura en `angular.json` el idioma fuente `es` y el idioma adicional `en`.

**Paso 8. Arrancar las dos apps**

```bash
pnpm dev
```

Comprobación: la API responde en `http://localhost:3000` y Angular en `http://localhost:4200`.

**Paso 9. Primer commit**

```bash
git add .
git commit -m "chore: bootstrap kipu-commerce monorepo"
```

Con el esqueleto listo, la etapa 1 sigue con: configuración validada, el módulo de base de datos con Drizzle, la primera migración (extensiones y `users`) y el módulo `auth`.
