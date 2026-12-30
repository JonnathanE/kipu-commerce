# ADR-0006: Monolito modular con eventos entre módulos

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Requerimientos relacionados:** RNF-01, RNF-06, RNF-08, RNF-13
- **Detalle de la estructura:** `docs/03-estructura-proyecto.md`, sección 3

## Contexto

El backend de kipu-commerce abarca 17 módulos de negocio: catálogo, inventario, carrito, pedidos, pagos, crédito B2B, notificaciones y otros. Hay que decidir cómo se organiza y despliega ese código.

Varios procesos cruzan módulos. Cuando Stripe confirma un pago, por ejemplo, el pedido pasa a pagado, el inventario confirma la reserva, el cupón registra su uso y se envía un email. Si cada módulo llama libremente a los demás, aparecen dependencias circulares y cada cambio afecta a varios módulos a la vez.

Lo desarrolla una sola persona, así que la solución debe ser simple de operar y de mantener.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| Monolito sin límites internos | Lo más rápido al empezar | Con el tiempo, cualquier parte del código usa cualquier otra y los cambios se vuelven riesgosos |
| Microservicios | Despliegue y escalado independientes por servicio | Para una persona y un solo producto es complejidad sin beneficio: red entre servicios, consistencia distribuida, varios despliegues y una base de datos por servicio |
| Monolito con arquitectura hexagonal completa | Aislamiento total del dominio | Una interfaz y un adaptador por cada repository duplican archivos sin beneficio real, porque PostgreSQL y Drizzle no se van a reemplazar |
| **Monolito modular con eventos** | Un solo despliegue y una sola transacción, con límites claros entre módulos | Los límites se respetan por disciplina y por revisión de código, no porque la herramienta los imponga |

## Decisión

El backend es un **monolito modular**: una sola aplicación NestJS con un módulo por dominio de negocio y estas reglas:

1. **Cada tabla tiene un solo módulo dueño**, y solo el repository de ese módulo escribe en ella.
2. **Un módulo usa a otro solo a través de su service exportado**, nunca de su repository.
3. **Lo que debe cumplirse junto va en una sola transacción, con llamadas directas entre services.** Al confirmarse un pago, `payments` llama a `OrdersService.markPaid(tx)`, que marca el pedido, consume la reserva (`inventory`) y confirma el uso del cupón (`promotions`). Si algo falla, se revierte todo.
4. **Para las reacciones que pueden ocurrir después se usan eventos** con `@nestjs/event-emitter`. Cada evento tiene un solo emisor; `OrderPaid` lo emite `orders`, tras el `COMMIT`:

   ```mermaid
   flowchart LR
       P[payments] -->|"markPaid(tx)"| O[orders]
       O -->|"consumeReservation(tx)"| I[inventory]
       O -->|"confirmRedemption(tx)"| PR[promotions]
       O -.->|OrderPaid| N[notifications]
       O -.->|OrderPaid| C[catalog]
   ```

   Línea continua: llamada dentro de la transacción. Línea punteada: evento posterior al `COMMIT`.
5. **Las reglas de negocio puras van en la carpeta `domain/` de cada módulo**, sin dependencias de NestJS ni de la base de datos.
6. **Los adaptadores intercambiables existen solo donde hay proveedores reales que cambiar**: pagos, almacenamiento, correo y búsqueda, en `integrations/` (RNF-13).

## Consecuencias

**Positivas**
- Un solo despliegue y una sola base de datos: el checkout coordina carrito, inventario, cupones y pedido en **una transacción de PostgreSQL**, cosa que con microservicios exigiría patrones distribuidos como sagas.
- Los módulos no se conocen entre sí más de lo necesario. `orders` anuncia "este pedido se pagó" sin saber que existen las notificaciones, y agregar una reacción nueva no toca a `orders`.
- La lógica más delicada (precios, IVA, cupones, aplicación de pagos, mora) se prueba con tests unitarios sin base de datos (RNF-08).
- Si algún día un módulo necesitara ser un servicio aparte, los límites ya están trazados.

**Negativas y riesgos**
- **Los eventos en memoria no son durables.** Si el proceso se cae justo después de confirmar la transacción y antes de que un listener termine, esa reacción se pierde. Por eso:
  - **ningún cambio de stock, dinero o cupones depende de un evento**: va en la transacción (regla 3);
  - los eventos se emiten **después del `COMMIT`**, nunca dentro de la transacción;
  - los listeners con efectos importantes (enviar un email, procesar una imagen) no hacen el trabajo en el momento: **encolan un job de BullMQ**, que sí persiste en Redis y se reintenta.
- Los eventos hacen el flujo menos evidente al leer el código: para saber qué pasa cuando se paga un pedido hay que buscar quién escucha `OrderPaid`. Se mitiga documentando los eventos de cada módulo en su carpeta `events/`.
- Las reglas entre módulos dependen de la disciplina. Más adelante se pueden reforzar con una regla de lint que prohíba importar el repository de otro módulo.

**Cuándo revisar esta decisión**
- Si se pierden reacciones a eventos en producción: se adopta el patrón *outbox*, que guarda el evento en una tabla dentro de la misma transacción y lo publica después.
- Si un módulo necesita escalar de forma muy distinta al resto.
