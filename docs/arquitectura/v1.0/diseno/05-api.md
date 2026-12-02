# Contrato REST de HelpDesk

Parte de la línea base arquitectónica aprobada y congelada. El [OpenAPI 3.1.1](../openapi.yaml) contiene el contrato detallado de la API. El contrato se basa en la [ERS v1.1, §§3, 4 y 8](../../../requisitos/ERS_v1.1.md), línea base vigente. Véanse el [modelo de datos](03-dominio-y-datos.md) y el [diseño de seguridad y concurrencia](04-seguridad-y-concurrencia.md). [DAS v1.0](../DAS.md)

## Convenciones

- Base de mismo origen `/api/v1`; en desarrollo la SPA la alcanza mediante el proxy Vite. Cuerpos JSON UTF-8 y respuestas `application/json`, salvo 204 de cuerpo vacío. Todas las respuestas de la API llevan `Cache-Control: no-store` y `X-Request-Id` con correlación UUID generada por el servidor.
- UUID canónico de 36 caracteres con guiones, en minúsculas en las respuestas. Se admiten mayúsculas hexadecimales al recibir un UUID completo. Los instantes se devuelven en UTC con tres cifras de fracción y `Z`. Las listas son arrays y, cuando estén vacías, `[]`. Los campos opcionales de la forma de un detalle aparecen como `null` cuando corresponde.
- Nombres de estado `NEW`, `IN_PROGRESS`, `CLOSED`, prioridad `BAJA`, `NORMAL`, `ALTA`, `CRÍTICA`, rol `USER`, `AGENT`, `ADMIN`. Recorte y comparación de texto según [03](03-dominio-y-datos.md#convenciones-de-texto-identificadores-e-instantes). Los documentos de entrada tienen campos cerrados y se validan en el orden de la ERS. Los límites de texto abierto se aplican después de recortar. La restricción de U+0000 rige en los valores textuales ordinarios de cuerpos y filtros, incluidos los nombres observados. Las contraseñas de alta, acceso, cambio y restablecimiento se reciben con su secuencia exacta. La SPA decodifica los escapes de captura antes de serializar cadenas JSON o construir una consulta UTF-8. [Captura en la SPA](02-arquitectura.md#frontend-y-recorridos)
- `HDSESSION` autentica a partir de la cookie. Toda mutación exige `Origin` de la aplicación y `X-CSRF-Token` de `GET /csrf`. El token inicial se vincula a la cookie `HDCSRF` y se usa la prueba autenticada con sesión vigente. En 401 se envía `WWW-Authenticate: Session realm="HelpDesk"` como desafío de la API de sesión. El frontend presenta su pantalla de acceso. [RFC 9110, respuesta 401](https://www.rfc-editor.org/rfc/rfc9110.html#name-401-unauthorized)

## Recursos y operaciones

Los roles en estas tablas son permisos generales. Todas las operaciones con rol aplican RF-03 y RF-04. RF-23 se aplica a las operaciones de negocio. Los códigos de éxito y las precondiciones se detallan por ruta. `Origin` y la prueba CSRF son parámetros obligatorios comunes de las mutaciones.

### Identidad, panel y catálogo de selección

| Método y ruta | Rol | Entrada y precondición | Éxito | Trazabilidad |
|---|---|---|---|---|
| `GET /csrf` | Público | Cookies opcionales. Usa la prueba de la sesión si está vigente, o el modo previo al acceso. | `200 CsrfToken`. Puede establecer `HDCSRF`. | RF-01–RF-03, RNF-02 · CU-01 |
| `POST /session` | Público con CSRF | `LoginRequest {identifier, password}`. Cuenta activa, contraseña válida y acceso sin bloqueo. | `200 Profile`. Emite nueva `HDSESSION` y retira `HDCSRF`. | RF-01, RF-03, RNF-01, RNF-02 · CU-01 |
| `DELETE /session` | Todos | Sesión propia, sin cuerpo. | `204`, retira `HDSESSION`. | RF-02, RF-03, RNF-02 · CU-01 |
| `GET /me` | Todos | Sesión y cuenta vigentes. | `200 Profile {identifier, name, role}`. | RF-03–RF-05 · CU-01, CU-09 |
| `POST /me/password` | Todos | `ChangePasswordRequest {currentPassword, newPassword}`. Se verifica la actual y, tras el éxito, una nueva válida y distinta. | `204`, revoca todas las sesiones propias y retira `HDSESSION`. | RF-03, RF-21, RNF-01, RNF-02 · CU-09 |
| `GET /dashboard` | Todos | Cuenta y rol vigentes. Consulta renovada al volver al panel. | `200 UserDashboard`, `AgentDashboard` o `AdminDashboard`. | RF-22, RNF-03 · CU-10 |
| `GET /categories` | USER, AGENT | Catálogo de selección activa. | `200 CategoryRef[]`, orden por ID ascendente. | RF-08 · CU-02, CU-06 |

### Solicitante

| Método y ruta | Entrada y precondición USER | Éxito | Trazabilidad |
|---|---|---|---|
| `GET /me/tickets` | Listado del propietario autenticado. | `200 UserTicketSummary[]`. | RF-10 · CU-03 |
| `POST /me/tickets` | `CreateTicketRequest {subject, description, categoryId, priority}`. Prioridad obligatoria y categoría activa. Los datos de control se generan en el servidor. | `201 UserTicketDetail`, `Location` al nuevo detalle. | RF-09, RF-23 · CU-02 |
| `GET /me/tickets/{ticketId}` | Ticket visible del propietario. | `200 UserTicketDetail`. | RF-11 · CU-03 |
| `POST /me/tickets/{ticketId}/comments` | Propietario y ticket abierto. `CommentRequest {text}`. | `201 UserComment`. | RF-12, RF-23 · CU-03 |

### Soporte

| Método y ruta | Entrada y precondición AGENT | Éxito | Trazabilidad |
|---|---|---|---|
| `GET /support/tickets` | Filtros opcionales detallados abajo. Cola de todos los estados. | `200 AgentTicketSummary[]`. | RF-13, RF-15 · CU-06 |
| `GET /support/responsibles` | Referencias distintas de responsables actuales o finales de tickets de la cola, incluidas cuentas inactivas con referencias. | `200 PersonRef[]`, orden por ID ascendente. | RF-15 · CU-06 |
| `GET /support/tickets/{ticketId}` | Ticket existente. | `200 AgentTicketDetail`. | RF-14 · CU-06, CU-07 |
| `POST /support/tickets/{ticketId}/comments` | Ticket abierto, cualquiera que sea su asignación. `CommentRequest {text}`. | `201 AgentComment`. | RF-18, RF-19.2, RF-23 · CU-07 |
| `PUT /support/tickets/{ticketId}/category` | `ReclassifyRequest {categoryId}` y `X-Ticket-Observation`. Origen compatible y ticket abierto. Si cambia, destino activo. El destino igual a la categoría actual puede permanecer aunque esté inactivo. | `200 AgentTicketDetail`, observación actualizada. | RF-16, RF-23 · CU-06 |
| `POST /support/tickets/{ticketId}/assignment` | Sin cuerpo, `X-Ticket-Observation` del ticket abierto y libre. Asunción por el actor. Primera asunción fija inicio. | `200 AgentTicketDetail`, asignación nueva. | RF-17, RF-17.1, RF-17.3, RF-23 · CU-06 |
| `DELETE /support/tickets/{ticketId}/assignment` | Sin cuerpo, `X-Ticket-Observation` de la asignación propia IN_PROGRESS vigente. | `200 AgentTicketDetail`, ticket libre. | RF-17, RF-17.2, RF-17.3, RF-23 · CU-06 |
| `POST /support/tickets/{ticketId}/closure` | `CloseTicketRequest {solution}` y `X-Ticket-Observation` de la asignación propia IN_PROGRESS vigente. La solución es texto de 10–2.000 puntos de código. | `200 AgentTicketDetail` con la solución, autor y fecha definitiva. | RF-19, RF-19.1, RF-19.3, RF-19.4, RF-20, RF-23 · CU-08 |

En cada operación que recibe `X-Ticket-Observation`, la cabecera lleva intacta la observación opaca obtenida del detalle técnico. Ante 409, el cliente actualiza el detalle y pide que el actor vuelva a decidir. El servidor valida firma, actor, recurso, revisiones y autorización vigente. [Compatibilidad de las observaciones](04-seguridad-y-concurrencia.md#observaciones-y-responsabilidad)

### Administración

| Método y ruta | Entrada y precondición ADMIN | Éxito | Trazabilidad |
|---|---|---|---|
| `GET /admin/accounts` | Visibilidad de cuentas activas e inactivas. | `200 Account[]`, orden por ID ascendente. | RF-07 · CU-04 |
| `POST /admin/accounts` | `CreateAccountRequest {identifier, name, role, password}`. Identificador único en todos los estados. | `201 Account`, activa. | RF-06, RF-23 · CU-04 |
| `PUT /admin/accounts/{accountId}/name` | `RenameRequest {observedName, name}`. Igualdad del nombre observado con el vigente. | `200 Account`. | RF-07, RF-23 · CU-04 |
| `PUT /admin/accounts/{accountId}/status` | `StatusRequest {observedActive, active}`. Origen compatible y al menos un ADMIN activo al confirmar. | `200 Account`, o `204` con retirada de cookie si confirma una autodesactivación. | RF-03, RF-07, RF-23 · CU-04 |
| `POST /admin/accounts/{accountId}/password-reset` | `ResetPasswordRequest {newPassword}`. Cuenta existente, activa o inactiva. | `204`. Revoca las sesiones de la cuenta y retira la cookie si es propia. | RF-03, RF-07, RF-23 · CU-04 |
| `GET /admin/categories` | Catálogo completo. | `200 AdminCategory[]`, orden por ID ascendente. | RF-08 · CU-05 |
| `POST /admin/categories` | `CreateCategoryRequest {name}`. Nombre único en todos los estados. | `201 AdminCategory`, activa. | RF-08, RF-23 · CU-05 |
| `PUT /admin/categories/{categoryId}/name` | `RenameRequest {observedName, name}`. Nombre único y origen compatible. | `200 AdminCategory`. | RF-08, RF-23 · CU-05 |
| `PUT /admin/categories/{categoryId}/status` | `StatusRequest {observedActive, active}`. Origen compatible y al menos una categoría activa al confirmar. | `200 AdminCategory`. | RF-08, RF-23 · CU-05 |

Una actualización de nombre compara la grafía observada con el valor recortado vigente. La unicidad de la categoría se compara mediante plegado Unicode y admite un cambio de grafía de la misma fila. Una actualización de nombre o estado con origen compatible y valor igual tiene éxito sin escritura ni revocación. En el restablecimiento la intención siempre es reemplazar la credencial y revocar sesiones. Los efectos de desactivar un AGENT se aplican como parte de RF-07 y la respuesta solo contiene los datos de cuenta autorizados.

## DTO y consultas

| DTO | Campos y alcance |
|---|---|
| `CsrfToken`, `Profile` | `{token}` y `{identifier, name, role}`, respectivamente. La prueba CSRF es distinta de la credencial de sesión. |
| `CategoryRef`, `PersonRef` | `{id, name}`. `PersonRef` se usa para autoría y responsabilidad de soporte. |
| `Account`, `AdminCategory` | Cuenta `{id, identifier, name, role, active}`. Categoría `{id, name, active}`. |
| `UserTicketSummary` | `{id, subject, status, priority, createdAt}`. |
| `UserTicketDetail` | Campos de `UserTicketSummary` y `{description, category: CategoryRef, startedAt, closedAt, comments: UserComment[], solution: UserSolution \| null}`. `startedAt` y `closedAt` son anulables. |
| `AgentTicketSummary` | Campos de `UserTicketSummary` y `{category: CategoryRef, responsible: PersonRef \| null}`. |
| `AgentTicketDetail` | Campos de `AgentTicketSummary` y `{description, startedAt, closedAt, comments: AgentComment[], solution: AgentSolution \| null, assignedToMe, observation}`. Fechas de inicio y cierre son anulables. `assignedToMe` compara el responsable con el actor y sirve para presentar los controles. `observation` se trata como un valor opaco. |
| `UserComment`, `UserSolution` | Comentario `{id, text, at, author}` con `Solicitante` o `Soporte`. Solución `{text, author}` con `Soporte`. Su instante coincide con `closedAt` del detalle. |
| `AgentComment`, `AgentSolution` | Comentario `{id, text, at, author: PersonRef}`. Solución `{text, at, author: PersonRef}` con responsable final y fecha de cierre. |
| `UserDashboard` | `{role: "USER", total, byStatus}`. `byStatus` tiene las tres claves de estado. |
| `AgentDashboard` | `{role: "AGENT", total, byStatus, unassignedOpen, mineOpen}`. Los dos últimos son subconjuntos de abiertos. |
| `AdminDashboard` | `{role: "ADMIN", accounts: {active, inactive, byRole}, categories: {active, inactive}}`. `byRole` tiene las tres claves de rol e incluye cuentas activas e inactivas. |

Todas las claves de recuento están presentes, incluido el valor cero. El perfil y las listas típicas de interfaz se proyectan con tipos cerrados. Los campos de técnico y de observación se emiten solo en DTO de soporte. Las vistas y respuestas ADMIN se limitan a administración. El servidor conserva la identidad real de los autores y muestra la grafía vigente donde corresponda.

### Filtros de soporte

Opcionales en `GET /support/tickets`. `status` y `priority` admiten un valor de su enumeración. `assignment` admite `ALL` (por defecto), `UNASSIGNED`, `MINE` y `RESPONSIBLE`. Este último exige `responsibleId` y los demás modos lo rechazan. `UNASSIGNED` selecciona responsable nulo y `MINE` responsable actual o final igual al actor. El selector `GET /support/responsibles` da los únicos responsables ofrecidos por la interfaz. Ante un UUID consultado que carezca de tickets visibles, el filtro devuelve `[]`.

La búsqueda admite `id` exacto o `subject` como subcadena literal, usando recorte y plegado Unicode. Estos parámetros son mutuamente excluyentes y se combinan con los filtros mediante AND. La entrada decodifica la consulta una sola vez en UTF-8 tras el permiso general. U+0000 en `subject`, la cadena vacía tras recorte, enumeraciones fuera del dominio y combinaciones incompatibles producen 422 al alcanzar la validación semántica. Una codificación malformada, un UUID no interpretable o un parámetro repetido producen 400. Un conjunto sin coincidencias da `[]`. Las dos listas se ordenan por creación descendente e ID canónico ascendente en caso de empate. Las conversaciones se ordenan por `at` ascendente y luego ID ascendente.

## Precedencia y errores

La entrada procesa las siguientes etapas con el guardián de [04](04-seguridad-y-concurrencia.md#transacciones-y-orden-de-confirmación). Si falla la adquisición del guardián, se aplica el error técnico antes de poder evaluar los controles. Con el guardián adquirido se aplica la primera condición de rechazo que corresponda.

1. **Autenticación.** En rutas protegidas se verifica cookie, sesión y cuenta. Ausencia o invalidez da 401. El acceso inicial realiza la comprobación de credenciales después de CSRF y de interpretar el objeto de entrada.
2. **CSRF.** Mutaciones exigen prueba y `Origin` de mismo origen. Una prueba rechazada da 403.
3. **Permiso general.** Roles admitidos por método y ruta. Operaciones fuera del conjunto permitido bajo la API se deniegan por defecto. Un ADMIN que intente un acceso a tickets recibe 403 antes de interpretar el ID.
4. **ID de la ruta.** Un UUID no interpretable da 400 donde corresponda.
5. **Visibilidad y permiso de recurso.** La misma respuesta 404 se usa para ID inexistente o ticket USER ajeno. Liberar/cerrar sobre responsable ajeno recibe 403 si la cabecera, examinada para este control, carece de prueba verificable de intención propia previa. En un JSON legible, un intento explícito de modificar prioridad, rol o identificador, o de imponer asignación a terceros, también recibe 403 en las rutas aplicables, incluso al mismo valor. La inspección de claves se efectúa al decodificar el objeto y precede a la validación del resto de sus campos. La omisión de asignación del cliente es obligatoria en el alta.
6. **Formato y datos.** JSON quebrado, tipo de contenido incompatible, propiedades JSON repetidas, UUID textual no interpretable y sintaxis no interpretable de la observación dan 400. Forma JSON semánticamente inválida, campos ausentes, ajenos o nulos, límites, duplicados, destino de categoría desconocido o inactivo y prueba de observación ausente o con firma inválida dan 422 si se llegó a esta etapa. Una categoría inactiva igual a la actual es un destino admisible en la reclasificación. En una operación sin cuerpo, un cuerpo presente se trata como formato inválido si no se puede interpretar, y como entrada semánticamente indebida si es interpretable y carece de un intento prohibido. En un objeto de acceso con claves del contrato, credenciales ausentes, de tipo incorrecto, fuera de dominio, incorrectas o bloqueadas producen el 401 genérico tras aplicar RNF-01 donde corresponda. El cambio propio consulta el bloqueo al llegar a la comprobación de la credencial actual. La nueva contraseña se valida después de comprobar la actual, conforme a RF-21.
7. **Precondiciones y concurrencia.** Ticket terminal o asignación/estado/origen observado incompatible, último ADMIN/categoría activa o conflicto transaccional dan 409. Un cambio concurrente de categoría u otra observación inválida para la intención sigue esta etapa cuando la petición es semánticamente válida. Un 409 técnico también cubre rollback por espera, serialización o interbloqueo del guardián. Los fallos internos se traducen a 500 genérico.

El escape JSON `\u0000` es formato válido. Tras decodificarlo en un texto ordinario, el control semántico da 422 `DATOS_INVALIDOS` y rechaza el valor antes de comparar, buscar o persistir. Un carácter de control sin escapar dentro de un literal JSON es un defecto de formato y da 400 cuando se llega a esa etapa. En `POST /session`, un `identifier` con U+0000 da el 401 genérico de credenciales fuera de dominio tras superar CSRF y con formato interpretable. Ese valor queda fuera de búsquedas y contadores de acceso. Las contraseñas conservan U+0000 dentro de la secuencia exacta que se comprueba o deriva.

Los errores siguen `ErrorResponse {code, message, correlationId, fields?}`. `fields` contiene pares `{field, code}` de campos conocidos corregibles, sin valores de entrada. La correlación coincide con `X-Request-Id`. Cada rechazo de visibilidad usa `NO_ENCONTRADO`, el mensaje «Recurso no encontrado.» y la forma común sin `fields`. Cada respuesta de acceso rechazado usa `CREDENCIALES_INVALIDAS` y «No ha sido posible iniciar sesión.». Una sesión inválida devuelve `NO_AUTENTICADO` y «Se requiere una sesión válida.». El fallo interno usa `ERROR_INTERNO` y «No ha sido posible completar la operación.». Estas respuestas genéricas prescinden de `fields`.

| HTTP | Códigos de aplicación y condición |
|---|---|
| 400 | `FORMATO_INVALIDO`. Formato, codificación o ID no interpretable. |
| 401 | `NO_AUTENTICADO`, `CREDENCIALES_INVALIDAS`. Sesión ausente/inválida o acceso rechazado genéricamente. |
| 403 | `PROHIBIDO`, `CSRF_INVALIDO`, `ACCESO_BLOQUEADO`. Permiso general o de recurso, prueba CSRF o bloqueo comprobado en el cambio propio. |
| 404 | `NO_ENCONTRADO`. Misma forma para recurso ausente o invisible. |
| 409 | `PRECONDICION_INCOMPATIBLE`, `CONFLICTO_CONCURRENTE`, `ULTIMO_ADMIN_ACTIVO`, `ULTIMA_CATEGORIA_ACTIVA`. |
| 422 | `DATOS_INVALIDOS`, `DUPLICADO`, `CATEGORIA_NO_SELECCIONABLE`, `CREDENCIAL_ACTUAL_INVALIDA`. Esta última cubre el quinto fallo de contraseña actual, que activa el bloqueo. |
| 500 | `ERROR_INTERNO`. Fallo interno sin trazas ni valores de entrada. |

| Defectos simultáneos con el guardián adquirido | Primer rechazo |
|---|---|
| Sesión revocada, CSRF ausente y cuerpo inválido en una mutación protegida | 401 de sesión. |
| Sesión vigente, CSRF inválido y rol incorrecto para la mutación | 403 de CSRF. |
| ADMIN con CSRF válido y UUID mal formado en una mutación de soporte | 403 de permiso general. |
| USER con UUID interpretable de ticket ajeno y U+0000 en el comentario | 404 común. |
| AGENT autorizado, prioridad presente en un JSON interpretable de reclasificación y categoría inválida | 403 de permiso. |
| Cierre con intención propia anterior válida, asignación cambiada y U+0000 en la solución | 422 de datos. Con solución válida se devuelve 409 por asignación observada. |

### Ejemplos del dominio textual

Ejemplos sintéticos. Se presuponen los permisos y las demás precondiciones salvo cuando se indican expresamente.

| Entrada | Validación prevista |
|---|---|
| `POST /session` con `{"identifier":"Demo\u0000User","password":"Ejemplo\u0000dePrueba-01"}` y CSRF válido | 401 `CREDENCIALES_INVALIDAS`. El cuerpo es JSON válido y el identificador está fuera de dominio. Con CSRF inválido prevalece 403. |
| Alta de cuenta con `name` igual a `"Nombre\u0000de prueba"` o renombrado con `observedName` así codificado | 422 `DATOS_INVALIDOS` al alcanzar el control semántico. La entrada inválida no interviene en la comparación ni se registra. |
| `GET /support/tickets?subject=red%00local` | 422 `DATOS_INVALIDOS` con permiso. `%00` se decodifica a U+0000. Una secuencia porcentual truncada da 400 en la etapa de formato. |
| Alta de cuenta con `{"identifier":"DemoUser","name":"Cuenta sintética","role":"USER","password":"Ejemplo\u0000dePrueba-01"}`, acceso posterior con esa contraseña o uso de la misma secuencia como contraseña nueva válida y distinta | U+0000 es admisible en la contraseña. El acceso posterior verifica la secuencia completa. Cambio y restablecimiento confirman las revocaciones previstas. |

JSON Schema expresa la exclusión de U+0000 en los campos ordinarios y en el filtro ya decodificado, y admite el carácter en las cadenas de contraseña. El servidor aplica el recorte, la validación de escalares y de espacios en contraseñas, las longitudes tras recortar, el plegado y las reglas de negocio. La validación del esquema describe entradas admisibles. El orden de autenticación, permisos y errores HTTP se aplica en la entrada, en particular para el 401 genérico de acceso.

## Respuestas perdidas y cambio de sesión

- Las lecturas se pueden repetir. Una mutación con fallo de comunicación, respuesta incompleta o 500 de confirmación incierta se presenta como pendiente de verificar. El alta ofrece consultar el listado. Comentarios, reclasificación y cierre ofrecen consultar el detalle o el panel administrativo correspondiente antes de decidir otra acción. Un 409 confirmado pide renovar la observación. Cada reintento de mutación es explícito.
- Los intercambios que pueden escribir cookies pasan por el coordinador entre pestañas, incluidos `GET /csrf` y las operaciones administrativas susceptibles de revocar la sesión propia. Un intercambio que pueda cambiar la identidad suspende los envíos protegidos ordinarios y la aplicación de sus respuestas. El cliente relee la marca y la generación inmediatamente antes de aceptar cualquier resultado, incluso un 200. La vista solo muestra datos de la generación de su perfil verificado. El coordinador solo permite los pasos del intercambio pendiente o de su recuperación mientras persista la marca. Un 204 confirma la salida y un 401 acredita la invalidez de la sesión presentada. [Coordinación de sesión](02-arquitectura.md#coordinación-de-sesión-entre-pestañas)
- Cambio propio, autodesactivación y autorrestablecimiento confirmados retiran `HDSESSION` y devuelven `204` de confirmación mínima. Ante un resultado incierto, la comprobación separada `GET /me` del coordinador acredita vigencia o invalidez de la cookie presentada. El cliente mantiene suspendida la actividad hasta reconciliar el intercambio y el usuario comprueba el resultado de negocio por su vía autorizada. Solo `POST /session` emite una nueva credencial de sesión.
- Se evaluaron claves de idempotencia persistentes y reenvío explícito tras consulta. Se adopta la consulta de confirmación, que cubre CU-02 y §8.1 con la complejidad de las operaciones previstas. Una segunda creación o publicación solicitada por el actor puede crear otro recurso si el primer intento se confirmó. Un segundo cierre se decide con las precondiciones vigentes.
