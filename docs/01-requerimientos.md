# Requerimientos funcionales — E-commerce B2C + B2B

Dec 13, 2026 · @Jonnathan

## Introducción

El sistema es una tienda en línea de un solo vendedor que atiende a clientes finales (B2C) y a empresas (B2B) con precios, condiciones y flujos de compra diferenciados.

### Alcance

- Incluye: autenticación, cuentas B2C y B2B, catálogo, inventario, carrito, checkout, pagos en línea reales, pedidos, cotizaciones y crédito B2B, cupones y promociones, reseñas, lista de deseos, notificaciones, panel de administración, e interfaz y contenido en español e inglés.
- No incluye en esta versión: marketplace multivendedor, integración con la facturación electrónica del SRI (el pedido guarda los datos para hacerla después), app móvil nativa, integración con ERP.

### Stack definido

| Capa | Tecnología |
| --- | --- |
| Backend | NestJS (TypeScript) |
| ORM | Drizzle |
| Base de datos | PostgreSQL |
| Búsqueda | PostgreSQL full-text + pg\_trgm, detrás de un SearchService |
| Emails transaccionales | Resend |
| Frontend tienda + admin | Angular 22, una sola app (signals, zoneless, SSR en la tienda) |
| Internacionalización | Español (predeterminado) e inglés: @angular/localize en el frontend, nestjs-i18n en el backend |
| Pasarela de pagos | Stripe (modo prueba en desarrollo) |
| Almacenamiento de archivos | Cloudflare R2 (API compatible con S3) |
| Despliegue | Por definir (en evaluación: AWS) |

### Convenciones del documento

