# ADR-0005: Monorepo con pnpm workspaces

- **Estado:** Aceptada
- **Fecha:** 2026-12-17
- **Requerimientos relacionados:** RNF-08, RNF-11
- **Detalle de la estructura:** `docs/03-estructura-proyecto.md`

## Contexto

kipu-commerce tiene un backend en NestJS (`apps/api`), un frontend en Angular (`apps/web`) y tipos que ambos deben compartir: los estados del pedido, los idiomas, los roles y la forma de las respuestas de la API. Si esos tipos se duplican, tarde o temprano el frontend y el backend dejan de coincidir y el error aparece en ejecución, no al compilar.

Además, una funcionalidad completa (por ejemplo, el autocompletado de búsqueda) toca a la vez el backend y el frontend.

## Opciones consideradas

| Opción | A favor | En contra |
| --- | --- | --- |
| Un repositorio por app (polyrepo) | Cada app es independiente | Los tipos compartidos requieren publicar un paquete npm y sincronizar versiones; una funcionalidad completa se reparte en varios pull requests |
| **Monorepo con pnpm workspaces** | Simple; cada app sigue usando su CLI (`nest`, `ng`); `@kipu/shared` se enlaza localmente sin publicar nada; un solo lockfile | Sin caché de builds ni ejecución selectiva de tareas |
| Monorepo con Turborepo | Lo anterior más caché y tareas en paralelo | Una herramienta más que aprender antes de necesitarla |
| Monorepo con Nx | Generadores, grafo de dependencias, soporte nativo de Angular y NestJS | Agrega su propia capa de conceptos y configuración mientras se aprende el resto del stack |

## Decisión

Se usa un **monorepo con pnpm workspaces**:

```
apps/api         → NestJS
apps/web         → Angular 22
packages/shared  → @kipu/shared (tipos, enums y constantes, sin dependencias)
```

Las apps declaran `"@kipu/shared": "workspace:*"` y pnpm crea un enlace a la carpeta local. Los scripts de la raíz (`pnpm dev`, `pnpm test`, `pnpm build`) ejecutan las tareas en todos los paquetes.

Regla de dependencias: `web` y `api` dependen de `shared`; `web` y `api` nunca dependen entre sí, y `shared` no depende de nadie.

## Consecuencias

**Positivas**
- Un enum definido en `@kipu/shared` lo usan la base de datos (`pgEnum`) y Angular. Si cambia, TypeScript marca los errores en las dos apps al compilar.
- Una funcionalidad completa entra en un solo pull request, revisado y probado en conjunto por un solo pipeline de CI.
- Una sola instalación, un solo `pnpm-lock.yaml` y una sola versión de cada dependencia compartida, como TypeScript.
- Todo el sistema, incluida su documentación, está en un solo lugar.

**Negativas y riesgos**
- El CI ejecuta todo en cada cambio, aunque solo se haya tocado una app. Con el tamaño inicial del proyecto no es un problema.
- **La imagen Docker de cada app debe construirse teniendo en cuenta el workspace**: necesita `packages/shared` y el lockfile de la raíz. `pnpm deploy --filter api` genera una carpeta con la app y solo sus dependencias de producción, lista para copiar a la imagen.
- **`@kipu/shared` debe compilarse antes que las apps**, porque la API lo importa ya compilado (`dist/`) en ejecución, en las pruebas y en Drizzle Kit. Los scripts de la raíz y el CI lo hacen primero.
- Hay que vigilar que `packages/shared` siga sin dependencias. Si alguien agrega ahí un esquema de Drizzle o un DTO con `class-validator`, se arrastran librerías de servidor al bundle del navegador.

**Cuándo revisar esta decisión**
- Si el CI se vuelve lento: se agrega Turborepo encima de pnpm workspaces, sin cambiar la estructura de carpetas.
