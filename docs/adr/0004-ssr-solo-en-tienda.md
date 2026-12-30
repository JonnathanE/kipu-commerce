# ADR-0004: SSR solo en las rutas públicas de la tienda

- **Estado:** Aceptada
- **Fecha:** 2026-12-15
- **Requerimientos relacionados:** RNF-10, RNF-12, RNF-15, RNF-16, RF-AUTH-02, RF-I18N-02, RNF-02

## Contexto

kipu-commerce es una sola aplicación Angular 22 con dos partes muy distintas:

- **Rutas públicas de la tienda** (inicio, catálogo, ficha de producto): necesitan SEO para aparecer en buscadores y una primera carga rápida, sobre todo en celulares.
- **Rutas privadas** (carrito, checkout, mi cuenta) y **todo el panel `/admin`**: están detrás de un inicio de sesión, ningún buscador las indexa y muestran datos del usuario, como horas en su zona horaria local.

Con renderizado en el servidor (SSR), el HTML llega listo y el navegador lo "hidrata" para volverlo interactivo. Con renderizado en el cliente (CSR), el navegador descarga el JavaScript y construye la página.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| SSR en toda la aplicación | Un solo modo para todo | Carga al servidor con páginas que no necesitan SEO; las horas locales provocan errores de hidratación (RNF-16); más código que debe funcionar en el servidor |
| CSR en toda la aplicación | Lo más simple; se despliega como archivos estáticos | El catálogo pierde SEO y la primera carga es más lenta; para un e-commerce es una desventaja seria |
| **Modo de render por ruta** | Cada ruta usa el modo que necesita | Hay que configurar y mantener el mapa de rutas y modos |

## Decisión

Se define el **modo de render por ruta** en `app.routes.server.ts`, con hidratación incremental:

| Rutas | Modo |
| --- | --- |
| Páginas estáticas (términos, quiénes somos) | `Prerender`: se generan al compilar |
| Inicio, catálogo, ficha de producto | `Server`: SSR en cada petición |
| Carrito, checkout, mi cuenta, `/admin/**` | `Client`: solo en el navegador |

Con la i18n de `@angular/localize`, cada idioma tiene su build y se sirve bajo `/es/` y `/en/` (RNF-15), así que cada página pública tiene una URL propia por idioma para el SEO (RF-I18N-02).

## Consecuencias

**Positivas**
- El catálogo y las fichas de producto llegan como HTML completo: buenos para el SEO y rápidos en la primera carga.
- El admin y las páginas privadas no consumen recursos de SSR.
- Las páginas que muestran horas locales se renderizan en el cliente y evitan los errores de hidratación por zona horaria (decisión 2.11 del modelo de datos).

**Negativas y riesgos**
- **El despliegue necesita un servidor Node.js para el SSR**: la tienda no puede publicarse solo como archivos estáticos. Esto se considera en la decisión pendiente de despliegue.
- **El código de las rutas con SSR debe funcionar en el servidor**, donde no existen `window`, `document` ni `localStorage`. El acceso a APIs del navegador va dentro de `afterNextRender` o se protege con `isPlatformBrowser`.
- **La sesión se maneja con cookies `httpOnly`** (RF-AUTH-02), porque el servidor de SSR no puede leer `localStorage`. Esto obliga a:
  - reenviar las cookies del usuario cuando el servidor de SSR llama a la API;
  - proteger la API contra CSRF (RNF-02), porque el navegador envía las cookies automáticamente.
- Hay que mantener actualizado el mapa de modos de render cada vez que se agrega una ruta.

**Cuándo revisar esta decisión**
- Si el SEO deja de ser un objetivo, o si el costo de mantener el servidor de SSR supera su beneficio.
