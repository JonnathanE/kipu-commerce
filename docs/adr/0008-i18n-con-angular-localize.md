# ADR-0008: Internacionalización con @angular/localize

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Requerimientos relacionados:** RF-I18N-01 a 09, RN-13, RNF-12, RNF-15
- **Relacionado con:** ADR-0004

## Contexto

kipu-commerce funciona en español (idioma predeterminado) e inglés, y debe poder sumar idiomas sin cambiar código. La internacionalización tiene tres partes distintas:

| Qué se traduce | Ejemplo | Dónde vive |
| --- | --- | --- |
| Textos de la interfaz | "Agregar al carrito", "Mis pedidos" | Frontend |
| Contenido del catálogo | Nombre y descripción de cada producto | Base de datos |
| Mensajes de la API y emails | "El cupón expiró", confirmación de pedido | Backend |

Este ADR trata principalmente la primera parte, que es donde hay que elegir herramienta. Las tiendas en línea dependen del SEO, y la tienda usa SSR en sus rutas públicas (ADR-0004).

## Opciones consideradas

| Opción | Cómo funciona | A favor | En contra |
| --- | --- | --- | --- |
| **`@angular/localize` (oficial)** | Genera **un build por idioma** al compilar | Oficial y mantenido por el equipo de Angular; sin costo en ejecución, porque los textos ya vienen dentro del build; cada idioma tiene su URL (`/es/`, `/en/`), ideal para SEO y SSR | Cambiar de idioma recarga la página; el tiempo de build se multiplica por la cantidad de idiomas |
| Transloco | Carga las traducciones en JSON en ejecución | Cambio de idioma instantáneo, sin recargar; un solo build | Descarga y procesa las traducciones al arrancar; las URLs por idioma y el SSR se configuran a mano |
| ngx-translate | Igual que Transloco | Muy difundida | Mismas desventajas que Transloco y un desarrollo menos activo |

## Decisión

**Interfaz:** se usa **`@angular/localize`**. Los textos se marcan con el atributo `i18n` en las plantillas y con `$localize` en TypeScript, se extraen con `ng extract-i18n` a `src/locale/messages.xlf` (fuente en español) y se traducen en `messages.en.xlf`. Cada idioma se sirve bajo su prefijo: `/es/...` y `/en/...`.

**Contenido del catálogo:** tablas `*_translations` en PostgreSQL, con el español obligatorio como respaldo (decisión 2.10 del modelo de datos).

**API y emails:** `nestjs-i18n` resuelve el idioma desde el header `Accept-Language`; las plantillas de email existen en ambos idiomas.

## Consecuencias

**Positivas**
- Cada página pública tiene una URL propia por idioma, con etiquetas `hreflang` y un sitemap por idioma (RF-I18N-02): justo lo que necesitan los buscadores.
- El SSR funciona sin configuración especial, porque el servidor entrega el build del idioma pedido.
- Sin costo de rendimiento en el navegador por traducir.
- Agregar un idioma no cambia código: es un archivo `.xlf` nuevo, filas nuevas en las tablas de traducción y archivos nuevos para la API.

**Negativas y riesgos**
- **Cambiar de idioma recarga la página**, porque se navega al build del otro idioma. Se acepta: una persona cambia de idioma una vez, no constantemente, y el selector la lleva a la misma página en el otro idioma.
- El build de producción tarda aproximadamente el doble, uno por idioma.
- El servidor de SSR debe servir el build correcto según el prefijo de la URL.
- En desarrollo, `ng serve` muestra un idioma a la vez; para probar el otro hay que levantar esa configuración.
- Hay que mantener el hábito de marcar cada texto nuevo con `i18n` o `$localize`. Ningún texto visible debe quedar escrito directamente en el código (RNF-15).

**Cuándo revisar esta decisión**
- Si se vuelve un requisito cambiar de idioma sin recargar, o si la cantidad de idiomas hace inviable el tiempo de build: en ese caso, Transloco.
