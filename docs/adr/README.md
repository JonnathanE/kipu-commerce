# Registros de decisiones de arquitectura (ADR)

Un ADR (Architecture Decision Record) documenta **una** decisión de arquitectura: el problema que había, las opciones que se evaluaron, qué se eligió y qué consecuencias trae. Sirve para que dentro de seis meses (o para quien lea el repositorio) quede claro **por qué** el sistema es como es, no solo **cómo** es.

## Reglas

- Un archivo por decisión, numerado en orden: `NNNN-titulo-en-kebab-case.md`.
- Un ADR aceptado **no se edita** para cambiar la decisión. Si la decisión cambia, se escribe un ADR nuevo que la reemplaza, y el anterior pasa a estado "Reemplazada por ADR-NNNN". Así queda el historial de cómo evolucionó el sistema.
- Se pueden corregir errores de redacción o agregar enlaces sin crear un ADR nuevo.

**Estados posibles:** Propuesta · Aceptada · Rechazada · Obsoleta · Reemplazada por ADR-NNNN.

## Índice

| ADR | Decisión | Estado | Fecha |
| --- | --- | --- | --- |
| [0001](0001-stripe-como-pasarela.md) | Stripe como pasarela de pagos | Aceptada | 2026-12-15 |
| [0002](0002-cloudflare-r2-para-archivos.md) | Cloudflare R2 para almacenar archivos | Aceptada | 2026-12-15 |
| [0003](0003-miniaturas-con-sharp.md) | Miniaturas pre-generadas con sharp y BullMQ | Aceptada | 2026-12-16 |
| [0004](0004-ssr-solo-en-tienda.md) | SSR solo en las rutas públicas de la tienda | Aceptada | 2026-12-15 |
| [0005](0005-monorepo-con-pnpm-workspaces.md) | Monorepo con pnpm workspaces | Aceptada | 2026-12-17 |
| [0006](0006-monolito-modular-con-eventos.md) | Monolito modular con eventos entre módulos | Aceptada | 2026-12-17 |
| [0007](0007-idempotencia-en-postgresql.md) | Idempotencia en PostgreSQL en lugar de Redis | Aceptada | 2026-12-16 |
| [0008](0008-i18n-con-angular-localize.md) | Internacionalización con @angular/localize | Aceptada | 2026-12-16 |
| [0009](0009-montos-en-centavos.md) | Montos en centavos como enteros | Aceptada | 2026-12-16 |
| [0010](0010-uuid-v7-como-clave-primaria.md) | UUID v7 como clave primaria | Aceptada | 2026-12-16 |

## Plantilla

```markdown
# ADR-NNNN: Título de la decisión

- **Estado:** Propuesta
- **Fecha:** AAAA-MM-DD
- **Requerimientos relacionados:** RF-..., RNF-...

## Contexto

Qué problema hay que resolver y qué restricciones existen.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |

## Decisión

Qué se eligió, en una o dos frases, y cómo se aplica.

## Consecuencias

**Positivas**
- ...

**Negativas y riesgos**
- ...

**Cuándo revisar esta decisión**
- ...
```
