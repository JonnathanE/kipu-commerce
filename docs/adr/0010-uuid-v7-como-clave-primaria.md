# ADR-0010: UUID v7 como clave primaria

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Requerimientos relacionados:** RNF-04, RNF-05
- **Detalle:** `docs/02-modelo-datos.md`, decisión 2.1

## Contexto

Todas las tablas necesitan una clave primaria. La elección afecta:

- **La seguridad:** los IDs aparecen en las URLs y en la API (`/orders/:id`). Si son secuenciales, cualquiera puede deducir cuántos pedidos hay o intentar abrir los de otros clientes.
- **El rendimiento:** la clave primaria tiene un índice B-tree, y la forma en que llegan los valores nuevos afecta qué tan eficiente es ese índice.
- **El diseño del código:** a veces conviene conocer el ID antes de insertar, por ejemplo para armar la ruta de una imagen en R2 (`products/{product_id}/{image_id}/...`) o para relacionar varias filas dentro de una misma transacción.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| Entero autoincremental (`serial` / `identity`) | Pequeño (4 u 8 bytes); ordenado; legible | Adivinable: expone el volumen del negocio e invita a probar IDs ajenos; solo se conoce después de insertar |
| UUID v4 (aleatorio) | No adivinable; se genera en cualquier lado | Totalmente aleatorio: cada inserción cae en un lugar distinto del índice, lo fragmenta y empeora el rendimiento de escritura a medida que crece la tabla |
| **UUID v7** | No adivinable; se genera en cualquier lado; empieza con la marca de tiempo, así que los valores nuevos llegan **ordenados** | 16 bytes, el doble que un `bigint`; contiene la fecha de creación |

## Decisión

Todas las tablas usan **`id uuid` con UUID v7** (definido en el RFC 9562):

- Se genera con `uuidv7()` de PostgreSQL 18, como valor por defecto de la columna, o en la aplicación con el paquete `uuid` cuando se necesita el ID antes de insertar.
- Para lo que ve el cliente se usan **códigos legibles aparte**, que no reemplazan al ID: `order_number` (`2026-000123`) en pedidos, y los `slug` en productos y categorías.
- Las tablas de relación (como `variant_attribute_values`) y las de traducción usan **claves compuestas** formadas por sus claves foráneas, sin un `id` propio.

## Consecuencias

**Positivas**
- Los IDs en las URLs no revelan cuántos pedidos o clientes hay ni permiten recorrer los de otros.
- Al estar ordenados por tiempo, las inserciones van al final del índice, como con un autoincremental, y el índice no se fragmenta como con UUID v4.
- El ID se puede generar antes de insertar, lo que simplifica las transacciones con varias filas relacionadas y las rutas de archivos en R2.
- Ordenar por `id` equivale aproximadamente a ordenar por fecha de creación.

**Negativas y riesgos**
- **No adivinable no significa protegido.** Un ID difícil de adivinar no reemplaza la verificación de permisos: cada endpoint debe comprobar que el recurso pertenece al usuario que lo pide.
- **El UUID v7 revela la fecha y hora de creación** del registro. Para los datos de este proyecto no es sensible, pero es un detalle a considerar.
- Ocupa 16 bytes, el doble que un `bigint`, en cada índice y clave foránea. Con el volumen esperado no tiene impacto práctico.
- Requiere **PostgreSQL 18** para `uuidv7()` nativo. Si el servicio administrado de la plataforma de despliegue ofrece una versión anterior, los IDs se generan en la aplicación.
- Los UUID son incómodos para leer y dictar; por eso existen `order_number` y los slugs.

**Cuándo revisar esta decisión**
- Si la plataforma de despliegue no ofrece PostgreSQL 18 y generar todos los IDs en la aplicación resulta incómodo.
