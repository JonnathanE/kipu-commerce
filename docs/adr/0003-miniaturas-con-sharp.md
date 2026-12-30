# ADR-0003: Miniaturas pre-generadas con sharp y BullMQ

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Requerimientos relacionados:** RF-CAT-07, RF-CAT-12 a 14, RNF-06, RNF-10
- **Relacionado con:** ADR-0002

## Contexto

Las fotos que sube el administrador pueden pesar varios megabytes y medir miles de píxeles. El listado del catálogo muestra unas 24 tarjetas de unos 300 px de ancho: si cada una cargara la foto original, la página descargaría decenas de megabytes, sería lenta en datos móviles y afectaría el SEO.

Cada imagen necesita varias versiones reducidas, en un formato moderno como WebP:

| Uso | Ancho |
| --- | --- |
| Carrito, autocompletado | 200 px |
| Tarjeta del listado | 400 px |
| Ficha de producto | 800 px |
| Zoom o pantalla grande | 1600 px |

La pregunta es quién genera esas versiones y cuándo.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| **Pre-generar en el backend con sharp, en un job de BullMQ** | Sin costo extra; independiente del proveedor; control total | Los tamaños se fijan de antemano; consume CPU del servidor; hay que manejar estados, errores y reintentos |
| Transformar al vuelo con Cloudflare Images | Casi sin código; formato automático (AVIF o WebP según el navegador); tamaños cambiables en cualquier momento | El plan gratuito cubre 5.000 transformaciones únicas al mes y el catálogo esperado las supera; requiere el dominio en Cloudflare; ata más el proyecto a Cloudflare |
| Redimensionar en el navegador antes de subir | No consume recursos del servidor | Depende del dispositivo del administrador; calidad inconsistente; la validación sigue haciendo falta en el servidor |

## Decisión

Las miniaturas se **pre-generan en el backend con sharp**, dentro de un job de **BullMQ**:

1. Angular sube la imagen original a R2 con una URL prefirmada (ADR-0002) y avisa al backend.
2. El backend valida el archivo (JPEG, PNG o WebP; máximo 10 MB; tipo real del archivo) y encola el trabajo. La imagen pasa a `processing`.
3. El worker descarga la original, genera las versiones WebP de 200, 400, 800 y 1600 px sin agrandar originales más pequeñas, las sube a R2 y las registra en `product_image_sizes`.
4. La imagen pasa a `ready`. Si falla, se reintenta hasta 3 veces con espera creciente y luego queda en `failed`, visible para el admin, que puede reintentarla.

La tienda solo muestra imágenes en estado `ready`. Angular usa `NgOptimizedImage` con `srcset` para que el navegador elija el tamaño adecuado.

## Consecuencias

**Positivas**
- No hay costo por transformación: solo el almacenamiento de las versiones en R2.
- Funciona igual en cualquier plataforma de despliegue, incluida AWS.
- El procesamiento es asíncrono, con estados y reintentos: una imagen lenta o dañada no bloquea al administrador ni a la API.
- Cada miniatura existe como archivo, así que el CDN la sirve sin cálculo adicional.

**Negativas y riesgos**
- **Agregar o cambiar un tamaño obliga a reprocesar las imágenes existentes.** Se mitiga con un script que reencola todas las imágenes; las tablas ya lo permiten.
- El procesamiento consume CPU del mismo servidor que atiende la API. Si llega a afectar los tiempos de respuesta, el worker de BullMQ se separa en su propio proceso o contenedor sin cambiar el código del job.
- sharp usa binarios nativos: hay que verificar que la imagen base de Docker sea compatible con los binarios precompilados de sharp (por ejemplo, las variantes de Alpine usan musl).
- Se guardan solo versiones WebP; no se aprovecha AVIF.

**Cuándo revisar esta decisión**
- Si el catálogo crece tanto que reprocesar las imágenes o la CPU del worker se vuelven un problema: en ese caso, la alternativa es Cloudflare Images detrás de la misma interfaz `StorageService`.
