# ADR-0009: Montos en centavos como enteros

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Requerimientos relacionados:** RN-01, RN-06, RN-15, RF-PRC-05, RF-ORD-09, RF-CRE-08
- **Detalle:** `docs/02-modelo-datos.md`, decisión 2.2

## Contexto

kipu-commerce calcula dinero en muchos lugares: precios, descuentos de cupones, IVA por línea, envíos, totales, saldos de crédito e intereses por mora. Todos los cálculos deben cuadrar al centavo, porque los totales del pedido tienen que coincidir con lo que cobra Stripe y con lo que se reporte al SRI.

En JavaScript, los números usan punto flotante binario, que no puede representar exactamente la mayoría de las fracciones decimales:

```js
0.1 + 0.2        // 0.30000000000000004
19.99 * 3        // 59.97000000000001
```

Un error así, repetido en sumas de líneas y descuentos, produce totales que no cuadran por un centavo.

La moneda es el dólar estadounidense, con dos decimales.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| `float` / `double` en la base de datos y `number` en dólares | Natural de escribir | Errores de redondeo, como se ve arriba |
| `numeric(12,2)` en la base de datos y una librería decimal (como `decimal.js`) en el código | Exacto; legible en dólares | Drizzle devuelve `numeric` como `string` para no perder precisión, así que cada operación necesita la librería; es fácil mezclar `string`, `number` y objetos decimales por error |
| **Enteros en centavos** | Exacto; las sumas y restas de enteros no tienen error; es el formato que usa la API de Stripe | Hay que convertir al mostrar; el redondeo en multiplicaciones (IVA, porcentajes) debe hacerse de forma explícita |

## Decisión

Todos los montos se guardan y se calculan como **enteros en centavos**:

- Columnas de tipo `integer` con sufijo `_cents`: `price_cents`, `total_cents`, `discount_cents`.
- Los porcentajes se guardan como enteros en **puntos básicos** (sufijo `_bps`, donde 1 % = 100): `rate_bps = 1500` equivale al 15 %.
- Los cálculos viven en funciones puras de `domain/`, con un **único punto de redondeo** por operación: el IVA y los descuentos se calculan y redondean al centavo **por línea**, y los totales del pedido son la suma de esas líneas ya redondeadas, como exige el cálculo del IVA por línea de la factura del SRI.
- El precio que ve el cliente es el que manda (RN-15). Si en B2C se partiera del precio sin IVA, tres unidades de $19,99 sumarían $59,96 en lugar de $59,97.
- La conversión a dólares solo ocurre al mostrar: con el pipe `money` en Angular y con `Intl.NumberFormat` en emails y PDF.

```ts
// B2B: el precio no incluye IVA; se calcula sobre la base y se suma
const taxCents = Math.round((netCents * rateBps) / 10_000);

// B2C: el precio ya incluye IVA; se extrae del total de la línea (RN-15)
const netCents = Math.round((grossCents * 10_000) / (10_000 + rateBps));
const includedTaxCents = grossCents - netCents;
```

## Consecuencias

**Positivas**
- Las sumas y restas son exactas: los totales siempre cuadran.
- Los montos se envían a Stripe tal cual, porque su API también trabaja en la unidad mínima de la moneda (centavos).
- El sufijo `_cents` hace imposible confundir dólares con centavos al leer el código.
- Los `CHECK` de la base de datos (por ejemplo, que el total sea la suma de sus partes) comparan enteros sin tolerancias.

**Negativas y riesgos**
- **Mostrar un valor sin convertirlo** sería un error visible: $1999 en lugar de $19,99. Se mitiga usando siempre el pipe `money` y nunca formateando montos a mano.
- **El redondeo debe definirse una vez y reutilizarse.** Si cada módulo redondea a su manera, los totales dejan de cuadrar. Las funciones de `common/utils/money.ts` son la única forma permitida de calcular IVA, descuentos y prorrateos.
- `integer` llega hasta unos 21 millones de dólares por valor. Alcanza para precios y pedidos, pero los reportes que sumen muchos pedidos deben acumular en `bigint`.
- Al prorratear un descuento entre líneas, los centavos sobrantes del redondeo deben asignarse explícitamente a una línea para que la suma coincida con el descuento total.

**Cuándo revisar esta decisión**
- Si se agrega una moneda con más de dos decimales o se necesitan precios con fracciones de centavo, por ejemplo en ventas por peso o volumen.
