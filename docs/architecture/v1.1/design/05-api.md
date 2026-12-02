# Contrato REST de HelpDesk

Material de diseño del DAS v1.1, aprobado y congelado mediante SC-03. El contrato vigente [OpenAPI 1.2.0](../openapi.yaml), en formato OpenAPI 3.1.1, documenta 22 rutas y 27 operaciones bajo `/api/v1`. Las extensiones de cada operación indican el rol general y su trazabilidad hacia RF, RNF y CU. [ERS, contrato de errores](../../../requisitos/ERS_v1.2.md#81-interacción-y-contrato-de-errores)

## Convenciones

- API REST de mismo origen. Las entradas de negocio con cuerpo se reciben como JSON UTF-8. Los DTO aceptan únicamente los campos de su contrato. Se mantienen los UUID, las fechas UTC con sufijo Z, los arrays vacíos en listados y los campos de detalle que pueden tener valor nulo.
- `GET /csrf` es accesible antes de autenticar y puede abrir una sesión HTTP anónima. La SPA envía el token de Spring Security en `X-CSRF-TOKEN` con las mutaciones, incluido `POST /session`. Se utiliza `JSESSIONID` para el estado de sesión. El servidor renueva el ID al autenticar y la SPA obtiene otro token tras entrar o salir. Las respuestas de API emplean `Cache-Control: no-store`. [Seguridad y CSRF](04-security-and-concurrency.md#sesiones-autenticación-y-csrf)
- Las convenciones de texto, longitudes y comparación se precisan en el modelo de datos. [Texto e instantes](03-domain-and-data.md#convenciones-de-texto-e-instantes)

## Recursos y visibilidad

| Ámbito | Recursos y sesión |
|---|---|
| Identidad y acceso | Inicio y salida en `/session`. El perfil y el cambio de contraseña propia se consultan desde `/me` y `/me/password`. El cambio confirmado devuelve 204 y exige autenticarse de nuevo. |
| USER | Lista y detalle bajo `/me/tickets`, con alta y comentarios. Se consulta por propietario. El detalle público muestra las autorías como «Solicitante» o «Soporte» y la solución de soporte cuando corresponda. |
| AGENT | Cola y detalle bajo `/support/tickets`. El detalle técnico muestra la conversación con sus autores identificados, el responsable, la solución y la versión. Permite comentar, reclasificar, asumir, liberar y cerrar según estado y permisos. |
| ADMIN | Cuentas y categorías bajo `/admin`. El DTO de renombrado recibe `name` y el de estado recibe `active`. El restablecimiento de otra cuenta usa un DTO de credencial y devuelve 204. La autodesactivación y el restablecimiento administrativo propio se deniegan. |
| Catálogo y panel | `/categories` ofrece categorías activas para selección a USER y AGENT. `/dashboard` devuelve recuentos del ámbito del actor. ADMIN recibe recuentos de cuentas y categorías. |

La cola combina por AND los filtros de estado, prioridad y asignación. La asignación usa todos (`ALL`), propios (`MINE`, actual o final) y sin asignar (`UNASSIGNED`). La búsqueda utiliza un ID exacto o una subcadena literal del asunto, con los parámetros mutuamente excluyentes. Los listados de incidencias se ordenan por fecha de creación descendente y desempate ascendente por ID.

## Versión para las acciones de soporte

El detalle técnico devuelve `version` como entero. Reclasificar, asumir, liberar y cerrar remiten ese valor en el parámetro de consulta `version`. Las respuestas de éxito de estas acciones incluyen el nuevo detalle. Un conflicto 409 indica que conviene actualizar el recurso antes de decidir otra acción. Las comprobaciones de permiso y responsabilidad usan el estado del servidor.

El comentario se confirma sobre una incidencia abierta, con comprobación de visibilidad y versión en servidor. La respuesta devuelve el comentario publicado. El cliente de soporte que necesite hacer otra acción actualiza el detalle para obtener la versión aplicable. La vista del solicitante utiliza solo los campos públicos. [Coordinación de las escrituras](04-security-and-concurrency.md#consistencia-transaccional)

## Errores

| HTTP | Uso en operaciones documentadas |
|---|---|
| 400 | Formato, parámetro o dato inválido. Incluye la versión ausente o inválida cuando se exige. |
| 401 | Sesión autenticada ausente o inválida. El acceso rechazado usa el mismo mensaje para credenciales incorrectas, cuenta desconocida, inactiva o bloqueada. |
| 403 | Permiso, CSRF o comprobación de la contraseña actual rechazados. El cambio propio usa el mismo rechazo para verificación incorrecta o bloqueada. |
| 404 | Recurso principal inexistente o no visible. La consulta propia y sus mutaciones usan la misma respuesta para ambos supuestos. |
| 409 | Estado, versión o regla de negocio incompatible. Incluye categoría de destino no disponible, duplicados y mínimos activos. |
| 500 | Error interno genérico. |

Las respuestas siguen `ErrorResponse` con código estable, mensaje y campos corregibles opcionales. Se excluyen secretos, datos no autorizados y trazas. Spring Security responde a los rechazos que identifica la cadena. Spring MVC y su gestión centralizada de excepciones traducen la validación y las excepciones de aplicación. El contrato establece los rechazos aplicables a defectos aislados. Una petición con defectos simultáneos puede hallar cualquiera de los controles aplicables.

## Estado de la SPA y reintentos

La SPA consulta `GET /me` al arrancar. Si llega un 401 de sesión, descarta el perfil y las vistas protegidas. Si falla el control CSRF y puede haber caducado o cambiado la sesión, consulta el perfil y actualiza la pantalla antes de solicitar otro token. Se mantienen el perfil y el token en la memoria de la pestaña. La interfaz muestra errores de comunicación y permite que el usuario consulte el listado, detalle, perfil o vista administrativa pertinente antes de decidir un nuevo envío. La pérdida de una respuesta de mutación requiere verificar el resultado antes de repetirla. [Frontend y recorridos](02-architecture.md#frontend-y-recorridos)