- Cada requerimiento tiene un ID con el prefijo del módulo, por ejemplo RF-CAT-03.
- Prioridad MoSCoW: **M** (Must, imprescindible para el MVP), **S** (Should, importante), **C** (Could, deseable), **W** (Won't, fuera de esta versión).
- "Cliente" sin calificativo aplica tanto a B2C como a B2B.

## Actores y roles

El control de acceso es por roles (RBAC): seis roles, dos de ellos internos a una empresa B2B.

| Rol | Quién es | Puede hacer |
| --- | --- | --- |
| Visitante | Usuario sin sesión | Navegar el catálogo, buscar, ver reseñas, armar carrito de invitado, registrarse |
| Cliente B2C | Persona natural registrada | Comprar, pagar, ver sus pedidos, reseñar, usar lista de deseos y cupones |
| Comprador B2B | Usuario que pertenece a una empresa | Ver precios de su empresa, crear pedidos y solicitar cotizaciones a nombre de la empresa |
| Administrador de empresa B2B | Responsable de la cuenta empresarial | Todo lo del comprador + gestionar usuarios de su empresa, aprobar pedidos sobre un monto límite, ver historial de la empresa |
| Administrador de tienda | Personal interno | Gestionar catálogo, precios, inventario, pedidos, empresas, cupones, reseñas y reportes |
| Operador | Personal interno (bodega o atención) | Actualizar estados de pedidos e inventario, atender devoluciones; sin acceso a configuración ni reportes financieros |

Un usuario B2B puede tener solo un rol dentro de su empresa. Los roles internos se asignan únicamente desde el panel de administración.

## Requerimientos funcionales por módulo

Son 17 módulos; cada uno corresponde a un módulo de NestJS con su propio controlador, servicio y esquema Drizzle.

### 1. Autenticación y cuenta (AUTH)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-AUTH-01 | Registro de cliente B2C con email y contraseña, con verificación de email por enlace | M |
| RF-AUTH-02 | Inicio de sesión con JWT de acceso de corta duración y refresh token rotativo, ambos en cookies httpOnly, Secure y SameSite (nunca en localStorage), para que el SSR identifique al usuario | M |
| RF-AUTH-03 | Recuperación de contraseña por enlace de un solo uso con expiración | M |
| RF-AUTH-04 | Cierre de sesión que invalida el refresh token; cierre de todas las sesiones | M |
| RF-AUTH-05 | Control de acceso por roles en cada endpoint (guards) | M |
| RF-AUTH-06 | Bloqueo temporal tras 5 intentos fallidos de inicio de sesión | S |
| RF-AUTH-07 | Inicio de sesión con Google (OAuth 2.0) | C |
| RF-AUTH-08 | Autenticación en dos pasos (TOTP) obligatoria para roles internos | C |

### 2. Perfil y direcciones (USR)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-USR-01 | El cliente edita sus datos personales y cambia su contraseña | M |
| RF-USR-02 | Libreta de direcciones: crear, editar, eliminar y marcar una por defecto (envío y facturación). Incluye el país; en Ecuador, provincia y cantón se eligen de una lista, no se escriben a mano | M |
| RF-USR-03 | Datos de facturación: cédula o RUC, razón social, email de facturación | M |
| RF-USR-04 | El cliente puede solicitar la eliminación de su cuenta (anonimización de datos, se conservan pedidos) | S |
| RF-USR-05 | Teléfonos validados según el país (Ecuador preseleccionado) y guardados en formato internacional E.164 (+593991234567); se muestran formateados según el país | M |

### 3. Empresas B2B (B2B)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-B2B-01 | Solicitud de cuenta empresarial con RUC, razón social, contacto y documentos de respaldo, guardados en el bucket privado de R2 | M |
| RF-B2B-02 | El administrador de tienda aprueba o rechaza la solicitud; la empresa no ve precios B2B hasta ser aprobada | M |
| RF-B2B-03 | El administrador de empresa invita usuarios por email y les asigna rol (comprador o administrador) | M |
| RF-B2B-04 | Cada empresa tiene un grupo de precios (lista de precios) asignado | M |
| RF-B2B-05 | Flujo de aprobación interna: pedidos de un comprador sobre un monto configurable requieren aprobación del administrador de empresa | S |
| RF-B2B-06 | Pedido rápido: carga de productos por SKU y cantidad, o por archivo CSV | C |

Las condiciones de pago a crédito, el cupo y el estado de cuenta de cada empresa están en el módulo 16 (CRE).

### 4. Catálogo (CAT)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-CAT-01 | CRUD de productos: nombre, slug, descripción, SKU, marca, imágenes, estado (borrador, publicado, archivado) | M |
| RF-CAT-02 | Variantes por atributos (talla, color, etc.), cada variante con su SKU, precio y stock | M |
| RF-CAT-03 | Categorías jerárquicas (árbol de hasta 3 niveles) | M |
| RF-CAT-04 | Listado con paginación, orden (precio, novedad, más vendidos, mejor valorados) y filtros (categoría, marca, rango de precio, atributos, disponibilidad) | M |
| RF-CAT-05 | Búsqueda sobre nombre, descripción y SKU que ignora tildes y tolera errores de escritura: PostgreSQL full-text (configuración spanish + unaccent) combinado con similitud por trigramas (pg\_trgm) | M |
| RF-CAT-06 | Ficha de producto con galería, variantes, stock disponible, reseñas y productos relacionados | M |
| RF-CAT-07 | Carga de imágenes a Cloudflare R2 con URLs prefirmadas: Angular sube el archivo directo a R2 y el backend solo guarda la referencia; las miniaturas se generan en segundo plano (RF-CAT-12) | S |
| RF-CAT-08 | Importación y exportación masiva de productos por CSV | C |
| RF-CAT-09 | Metadatos SEO por producto y categoría (título, descripción, URL amigable) | C |
| RF-CAT-10 | Autocompletado de productos y categorías mientras el usuario escribe: espera a que deje de teclear, mínimo 2 letras, cancela la búsqueda anterior | S |
| RF-CAT-11 | Búsqueda semántica por significado con pgvector (ej. "algo para el frío" encuentra chaquetas) | C |
| RF-CAT-12 | Generación de miniaturas con sharp: al confirmar la carga, un job en BullMQ descarga la original de R2, genera versiones WebP de 200, 400, 800 y 1600 px de ancho (sin agrandar originales más pequeñas), las sube a R2 y guarda sus URLs | S |
| RF-CAT-13 | Estados de cada imagen: subiendo → procesando → lista o con error; 3 reintentos automáticos con espera creciente; el admin ve el estado y puede reintentar; la tienda solo muestra imágenes listas (si no hay ninguna, un placeholder) | S |
| RF-CAT-14 | Validación antes de procesar (JPEG, PNG o WebP; máximo 10 MB; verificación del tipo real del archivo) y eliminación de la original y sus miniaturas en R2 al borrar la imagen | S |

### 5. Precios e impuestos (PRC)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-PRC-01 | Precio base (B2C) por variante, **con IVA incluido**, con precio anterior opcional para mostrar descuento | M |
| RF-PRC-02 | Listas de precios B2B: precio fijo (sin IVA) o porcentaje de descuento sobre el base sin IVA, por producto o por categoría | M |
| RF-PRC-03 | Precios por volumen (escalas): ej. 1–9 u. a $10, 10–49 u. a $9, 50+ a $8 | S |
| RF-PRC-04 | Cantidad mínima de compra y múltiplo de empaque por producto para clientes B2B | S |
| RF-PRC-05 | Impuestos configurables por producto (IVA con tarifa vigente o 0%), mostrados desglosados | M |
| RF-PRC-06 | Los clientes B2B ven precios sin IVA; los B2C, con IVA incluido (cálculo en RN-15) | S |

### 6. Inventario (INV)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-INV-01 | Stock por variante con registro de movimientos (entrada, salida, ajuste, reserva, liberación) y su motivo | M |
| RF-INV-02 | Reserva de stock al crear el pedido; liberación automática si el pago no se confirma en 15 minutos (plazo mayor y configurable para transferencia bancaria) | M |
| RF-INV-03 | Descuento definitivo del stock en la misma transacción que marca el pedido como pagado (o confirmado, si es a crédito) | M |
| RF-INV-04 | Alerta al administrador cuando una variante baja de su stock mínimo | S |
| RF-INV-05 | Opción por producto de permitir venta sin stock (bajo pedido) con fecha estimada | C |

### 7. Carrito (CART)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-CART-01 | Carrito de invitado (identificado por cookie) y carrito de usuario persistente en base de datos | M |
| RF-CART-02 | Fusión del carrito de invitado con el del usuario al iniciar sesión | M |
| RF-CART-03 | Agregar, cambiar cantidad y quitar ítems, validando stock y cantidades mínimas | M |
| RF-CART-04 | Recálculo de precios al mostrar el carrito; aviso si un precio o la disponibilidad cambió | M |
| RF-CART-05 | Aplicar y quitar cupón con vista previa del descuento | M |
| RF-CART-06 | Email de carrito abandonado a las 24 horas para usuarios registrados | C |

### 8. Checkout (CHK)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-CHK-01 | Checkout en pasos: dirección de envío, método de envío, datos de facturación, método de pago, resumen | M |
| RF-CHK-02 | Checkout como invitado (B2C) con email obligatorio y opción de crear cuenta al final | S |
| RF-CHK-03 | Métodos de envío configurables: tarifa fija, por zona (país, provincia y cantón) y retiro en tienda; envío gratis sobre un monto; tarifa de IVA configurable por método | M |
| RF-CHK-04 | Resumen final con subtotal, descuentos, envío, IVA desglosado y total; revalidación de stock y precios antes de pagar | M |
| RF-CHK-05 | Idempotencia: Angular genera una Idempotency-Key (UUID) por intento de compra y la envía en el header; el backend la registra en la misma transacción que crea el pedido. Misma clave y mismo body: devuelve la respuesta guardada sin volver a ejecutar. Misma clave y body distinto (hash SHA-256 del body normalizado): 422. Clave aún en proceso: 409 con Retry-After. Se guardan las respuestas definitivas (2xx y 4xx), nunca los 5xx ni los timeouts. Las claves expiran a las 24 horas | M |
| RF-CHK-06 | Clientes B2B con crédito aprobado pueden finalizar sin pago inmediato ("pagar a crédito"), dentro de su cupo | S |
| RF-CHK-07 | Campo de orden de compra (OC) y notas del pedido para clientes B2B | S |
| RF-CHK-08 | Un carrito solo puede tener un pedido activo: si el cliente inicia otro checkout del mismo carrito (por ejemplo, en otra pestaña), se le dirige al pedido pendiente en lugar de crear uno nuevo | M |
| RF-CHK-09 | Un pedido con total $0 (por ejemplo, cupón del 100 % con retiro en tienda) se confirma sin pasar por Stripe. Un total mayor que $0 pero menor al mínimo que cobra Stripe ($0,50) se rechaza con un mensaje claro si se paga con tarjeta | M |

### 9. Pagos (PAY)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-PAY-01 | Integración con Stripe (Payment Intents o Checkout) para tarjeta de crédito/débito, con modo prueba en desarrollo; cada llamada que crea un cobro envía su propia clave de idempotencia a Stripe para no cobrar dos veces; el sistema nunca recibe ni guarda datos de tarjeta | M |
| RF-PAY-02 | Confirmación del pago por webhook firmado de Stripe, con la firma verificada; el estado del pedido nunca se confirma solo desde el frontend | M |
| RF-PAY-03 | Registro de cada transacción: monto, moneda, estado, ID de Stripe, respuesta de la pasarela | M |
| RF-PAY-04 | Transferencia bancaria: el cliente sube el comprobante al bucket privado de R2 (acceso con URLs prefirmadas de corta duración) y un operador confirma el pago | S |
| RF-PAY-05 | Reembolso total o parcial desde el panel de administración, ejecutado en Stripe y registrado contra el pedido | S |
| RF-PAY-06 | Capa de abstracción (patrón strategy) para cambiar o sumar pasarelas sin tocar el dominio | S |
| RF-PAY-07 | Pagos tardíos: al vencer la reserva se cancela el PaymentIntent antes de cancelar el pedido. Si aun así llega un pago para un pedido cancelado o ya pagado, se reembolsa completo de forma automática y se avisa al cliente | M |
| RF-PAY-08 | Recuperación de webhooks: un job periódico vuelve a encolar los eventos recibidos que no se procesaron | M |

### 10. Pedidos y envíos (ORD)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-ORD-01 | Creación del pedido con copia inmutable de precios, impuestos, dirección y datos de facturación al momento de la compra | M |
| RF-ORD-02 | Máquina de estados: pendiente de pago → pagado → en preparación → enviado → entregado; y cancelado, reembolsado. Los pedidos B2B agregan pendiente de aprobación (RF-B2B-05) y confirmado (a crédito, aún sin pagar) | M |
| RF-ORD-03 | Historial de cambios de estado con fecha y usuario responsable | M |
| RF-ORD-04 | El cliente ve sus pedidos, detalle y estado; puede cancelar mientras no esté en preparación | M |
| RF-ORD-05 | Número de guía y transportista al marcar como enviado | S |
| RF-ORD-06 | Comprobante del pedido descargable en PDF | S |
| RF-ORD-07 | Solicitud de devolución por ítem con motivo, aprobación del operador y reingreso al inventario | C |
| RF-ORD-08 | Volver a comprar: copiar un pedido anterior al carrito | C |
| RF-ORD-09 | El pedido guarda los datos para la factura electrónica del SRI: tipo y número de identificación del comprador (cédula, RUC, pasaporte o consumidor final), razón social, dirección, email, código del producto y código de tarifa de IVA por línea, forma de pago y plazo; más un estado de facturación (pendiente, emitida, con error) para la integración futura | M |

### 11. Cotizaciones B2B (QUO)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-QUO-01 | Un comprador B2B convierte su carrito en solicitud de cotización con comentarios | S |
| RF-QUO-02 | El administrador de tienda responde con precios ajustados por ítem y fecha de validez | S |
| RF-QUO-03 | Estados: solicitada → respondida → aceptada / rechazada / vencida | S |
| RF-QUO-04 | Una cotización aceptada se convierte en pedido con los precios cotizados | S |
| RF-QUO-05 | Hilo de mensajes entre empresa y tienda dentro de la cotización | C |

### 12. Cupones y promociones (PROMO)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-PROMO-01 | Cupones con código: porcentaje, monto fijo o envío gratis | M |
| RF-PROMO-02 | Restricciones: vigencia, monto mínimo, usos totales, usos por cliente, productos o categorías aplicables, segmento (B2C, B2B o ambos). El uso se aparta al crear el pedido y se devuelve si vence o se cancela sin pagar | M |
| RF-PROMO-03 | Promociones automáticas sin código (ej. 10% en una categoría durante un rango de fechas) | S |
| RF-PROMO-04 | Regla de no acumulación configurable entre cupones, promociones y precios B2B | S |
| RF-PROMO-05 | Promociones tipo "lleva X, paga Y" | C |
| RF-PROMO-06 | Reporte de uso por cupón: veces usado, descuento total otorgado, ventas generadas | C |

### 13. Reseñas y lista de deseos (REV, WISH)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-REV-01 | Solo clientes con un pedido entregado del producto pueden reseñarlo (compra verificada) | S |
| RF-REV-02 | Reseña con calificación de 1 a 5, título, texto y fotos opcionales; una por cliente y producto | S |
| RF-REV-03 | Moderación: las reseñas quedan pendientes hasta que el administrador las aprueba u oculta | S |
| RF-REV-04 | Promedio y distribución de calificaciones visibles en la ficha y en el listado | S |
| RF-REV-05 | Respuesta pública de la tienda a una reseña | C |
| RF-WISH-01 | El cliente registrado agrega y quita productos de su lista de deseos y los mueve al carrito | S |
| RF-WISH-02 | Aviso por email cuando un producto de la lista vuelve a tener stock o baja de precio | C |

### 14. Notificaciones (NOTIF)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-NOTIF-01 | Emails transaccionales vía Resend: verificación, recuperación de contraseña, pedido recibido, pago confirmado, pedido enviado, pedido entregado, cancelación, reembolso | M |
| RF-NOTIF-02 | Envío asíncrono mediante cola con reintentos, desacoplado del flujo de compra | M |
| RF-NOTIF-03 | Plantillas de email versionadas y con variables | S |
| RF-NOTIF-04 | Emails B2B: solicitud de cuenta aprobada o rechazada, invitación de usuario, pedido pendiente de aprobación, cotización respondida | S |
| RF-NOTIF-05 | Alertas internas al administrador: nuevo pedido, stock bajo, nueva solicitud B2B, nueva reseña por moderar | S |
| RF-NOTIF-06 | Notificaciones dentro de la app (campana) para cliente y administrador | C |
| RF-NOTIF-07 | Preferencias del cliente para emails de marketing (opt-in / opt-out) | C |

### 15. Administración y reportes (ADM)

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-ADM-01 | Panel de administración separado con acceso por rol interno | M |
| RF-ADM-02 | Gestión de pedidos: listar, filtrar por estado, fecha, cliente; cambiar estado; ver pagos | M |
| RF-ADM-03 | Gestión de clientes y empresas: ver, bloquear, asignar lista de precios, cupo de crédito y condiciones | M |
| RF-ADM-04 | Gestión de usuarios internos y sus roles | M |
| RF-ADM-05 | Dashboard: ventas del día/semana/mes, ticket promedio, pedidos por estado, productos más vendidos, ventas B2C vs B2B | S |
| RF-ADM-06 | Configuración de la tienda: datos de la empresa, IVA, métodos de envío, pasarelas, textos legales | S |
| RF-ADM-07 | Bitácora de auditoría de acciones administrativas (quién, qué, cuándo, valores antes/después) | S |
| RF-ADM-08 | Exportación de reportes de ventas e inventario a CSV/Excel | C |

### 16. Crédito B2B (CRE)

Es crédito comercial (cuentas por cobrar de pedidos), no préstamos: no hay tablas de amortización ni cuotas. Se construye en dos pasos; el modelo de datos tiene desde el paso 1 tablas separadas para cuentas de crédito, cuentas por cobrar, pagos, aplicaciones de pago y cargos de mora, para que el paso 2 no requiera rediseño.

| ID | Requerimiento | Paso | Prioridad |
| --- | --- | --- | --- |
| RF-CRE-01 | Cuenta de crédito por empresa: cupo máximo, plazo (15, 30 o 60 días) y estado (activa, bloqueada, suspendida); solo el administrador de tienda la crea o modifica | 1 | S |
| RF-CRE-02 | Cada pedido a crédito genera una cuenta por cobrar con monto, fecha de emisión, fecha de vencimiento y saldo | 1 | S |
| RF-CRE-03 | Cupo disponible = cupo − saldo pendiente, validado dentro de una transacción con bloqueo de la fila de la cuenta (SELECT ... FOR UPDATE) para evitar sobregiros por pedidos simultáneos | 1 | S |
| RF-CRE-04 | Job diario que marca las cuentas por cobrar vencidas y bloquea los pedidos a crédito de la empresa | 1 | S |
| RF-CRE-05 | El administrador registra pagos (transferencia u otro medio) con fecha, monto y referencia | 1 | S |
| RF-CRE-06 | Estado de cuenta en pantalla para la empresa y el admin: cupo, saldo, disponible, deudas y pagos | 1 | S |
| RF-CRE-07 | Pagos parciales aplicados automáticamente a la deuda más antigua (FIFO por vencimiento), con opción de aplicación manual por el admin | 2 | S |
| RF-CRE-08 | Intereses por mora calculados diariamente con tasa configurable, registrados como cargos separados de la deuda original | 2 | S |
| RF-CRE-09 | Recordatorios automáticos por email: antes del vencimiento, el día del vencimiento y periódicamente mientras siga vencida | 2 | S |
| RF-CRE-10 | Pago del saldo con un enlace de pago de Stripe; al confirmarse por webhook se aplica igual que un pago manual | 2 | S |
| RF-CRE-11 | Reporte de antigüedad de cartera en el admin: 0–30, 31–60, 61–90 y más de 90 días | 2 | S |
| RF-CRE-12 | Estado de cuenta descargable en PDF | 2 | C |

Si el sistema llega a operar con clientes reales, la tasa de mora y su forma de cobro deben validarse con el marco legal de Ecuador.

### 17. Internacionalización (I18N)

La tienda y el admin funcionan en español (idioma predeterminado) e inglés; agregar un idioma después solo requiere traducciones, no cambios de código.

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-I18N-01 | Toda la interfaz de la tienda y del panel de administración está disponible en español e inglés | M |
| RF-I18N-02 | El idioma forma parte de la URL (/es/... y /en/...), con etiquetas hreflang y un sitemap por idioma para el SEO | M |
| RF-I18N-03 | Selector de idioma visible en todas las páginas; en la primera visita se detecta el idioma del navegador (Accept-Language); la elección se guarda en una cookie y, si el usuario está registrado, en su perfil | M |
| RF-I18N-04 | Contenido del catálogo traducible: nombre, descripción, slug y metadatos SEO de productos y categorías, nombres de atributos y sus valores, y nombres de métodos de envío; el admin edita ambos idiomas en el mismo formulario | M |
| RF-I18N-05 | Si falta una traducción al inglés se muestra el texto en español, y el admin ve un listado de productos y categorías con traducciones incompletas | S |
| RF-I18N-06 | Emails transaccionales en el idioma del usuario; para compras de invitado, en el idioma en que se hizo el pedido | M |
| RF-I18N-07 | Mensajes de error y de validación de la API en el idioma de la petición | M |
| RF-I18N-08 | Fechas, números y montos formateados según el idioma (la moneda es USD en ambos) | S |
| RF-I18N-09 | La búsqueda del catálogo usa la configuración de idioma correspondiente (spanish o english) sobre el texto traducido | S |

## Reglas de negocio transversales

Estas reglas cruzan varios módulos y deben vivir en la capa de dominio, no en los controladores.

| ID | Regla |
| --- | --- |
| RN-01 | Orden de cálculo del precio: precio de lista (base o B2B) → escala por volumen → promoción automática → cupón → envío → IVA. En B2C el IVA ya está incluido y se desglosa; en B2B se suma al final (RN-15). El envío lleva la tarifa de IVA de su método. |
| RN-02 | El precio que paga el cliente es siempre el calculado por el backend; el frontend solo lo muestra. |
| RN-03 | Un pedido guarda una copia de precios, impuestos, direcciones y datos de facturación; cambios posteriores en el catálogo no lo alteran. |
| RN-04 | El stock nunca puede quedar negativo salvo en productos marcados como venta bajo pedido. |
| RN-05 | Un pedido B2B a crédito se rechaza si supera el cupo disponible, si la cuenta de crédito está bloqueada o si la empresa tiene alguna cuenta por cobrar vencida. El bloqueo por vencimiento se levanta automáticamente al pagarse lo vencido. |
| RN-06 | Todos los montos se guardan como enteros en centavos (o numeric), nunca como float. Moneda única: USD. |
| RN-07 | Los productos y clientes con pedidos asociados no se eliminan físicamente: se archivan o anonimizan (soft delete). |
| RN-08 | Un pedido solo pasa a "pagado" por confirmación de Stripe (webhook) o por confirmación manual de un operador. Única excepción: los pedidos con total $0 (RF-CHK-09). |
| RN-09 | Las cotizaciones vencidas no pueden convertirse en pedido; deben solicitarse de nuevo. |
| RN-10 | Un pago se aplica primero a la cuenta por cobrar con el vencimiento más antiguo (FIFO). El orden entre cargos de mora y capital dentro de una deuda es configurable. |
| RN-11 | Los intereses por mora se registran como cargos separados; nunca modifican el monto original de la deuda ni del pedido. |
| RN-12 | Los pedidos a crédito no pasan por Stripe en el checkout; al validarse el cupo disponible pasan a "confirmado", no a "pagado", y descuentan el stock en ese momento. Lo que se debe se consulta en la cuenta por cobrar. |
| RN-13 | El español es el idioma predeterminado y el de respaldo cuando falta una traducción. El pedido guarda el idioma en que se hizo y copia los nombres de productos en ese idioma. Los datos tributarios para el SRI se guardan siempre en español. |
| RN-14 | La zona horaria de la tienda es America/Guayaquil. Define cuándo empieza y termina un día para el negocio: vigencia de cupones y promociones, reportes por día o mes, jobs diarios (vencimientos, mora) y fechas de vencimiento. Las fechas que ingresa el admin se interpretan en esa zona, sin importar dónde esté. |
| RN-15 | El precio que ve el cliente es el que manda. En B2C el total de la línea es precio con IVA × cantidad − descuento, y el IVA se extrae de ese total: tres unidades de $19,99 cuestan $59,97. En B2B la base es precio sin IVA × cantidad − descuento, y el IVA se suma. |
| RN-16 | Marcar un pedido como pagado, consumir su reserva de stock y confirmar el uso del cupón ocurren en una sola transacción. Un pedido pagado nunca se cancela por vencimiento de la reserva. |

## Requerimientos no funcionales clave

No son el foco de este documento, pero condicionan el diseño desde el primer módulo.

| ID | Área | Requerimiento |
| --- | --- | --- |
| RNF-01 | Arquitectura | Monolito modular en NestJS: un módulo por dominio, comunicación entre módulos por servicios o eventos internos |
| RNF-02 | Seguridad | Contraseñas con argon2 o bcrypt, rate limiting en auth, CORS restringido, Helmet, validación de DTOs con class-validator; protección CSRF (cookies SameSite + token de doble envío), necesaria porque la sesión viaja en cookies |
| RNF-03 | Seguridad | Cumplimiento PCI delegado a Stripe: el sistema nunca recibe ni guarda números de tarjeta |
| RNF-04 | Datos | Migraciones versionadas con Drizzle Kit; transacciones en checkout, pagos, inventario y crédito |
| RNF-05 | Rendimiento | Listado de catálogo bajo 300 ms (p95) con índices (incluidos GIN para full-text y trigramas) y caché de lecturas frecuentes |
| RNF-06 | Procesos asíncronos | Cola de trabajos (BullMQ + Redis) para emails, vencimiento de pedidos sin pagar, recuperación de webhooks, vencimiento de cotizaciones, jobs diarios de crédito y limpieza de claves de idempotencia vencidas. Redis se usa solo para BullMQ |
| RNF-07 | API | REST versionada (/api/v1), documentada con Swagger/OpenAPI, errores con formato uniforme |
| RNF-08 | Calidad | Pruebas unitarias del dominio (precios, cupones, inventario, aplicación de pagos y mora) y e2e de checkout y pagos, incluidas peticiones duplicadas y concurrentes |
| RNF-09 | Observabilidad | Logs estructurados con ID de correlación por petición; endpoint de health check |
| RNF-10 | Frontend | Una sola app Angular 22: tienda en / y admin en /admin con lazy loading y guard por rol; componentes standalone; signals y computed() para el estado; httpResource para cargar datos; Signal Forms en checkout y admin; zoneless con OnPush; RxJS solo para flujos asíncronos complejos (autocompletado, reintentos); imágenes con NgOptimizedImage y srcset para que el navegador elija la miniatura adecuada; diseño responsive |
| RNF-11 | Despliegue | Contenedores Docker y pipeline CI que ejecuta lint, pruebas y migraciones; la plataforma de despliegue está por definir (ver Decisiones) |
| RNF-12 | Renderizado | SSR solo en la tienda, con hidratación incremental. Modo de render por ruta: pre-render para páginas estáticas; servidor para catálogo y ficha de producto; cliente para carrito, checkout, cuenta y todo /admin |
| RNF-13 | Extensibilidad | Abstracciones con patrón strategy: PaymentGateway (Stripe), StorageService (R2 o S3) y SearchService (PostgreSQL o Meilisearch), para cambiar de proveedor sin tocar el dominio |
| RNF-14 | Archivos | Dos buckets en R2: uno público detrás del CDN para imágenes de productos y uno privado para comprobantes y documentos B2B, accesible solo con URLs prefirmadas de corta duración |
| RNF-15 | Internacionalización | Frontend con la i18n oficial de Angular (@angular/localize): un build por idioma servido bajo /es y /en, compatible con SSR. Backend con nestjs-i18n, que resuelve el idioma desde Accept-Language. Contenido del catálogo en tablas de traducción por idioma. Ningún texto visible queda escrito directamente en el código |
| RNF-16 | Fechas | Los instantes se guardan en UTC (timestamptz) y los días del calendario como date; la API usa ISO 8601 con Z; el servidor corre con TZ=UTC; la conversión a hora local se hace solo al mostrar (DatePipe en Angular; Intl.DateTimeFormat en emails y PDF, con la zona del usuario o la de la tienda); las zonas se identifican por nombre IANA, nunca por offset |

## Plan por etapas

Seis etapas, cada una entregable por sí sola; el MVP B2C completo llega al final de la etapa 2.

1. **Fundaciones**: estructura del monolito modular, configuración, Drizzle + PostgreSQL, manejo global de errores, Swagger, AUTH (01–06) con sesión en cookies y CSRF, USR (01–03, 05), ADM (04) para roles internos, I18N (01–03, 07–08), NOTIF (02) y los emails de verificación y recuperación de contraseña de NOTIF (01) e I18N (06). Angular 22: una sola app con rutas de tienda y /admin, SSR configurado por ruta, login y registro.
2. **MVP de venta B2C**, en dos entregas:
   - **2a. Primera venta de punta a punta**: CAT (01–04, 06) con imágenes cargadas por seed, PRC (01, 05), INV (01–03), CART (01, 03–04), CHK (01, 03 con tarifa fija y retiro, 04–05, 08–09), PAY (01–03, 07–08) con Stripe en modo prueba, ORD (01–04, 09), NOTIF (01, emails de pedido), ADM (01–02), I18N (04, 06).
   - **2b. MVP completo**: CAT (05, 07, 12–14) con búsqueda pg\_trgm e imágenes en R2, CART (02, 05), PROMO (01–02), CHK (03, envío por zona).
3. **B2B y crédito básico**: B2B (01–05), PRC (02–04, 06), CHK (06–07), QUO (01–04), CRE (01–06), NOTIF (04), ADM (03).
4. **Crecimiento**: USR (04), INV (04), CHK (02), PROMO (03–04), I18N (05, 09), REV (01–04), WISH (01), CAT (10), NOTIF (03, 05), ADM (05–07), PAY (04–06), ORD (05–06).
5. **Crédito avanzado**: CRE (07–11).
6. **Extras (Could)**: todo lo marcado con prioridad C, incluidos CAT-11 y CRE-12, según tiempo disponible.

## Decisiones

Ocho decisiones están tomadas y una sigue abierta; no bloquea el inicio del desarrollo.

### Tomadas

| Decisión | Elección |
| --- | --- |
| Pasarela de pagos | Stripe, con modo prueba en desarrollo |
| Almacenamiento de archivos | Cloudflare R2 (API compatible con S3) |
| Miniaturas de imágenes | Pre-generadas en el backend con sharp y BullMQ (RF-CAT-12 a 14) |
| Frontend | Una sola app Angular 22 para tienda y admin |
| Renderizado | SSR solo en la tienda |
| Idiomas | Español (predeterminado) e inglés, interfaz y contenido (módulo 17) |
| Crédito B2B | Completo, construido en dos pasos (módulo 16) |
| Facturación SRI | Integración en una fase posterior; el pedido guarda los datos necesarios (RF-ORD-09) |

### Abiertas

- [ ] **Despliegue**: plataforma por definir; en evaluación AWS.
