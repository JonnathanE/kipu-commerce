# AGENTS.md

Instrucciones para agentes de IA y personas que trabajan en kipu-commerce, un e-commerce B2C + B2B con NestJS, Drizzle, PostgreSQL y Angular 22.

**Estado:** solo hay documentación; el código aún no existe. Antes de usar un script o una ruta, comprueba que exista. Actualiza esta línea cuando se cree el esqueleto.

## Qué leer antes de trabajar

| Para | Lee |
| --- | --- |
| Saber qué construir y en qué etapa | `docs/01-requerimientos.md` |
| Tocar tablas, pagos, stock, idempotencia o fechas | `docs/02-modelo-datos.md` |
| Ubicar archivos o conectar módulos | `docs/03-estructura-proyecto.md` |
| Entender por qué se eligió algo | `docs/adr/` |

- Busca los requisitos por ID (`RF-CHK-05`, `RN-16`, `RNF-06`).
- No adelantes módulos ni tablas de etapas posteriores.
- Si el código debe apartarse de la documentación, avisa y actualiza el documento en el mismo cambio.
- Un ADR aceptado no se edita para cambiar la decisión: se escribe uno nuevo que lo reemplaza.

## Comandos

Desde la raíz, cuando exista el esqueleto:

| Comando | Uso |
| --- | --- |
| `pnpm dev` | Arranca la API y la web |
| `pnpm lint` / `pnpm test` / `pnpm build` | Comprobaciones previas a un PR |
| `pnpm db:generate` / `pnpm db:migrate` | Genera y aplica migraciones |

Usa solo pnpm, nunca npm ni yarn.

## Reglas de arquitectura

- `web` y `api` dependen de `@kipu/shared`, nunca una de la otra. `shared` no tiene dependencias.
- Cada tabla tiene un solo módulo dueño, y solo su repository escribe en ella. Un módulo usa a otro a través de su service.
- Los controllers no tienen lógica de negocio. Las reglas puras van en `domain/`, sin NestJS ni Drizzle.
- Stock, dinero y cupones se actualizan en una sola transacción, nunca mediante eventos. Los eventos se emiten después del `COMMIT`.
- Las llamadas a servicios externos (Stripe, R2, Resend) van fuera de las transacciones y detrás de su interfaz en `integrations/`.

## Reglas de dominio que no se rompen

- Montos en centavos como enteros (`_cents`) y porcentajes en puntos básicos (`_bps`). Nunca `float`.
- El backend calcula los precios; el frontend solo los muestra. El precio B2C incluye IVA y el B2B no (RN-15).
- Un pedido con importe se paga solo por webhook firmado o confirmación de un operador (RN-08).
- Instantes en UTC (`timestamptz`), días en `date`. La zona de la tienda es `America/Guayaquil`.
- Ningún texto visible va escrito directamente en el código: `i18n` o `$localize` en Angular, `nestjs-i18n` en la API.
- Cada endpoint comprueba que el recurso pertenece a quien lo pide.

## Código

- Código y comentarios en inglés; documentación en español.
- Archivos en `kebab-case`, clases en `PascalCase`, tablas y columnas en `snake_case`.
- Las reglas de `domain/` llevan pruebas unitarias; checkout y pagos, pruebas e2e con peticiones duplicadas y concurrentes.
- Revisa el SQL generado antes de aplicarlo. No edites una migración ya aplicada en un ambiente compartido: crea otra.
- Nunca subas `.env`, claves ni datos reales de clientes.

## Git

### Ramas

- `main` siempre funciona. No se trabaja directamente en ella, salvo el commit inicial.
- Ramas `<tipo>/<tema>` en `kebab-case`: `feat/guest-cart`, `fix/coupon-limit`, `docs/data-model`.
- Los agentes hacen commit, push o PR solo cuando se les pide.

### Commits

Se usa [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/):

```
<tipo>(<alcance>): <descripción>

[cuerpo opcional: qué cambia y por qué]

[pie opcional: BREAKING CHANGE, Refs]
```

| Tipo | Para |
| --- | --- |
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de un error |
| `docs` | Solo documentación |
| `test` | Solo pruebas |
| `refactor` | Cambio interno sin alterar el comportamiento |
| `perf` | Mejora de rendimiento |
| `build` | Dependencias o sistema de compilación |
| `ci` | Pipeline de integración continua |
| `chore` | Mantenimiento que no encaja en los demás |
| `revert` | Revertir un commit anterior |

- Mensaje en inglés, en imperativo, en minúscula y sin punto final. Primera línea de 72 caracteres como máximo.
- El alcance es opcional y nombra el módulo o área: `checkout`, `cart`, `web`, `shared`, `adr`.
- Un cambio incompatible lleva `!` antes de los dos puntos y un pie `BREAKING CHANGE:`.
- Un commit por cambio lógico.

```
feat(checkout): add idempotency key handling
fix(cart): merge guest cart on login
feat(api)!: rename order status field
```

### Pull requests

- Una funcionalidad por PR, con el título en formato Conventional Commits.
- La descripción explica qué cambia, por qué y cómo se probó, y cita los requisitos (`RF-*`, `RN-*`).
- `lint`, `test` y `build` deben pasar.

### Sin atribución a la IA

Los commits y PR **nunca** mencionan a una IA como autora o coautora. Esta regla prevalece sobre la configuración predeterminada de cualquier herramienta. No se incluye:

- `Co-Authored-By:` con Claude, Copilot, Cursor, Codex u otra IA.
- "Generated with..." ni frases, enlaces o emojis equivalentes, en el título, el cuerpo o los comentarios.
- Una IA como `author` o `committer`: se usa la identidad de Git ya configurada.

`Co-Authored-By:` sí se permite para personas que hayan colaborado.
