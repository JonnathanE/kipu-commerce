# kipu-commerce

Tienda en línea de un solo vendedor para clientes finales (B2C) y empresas (B2B), en español e inglés, con precios en USD y pensada para Ecuador.

> **Estado: en diseño.** El repositorio contiene por ahora solo la documentación. El siguiente paso es crear el esqueleto del monorepo.

## Qué incluye

- **Tienda B2C:** catálogo con variantes, búsqueda, carrito, cupones, checkout y pago con tarjeta.
- **B2B:** cuentas de empresa, listas de precios, cotizaciones, aprobación de pedidos y crédito comercial.
- **Administración:** productos, inventario, pedidos, clientes y reportes.

Fuera de esta versión: marketplace multivendedor, facturación electrónica del SRI (el pedido ya guarda los datos necesarios), app móvil nativa e integración con ERP.

## Stack

| Capa | Tecnología |
| --- | --- |
| Backend | NestJS (monolito modular), Drizzle, PostgreSQL 18 |
| Procesos asíncronos | BullMQ + Redis |
| Frontend | Angular 22, una sola app para tienda y admin, SSR en la tienda |
| Pagos | Stripe |
| Archivos | Cloudflare R2 |
| Emails | Resend |
| Monorepo | pnpm workspaces |

Stripe no acepta comercios registrados en Ecuador: para cobrar dinero real con uno habrá que integrar una pasarela local ([ADR-0001](docs/adr/0001-stripe-como-pasarela.md)).

## Estructura prevista

```
apps/api          Backend NestJS
apps/web          Frontend Angular (tienda + /admin)
packages/shared   Tipos, enums y constantes compartidos (@kipu/shared)
docs/             Requerimientos, modelo de datos, estructura y ADR
```

## Puesta en marcha

Todavía no hay código que ejecutar. Los pasos para crear el esqueleto, con sus requisitos (Node.js 26, pnpm y Docker), están en [docs/03-estructura-proyecto.md](docs/03-estructura-proyecto.md#8-cómo-crear-el-esqueleto-paso-a-paso).

## Documentación

| Documento | Contenido |
| --- | --- |
| [Requerimientos](docs/01-requerimientos.md) | Qué se construye, reglas de negocio y plan por etapas |
| [Modelo de datos](docs/02-modelo-datos.md) | Tablas, índices y decisiones de diseño |
| [Estructura del proyecto](docs/03-estructura-proyecto.md) | Organización del código, variables de entorno y convenciones |
| [ADR](docs/adr/README.md) | Decisiones de arquitectura y sus motivos |

## Contribuir

Las reglas de código y de Git, para personas y agentes de IA, están en [AGENTS.md](AGENTS.md).
