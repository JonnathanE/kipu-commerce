# ADR-0002: Cloudflare R2 para almacenar archivos

- **Estado:** Aceptada
- **Fecha:** 2026-12-15
- **Requerimientos relacionados:** RF-CAT-07, RF-CAT-12 a 14, RF-B2B-01, RF-PAY-04, RNF-13, RNF-14

## Contexto

kipu-commerce guarda dos tipos de archivos:

- **Públicos:** imágenes de productos y sus miniaturas. Se sirven a todos los visitantes, muchas veces, así que el costo por transferencia de datos importa.
- **Privados:** comprobantes de transferencia (RF-PAY-04) y documentos de empresas B2B (RF-B2B-01). Nadie debe poder abrirlos sin permiso.

Los archivos no deben pasar por la API de NestJS al subirse: cargar imágenes pesadas a través del backend consume memoria y conexiones. El navegador debe subirlos directamente al almacenamiento con URLs prefirmadas.

La plataforma de despliegue todavía no está decidida y se está evaluando AWS, así que el almacenamiento no debe atar el proyecto a un proveedor de hosting.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| **Cloudflare R2** | API compatible con S3; no cobra por la salida de datos; CDN de Cloudflare delante del bucket público | Otro proveedor aparte del hosting; algunas funciones avanzadas de S3 no existen o se comportan distinto |
| Amazon S3 | El estándar de la industria; integración natural si se despliega en AWS | Cobra por la transferencia de salida, que en un catálogo con imágenes es el costo dominante |
| Cloudinary | Almacenamiento, transformaciones y CDN en un solo servicio | API propia, no S3; más acoplamiento; plan gratuito con límites de créditos |
| Disco local del servidor | Sin costo ni configuración extra | No escala a varias instancias; se pierde si se recrea el contenedor; sin CDN |

## Decisión

Se usa **Cloudflare R2** con **dos buckets**:

- `R2_PUBLIC_BUCKET`: imágenes de productos, servidas a través del dominio del CDN (`CDN_BASE_URL`).
- `R2_PRIVATE_BUCKET`: comprobantes y documentos, accesibles solo con URLs prefirmadas de corta duración (RNF-14).

El backend usa el SDK oficial de AWS (`@aws-sdk/client-s3` y `@aws-sdk/s3-request-presigner`) apuntando al endpoint de R2. Todo el acceso pasa por la interfaz `StorageService` (`apps/api/src/integrations/storage/`), con `R2StorageService` como implementación (RNF-13).

Flujo de subida: el backend genera una URL prefirmada, Angular sube el archivo directamente a R2, y luego avisa al backend para que registre la referencia y, en el caso de imágenes, encole el procesamiento (ADR-0003).

## Consecuencias

**Positivas**
- El costo por servir imágenes no crece con el tráfico, porque R2 no cobra la salida de datos.
- Lo aprendido con el SDK de S3 sirve tal cual para AWS. Si el proyecto se muda por completo a AWS, pasar de R2 a S3 es cambiar la configuración del cliente (endpoint y credenciales) y, si hace falta, crear un `S3StorageService`.
- La API no maneja el tráfico de las subidas.

**Negativas y riesgos**
- Para que el navegador suba directamente al bucket hay que configurar **CORS** en R2, permitiendo el origen de la tienda y el método `PUT`.
- Si el despliegue final es en AWS, habrá dos proveedores de nube que administrar, con sus propias credenciales y facturación.
- Hay que confirmar, al implementar, que las funciones de S3 que se usen (URLs prefirmadas, metadatos, borrado múltiple) estén soportadas por R2.

**Cuándo revisar esta decisión**
- Si se despliega en AWS y simplificar a un solo proveedor pesa más que el ahorro en la salida de datos.
