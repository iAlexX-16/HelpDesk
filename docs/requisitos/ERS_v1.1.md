---
title: "Especificación de Requisitos Software"
subtitle: "HelpDesk · Sistema de gestión de incidencias · Versión 1.1"
date: "1 de diciembre de 2026"
lang: es-ES
---

**Versión:** 1.1 · **Fecha:** 01/12/2026  
**Estado:** Propuesta pendiente de revisión y aprobación formal.

## 0. Control documental

| Versión | Descripción                        | Estado                             |
| ------- | ---------------------------------- | ---------------------------------- |
| 1.0 | [Especificación inicial de HelpDesk](ERS_v1.0.md) | Aprobada y congelada el 30/11/2026 |
| 1.1 | [SC-01 y SC-02](control-de-cambios.md), revisión del método de usabilidad y del dominio textual | Pendiente de revisión y aprobación formal |

**Convenciones.** Las siglas se definen en el glosario (§10). Incidencia y ticket son equivalentes. La versión 1.0 conserva su condición de línea base aprobada. La entrada en vigor de esta revisión y cualquier modificación posterior requieren aprobación documentada.

**Atributos de los requisitos.** Cada RF y RNF tiene identificador estable, nombre, enunciado obligatorio y estado consignado en el control documental. Su origen y justificación figuran en §9.2.1; los criterios y métodos de verificación, en §9.2. Los subrequisitos desarrollan obligaciones del requisito padre. Son vinculantes los enunciados normativos, sus condiciones, prohibiciones y referencias; los párrafos de contexto son descriptivos. La prioridad de una incidencia no indica la importancia de un requisito.

## 1. Propósito y alcance

HelpDesk es una aplicación web para registrar, consultar, atender y cerrar incidencias de soporte técnico. Facilita la comunicación entre solicitantes y técnicos y conserva la conversación y la solución definitiva. Incluye autenticación, administración de cuentas y categorías, clasificación, búsqueda y seguimiento de incidencias, asunción y liberación de responsabilidad, cierre, paneles de resumen, seguridad, persistencia y calidad de uso.

### 1.1. Límites y supuestos

El sistema se limita a una organización y a una demostración académica local con datos sintéticos. Existe una cola común de soporte. La prioridad clasifica la urgencia sin establecer compromisos temporales. La comunicación se realiza mediante comentarios públicos; el cierre es manual y exclusivo del responsable.

Quedan fuera del alcance los adjuntos, correo electrónico, notificaciones, autorregistro, integraciones externas, asignación automática o a terceros, cancelación, reapertura, validación formal de soluciones, cierre programado, informes avanzados, explotación en producción, disponibilidad contractual y recuperación ante desastres.

Se presupone un navegador de escritorio, servicio y almacenamiento disponibles, un reloj de servidor consistente y la inicialización de cuentas y categorías según RF-06 y RNF-12.

### 1.2. Referencia metodológica

Se toma como referencia ISO/IEC/IEEE 29148:2018 [1], con especial atención a la necesidad, claridad, singularidad, consistencia, viabilidad, verificabilidad y trazabilidad de los requisitos. Su aplicación se adapta al alcance académico del proyecto, sin declarar conformidad normativa formal ni acreditar todos los procesos de la norma.

## 2. Contexto, actores y restricciones

### 2.1. Perspectiva del producto

HelpDesk es una aplicación autónoma, sin integración obligatoria con otros sistemas de negocio. Dispone de interfaz web y API REST interna. El servidor aplica la autorización y las reglas de negocio; el almacenamiento conserva los cambios confirmados. Los actores y el navegador forman parte del contexto de uso; el servicio y su persistencia pertenecen al producto. El SAD concretará componentes, contratos y estructuras físicas.

**Figura 1. Contexto funcional de HelpDesk**

```mermaid
flowchart LR
    U["USER · Solicitante"] <-->|"Registro, consulta y comentarios"| H["HelpDesk · Gestión de incidencias"]
    A["AGENT · Soporte"] <-->|"Cola, clasificación, atención y cierre"| H
    D["ADMIN · Administración"] <-->|"Cuentas y categorías"| H
```

La Figura 1 delimita el contexto funcional, no la arquitectura física.

### 2.2. Funciones principales y características de los usuarios

Las funciones se agrupan por identidad y administración (§4.1), solicitante (§4.2), soporte (§4.3) y operaciones transversales (§4.4).

**Tabla 1. Actores**

| Actor / rol    | Responsabilidad                                                                                                                             | Perfil de uso previsto                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| ACT-01 / USER  | Registra y consulta incidencias propias, selecciona categoría y prioridad y se comunica con soporte.                                        | Personal de la organización con manejo básico del navegador; no necesita conocimientos especializados de soporte. |
| ACT-02 / AGENT | Consulta la cola común, busca, filtra, reclasifica categorías, asume y libera tickets, comenta y cierra aquellos de los que es responsable. | Personal de soporte con conocimientos técnicos para diagnosticar incidencias y comunicar soluciones.              |
| ACT-03 / ADMIN | Administra cuentas y categorías; no consulta incidencias ni sus recuentos.                                                                  | Personal autorizado familiarizado con la gestión de cuentas y el catálogo del servicio.                           |

Cada cuenta tiene un único rol, que no puede modificarse. Los tres actores pueden iniciar y cerrar sesión, consultar su perfil y panel inicial y cambiar su contraseña. Los perfiles de uso sirven para orientar la usabilidad; no establecen requisitos de titulación o capacitación para el acceso.

### 2.3. Restricciones tecnológicas

Se establecen las siguientes restricciones tecnológicas:

- **Backend:** Java 21, Spring Boot 3, Spring Security, API REST, JPA, RBAC y OpenAPI/Swagger.
- **Persistencia:** PostgreSQL 18, tanto para los datos de negocio como para las sesiones de servidor.
- **Frontend:** React, TypeScript, Vite, Tailwind CSS y shadcn/ui.

El SAD concretará las versiones menores, dependencias, mecanismo de persistencia de sesiones, configuración y capas. No se prescribe un componente concreto de persistencia de sesiones, siempre que se satisfagan RF-03 y RNF-02.

### 2.4. Herramientas de verificación

Se utilizarán JUnit 5, Mockito, JaCoCo y Spring Boot Test como apoyo a las pruebas unitarias, de integración y de cobertura. Su configuración se definirá en el plan de pruebas.

## 3. Autorización y datos

### 3.1. Modelo de autorización

La autorización se establece a partir de la sesión vigente, el estado activo de la cuenta y su rol. Según la operación, también se comprueban la propiedad, la responsabilidad y el estado de la incidencia. Se aplica una política de denegación por defecto y los controles de la interfaz no sustituyen a los del servidor. El inicio de sesión no requiere una sesión previa; tanto el acceso como la salida están sujetos a la protección frente a peticiones inducidas por terceros (RNF-02).

**Tabla 2. Permisos efectivos**

En la Tabla 2, P identifica al propietario con rol USER; T, a un AGENT activo; y A, a un AGENT activo responsable del ticket. Salvo para el acceso inicial, se requiere una sesión válida. Se consideran abiertos los estados NEW e IN_PROGRESS. La distinción entre autorización y precondiciones de negocio se establece en §8.1.

| Operación / referencia                                  | USER | AGENT | ADMIN | Condición                                       |
| ------------------------------------------------------- | ---- | ----- | ----- | ----------------------------------------------- |
| Inicio de sesión (RF-01)                                | Sí   | Sí    | Sí    | Credenciales válidas; RNF-01                    |
| Salida y mantenimiento de sesión (RF-02, RF-03)         | Sí   | Sí    | Sí    | Sesión propia                                   |
| Perfil y cambio de contraseña (RF-05, RF-21)            | Sí   | Sí    | Sí    | Perfil propio; contraseña actual para el cambio |
| Crear ticket (RF-09)                                    | Sí   | No    | No    | Categoría activa y prioridad obligatoria        |
| Listar y consultar detalle (RF-10, RF-11, RF-13, RF-14) | P    | T     | No    | Todos los estados                               |
| Buscar y filtrar cola (RF-15)                           | No   | T     | No    | Todos los estados                               |
| Comentario público (RF-12, RF-18)                       | P    | T     | No    | Estados abiertos                                |
| Cambiar categoría (RF-16)                               | No   | T     | No    | Estados abiertos                                |
| Modificar prioridad (RF-16)                             | No   | No    | No    | Inmutable tras el alta                          |
| Asumir (RF-17)                                          | No   | T     | No    | NEW o IN_PROGRESS, sin responsable              |
| Liberar (RF-17)                                         | No   | A     | No    | IN_PROGRESS                                     |
| Resolver y cerrar (RF-19)                               | No   | A     | No    | IN_PROGRESS; solución definitiva                |
| Consultar y administrar cuentas (RF-06, RF-07)          | No   | No    | Sí    | Protección del último ADMIN activo              |
| Consultar categorías (RF-08)                            | Sí   | Sí    | Sí    | USER/AGENT: activas; ADMIN: todas               |
| Administrar categorías (RF-08)                          | No   | No    | Sí    | Protección de la última activa                  |
| Panel inicial (RF-22)                                   | Sí   | Sí    | Sí    | Recuentos autorizados                           |

Las consultas de soporte, la clasificación y la publicación de comentarios por AGENT no requieren que el actor sea responsable de la incidencia. Por el contrario, la asunción, la liberación y el cierre están sujetos a las condiciones de RF-17 y RF-19. No se permite asumir en nombre de terceros, retirar asignaciones ajenas ni modificar el rol de una cuenta. La liberación derivada de una desactivación administrativa es un efecto de RF-07 y RN-05, no una operación de asignación disponible para ADMIN.

### 3.2. Visibilidad

El solicitante (USER) puede consultar exclusivamente sus propias incidencias. El detalle público comprende el ID, asunto, descripción, categoría (con su nombre vigente), prioridad, estado, fechas de creación, primer inicio de atención y cierre cuando existan, conversación y solución definitiva en CLOSED. Los campos del listado se establecen en RF-10.

Cada comentario muestra el texto, el instante y su autor mediante la denominación «Solicitante» o «Soporte». La solución definitiva se atribuye a «Soporte». No se exponen nombres, identificadores ni alias individuales de técnicos, asignaciones o metadatos que permitan deducirlos. Los técnicos deben evitar la inclusión de información reservada en el texto público; no se exige su detección automática.

El personal de soporte (AGENT) puede consultar todas las incidencias, incluida la conversación completa con los ID y nombres reales de sus autores, el responsable actual o final y la solución definitiva con autor y fecha. ADMIN no tiene acceso a las incidencias. Los nombres de cuentas y categorías se presentan con su valor vigente, sin modificar los registros de negocio.

Las restricciones de visibilidad se aplican tanto en la interfaz como en la API, incluidas las respuestas de operaciones, búsquedas, errores y recuentos. Los registros operativos no son accesibles desde los roles de aplicación (apartado 8.2).

### 3.3. Diccionario lógico

**Tabla 3. Entidades y atributos (sin diseño físico)**

| Entidad / atributo            | Dominio y restricciones                                                                                                                                                                      |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Usuario: ID                   | Único, estable, no reutilizable.                                                                                                                                                             |
| Usuario: identificador        | 3–64 puntos de código Unicode; único sin distinguir mayúsculas.                                                                                                                              |
| Usuario: nombre               | 1–120 puntos de código.                                                                                                                                                                      |
| Usuario: rol / activo         | USER, AGENT o ADMIN; rol inmutable; activo/inactivo.                                                                                                                                         |
| Usuario: credencial           | Contraseña de 15–128 puntos de código; derivación con sal según RNF-01.                                                                                                                      |
| Sesión de servidor            | Identificador opaco e impredecible, cuenta, instante de creación y vigencia; revocable. Persistente; sin caducidad temporal autónoma. Identificador secreto no expuesto en datos de negocio. |
| Limitación de acceso          | Identificador sometido a la comparación de §3.3, fallos recientes y fin de bloqueo según RNF-01.                                                                                             |
| Categoría: ID, nombre, activo | ID estable no reutilizable; nombre de 1–120 puntos de código, único sin distinguir mayúsculas; activo/inactivo.                                                                              |
| Ticket: ID / solicitante      | ID único no reutilizable; referencia a cuenta creadora inmutable.                                                                                                                            |
| Ticket: asunto / descripción  | 10–120 / 20–5.000 puntos de código; inmutables tras el alta.                                                                                                                                 |
| Ticket: categoría / prioridad | Categoría activa al seleccionarla; prioridad obligatoria BAJA, NORMAL, ALTA o CRÍTICA, inmutable.                                                                                            |
| Ticket: estado / responsable  | NEW, IN_PROGRESS o CLOSED; cero o un AGENT responsable; invariantes RN-03 y RN-05.                                                                                                           |
| Ticket: fechas                | Creación obligatoria; primer inicio de atención al asumir desde NEW; cierre solo en CLOSED. Las tres fechas son inmutables una vez fijadas. UTC, milisegundos.                               |
| Ticket: solución definitiva   | Texto de 10–2.000 puntos de código, autor y fecha; obligatoria e inmutable en CLOSED, ausente en abiertos. Autor = responsable final; fecha = cierre.                                        |
| Comentario                    | ID estable, ticket, autor, texto de 1–2.000 puntos de código e instante. Inmutable.                                                                                                          |
| Registro operativo            | Instante, tipo, actor si se conoce, resultado y correlación no secreta; entidad administrativa afectada y valores anteriores/nuevos no secretos cuando proceda. Retención §8.2.              |

Antes de validar los textos, se deberán eliminar los espacios Unicode externos, salvo en las contraseñas. Los textos obligatorios no pueden quedar vacíos. Las longitudes se expresan en puntos de código Unicode. Los identificadores de cuenta y los nombres de categorías se comparan sin distinguir mayúsculas y sin normalizar equivalencias canónicas; la autenticación y la limitación de fallos emplean la misma comparación de identificadores.

Los campos textuales, a excepción de las contraseñas, no admitirán el carácter Unicode U+0000. El servidor deberá rechazar el valor antes de usarlo para comparar, buscar o persistir. El carácter no se eliminará ni sustituirá. Se aplicarán el código de respuesta y la precedencia de §8.1.

Las contraseñas admiten Unicode y espacios. U+0000 forma parte de su secuencia exacta. No se recortan, truncan ni normalizan, ni se imponen reglas de composición; se rechazan aquellas formadas exclusivamente por espacios.

El catálogo inicial activo está compuesto por Software, Hardware, Accesos y Otros. Los ID no se reutilizan y no se permite el borrado físico de cuentas, categorías, incidencias ni comentarios desde la aplicación. Corresponde al servidor establecer las fechas, propietarios, responsables y autores.

## 4. Requisitos funcionales

Los requisitos se agrupan por ámbito funcional y se complementan con los permisos, dominios y reglas de negocio de §3 y §5.

### 4.1. Identidad y administración

**RF-01 · Inicio de sesión.** El sistema deberá establecer una nueva sesión de servidor con credenciales válidas de una cuenta activa y no bloqueada, entregar su identificador mediante cookie protegida y mostrar la vista del rol. En otro caso, rechazará el acceso de forma genérica sin crear sesión (RNF-01). No reutilizará identificadores previos para la nueva sesión autenticada.

**RF-02 · Cierre de sesión.** El sistema deberá revocar la sesión propia en el servidor y retirar su cookie, sin invalidar las demás sesiones. Una sesión revocada no permite nuevos accesos. Si se confirma su invalidez, se volverá a la pantalla de acceso y se descartará el estado autenticado. Ante un fallo de comunicación, se informará sin confirmar la revocación y se permitirá reintentar la salida sin reanudar la actividad protegida.

**RF-03 · Mantenimiento de sesión.** El sistema deberá mantener sesiones persistentes, sin caducidad temporal autónoma ni por inactividad, hasta la salida o revocación. Con cookie válida y cuenta activa, permitirá continuar tras recargar, reabrir el navegador o reiniciar ordinariamente el servidor y el almacenamiento. Admitirá sesiones simultáneas independientes de una cuenta.

La desactivación, el cambio y el restablecimiento de contraseña revocan todas las sesiones (RF-07 y RF-21); reactivar no las rehabilita. Perder la cookie exige autenticarse de nuevo, sin revocar por sí mismo el registro de sesión en servidor. El bloqueo de nuevos accesos no invalida sesiones previas. Se aplican RNF-02 y §8.2.

**RF-04 · Autorización.** El sistema deberá aplicar los controles de §3 en el servidor antes de cada consulta protegida y al confirmar cada mutación. No deberá devolver datos ni realizar operaciones fuera del ámbito autorizado.

**RF-05 · Perfil.** El sistema deberá permitir que cada actor consulte su identificador, nombre y rol, sin exponer secretos.

**RF-06 · Alta de usuarios.** El sistema deberá permitir que ADMIN cree cuentas activas con identificador único, nombre, rol y contraseña inicial válidos. En una base de datos vacía, deberá inicializar un ADMIN activo y el catálogo inicial, mediante credenciales externas al repositorio. La repetición del arranque no deberá modificar datos existentes. Se prohíbe el alta pública. Para utilizar otro rol se deberá crear una cuenta con un identificador distinto, sin transferir propiedad, asignaciones ni sesiones.

**RF-07 · Mantenimiento de cuentas.** El sistema deberá permitir que ADMIN consulte las cuentas activas e inactivas (ID, identificador, nombre, rol y estado), modifique su nombre, las desactive o reactive y restablezca su contraseña. Al desactivar una cuenta se revocarán todas sus sesiones y, si corresponde a un AGENT, se liberarán sus tickets abiertos. El restablecimiento de contraseña revocará las sesiones, pero conservará las asignaciones de las cuentas activas. La reactivación no recuperará sesiones ni asignaciones retiradas.

Se deberá impedir la desactivación del último ADMIN activo, incluida su autodesactivación. No se permitirá modificar el identificador ni el rol de una cuenta, incluso si se solicita el mismo valor, ni eliminar cuentas. Se aplicarán RN-05 y el apartado 8.2.

**RF-08 · Categorías.** El sistema deberá permitir que ADMIN consulte todas las categorías (ID, nombre y estado), cree categorías activas, las renombre, desactive o reactive. USER y AGENT podrán consultar el ID y el nombre de las categorías activas para seleccionarlas. Se deberán rechazar los nombres duplicados, incluso si la categoría existente está inactiva, el borrado físico y la desactivación de la última categoría activa. Se conservarán el ID y las referencias existentes.

### 4.2. Operaciones del solicitante

**RF-09 · Registro de incidencia.** El sistema deberá permitir que USER registre una incidencia indicando asunto, descripción, categoría activa y prioridad válida. La prioridad se seleccionará expresamente, sin valor predeterminado. El servidor establecerá el ID, el propietario, la fecha de creación y el estado NEW, sin responsable, fecha de atención ni solución. Se rechazarán los datos inválidos y los valores de control impuestos por el cliente, incluidos propietario, estado, fechas y responsable. El alta se confirmará atómicamente.

**RF-10 · Listado propio.** El sistema deberá permitir que USER consulte un listado exclusivo de sus incidencias con ID, asunto, estado, prioridad y fecha de creación. El orden será descendente por creación y, en caso de empate, ascendente por ID canónico textual. Si no existen incidencias propias, se devolverá una lista vacía.

**RF-11 · Detalle propio.** El sistema deberá permitir que USER consulte únicamente el detalle de sus incidencias, con los campos públicos definidos en §3.2, incluidos los comentarios y la solución definitiva cuando exista.

**RF-12 · Comentario del solicitante.** El sistema deberá permitir que USER publique comentarios en sus incidencias abiertas, antes o durante la atención. A través de ellos podrá aportar información y manifestar conformidad o disconformidad con las propuestas de solución. Se conservarán el autor, el texto y el instante de cada comentario, sin posibilidad de edición ni borrado. La publicación no modificará el estado ni la asignación.

### 4.3. Operaciones de soporte

**RF-13 · Cola común.** El sistema deberá permitir que AGENT consulte un listado de todas las incidencias, asignadas o no, en cualquier estado. Se mostrarán el ID, asunto, estado, categoría, prioridad, responsable (ID y nombre, si existe) y fecha de creación. Se aplicará el orden definido en RF-15.

**RF-14 · Detalle de soporte.** El sistema deberá permitir que AGENT consulte el detalle de cualquier incidencia según §3.2, incluida la conversación con sus autores, el responsable, las fechas y la solución definitiva, si existe.

**RF-15 · Búsqueda y filtros.** El sistema deberá permitir filtrar la cola por estado, prioridad y asignación (todos, sin asignar, propios o de un responsable concreto de un ticket visible, aunque esté inactivo). Los filtros se combinarán mediante AND. La búsqueda podrá realizarse por ID exacto o por subcadena del asunto, sin distinguir mayúsculas en este último, junto con los filtros. Se facilitará la selección de responsables existentes en incidencias visibles, sin exponer otros datos de cuenta.

Los resultados se ordenarán por fecha de creación descendente y, en caso de empate, por ID canónico textual ascendente. Sin coincidencias, se devolverá una lista vacía.

**RF-16 · Clasificación.** El sistema deberá permitir que AGENT cambie la categoría de una incidencia abierta a otra categoría activa, sin modificar el estado, el responsable ni la prioridad. Ningún rol podrá modificar la prioridad después del alta, incluso si solicita el mismo valor. Mantener la categoría actual, aunque esté inactiva, constituye una operación sin efecto según §8.2; no permite seleccionar una categoría inactiva para otra incidencia.

**RF-17 · Asunción y liberación.** El sistema deberá gestionar la responsabilidad de las incidencias de acuerdo con las obligaciones siguientes:

- **RF-17.1.** El sistema deberá permitir que AGENT asuma para sí una incidencia abierta sin responsable. Si se encuentra en NEW, se asignará al agente, se fijará el primer inicio de atención y se pasará a IN_PROGRESS atómicamente. Si se encuentra en IN_PROGRESS, se conservarán el estado y la fecha de inicio.
- **RF-17.2.** El sistema deberá permitir únicamente al responsable liberar su incidencia IN_PROGRESS. Se retirará la asignación y se conservarán el estado, las fechas y la conversación.
- **RF-17.3.** El sistema deberá rechazar las asignaciones a terceros, las sustituciones directas y las asunciones de incidencias ya asignadas, incluso si el responsable es el propio actor. La responsabilidad se revalidará al confirmar la operación (apartado 8.2).

**RF-18 · Comunicación de soporte.** El sistema deberá permitir que AGENT publique comentarios en incidencias abiertas, aunque no sea responsable de ellas. Solicitar información o proponer soluciones no modifica el estado. Se conservarán el texto, el autor y el instante, sin edición ni borrado, conforme a la visibilidad establecida en §3.2.

**RF-19 · Resolución y cierre.** El sistema deberá efectuar la resolución y el cierre de la incidencia en una sola operación, conforme a las obligaciones siguientes:

- **RF-19.1.** El sistema deberá permitir el cierre únicamente al AGENT responsable habilitado de una incidencia IN_PROGRESS. Se exigirá una solución definitiva válida que documente el resultado de la atención.
- **RF-19.2.** El sistema deberá conservar el estado y la asignación al publicar propuestas de solución o respuestas mediante comentarios, conforme a RF-12 y RF-18. Corresponde al responsable decidir cuándo procede el cierre. Si el solicitante manifiesta que el problema persiste, se continuará la atención hasta que el responsable considere concluido el tratamiento. No se requiere interpretar automáticamente el texto ni comprobar una aceptación formal. Si el solicitante deja de responder, el responsable podrá cerrar según su criterio, documentando el resultado sin atribuirle una conformidad no expresada.
- **RF-19.3.** El sistema deberá confirmar la solución, el autor, la fecha y el estado CLOSED en una sola operación, conservando el responsable final y la conversación.
- **RF-19.4.** El sistema deberá impedir el cierre sin responsable, por otro técnico o duplicado, así como la reapertura y cualquier modificación posterior de la incidencia o sus mensajes, sin perjuicio de la presentación de los nombres vigentes de las referencias externas (RN-06). Si el problema persiste tras el cierre, el solicitante podrá registrar otra incidencia.

### 4.4. Funciones transversales

**RF-20 · Conservación de la información.** El sistema deberá conservar, tras un reinicio ordinario, los datos confirmados y las referencias de cuentas, categorías, incidencias, comentarios, solución definitiva, fechas, sesiones vigentes y registros operativos no vencidos. Se conservarán los bloqueos todavía vigentes, sin recuperar los expirados, las sesiones revocadas ni las asignaciones retiradas. La conversación y la solución constituyen el historial funcional; no se exige un registro separado de cada cambio de asignación o categoría. Se aplicarán el apartado 8.2 y RNF-06.

**RF-21 · Cambio de contraseña propio.** El sistema deberá permitir que todos los roles cambien su contraseña desde el perfil, previa verificación de la contraseña actual y validación de una nueva contraseña distinta de la vigente. La interfaz exigirá confirmar la nueva contraseña antes de enviarla. La nueva derivación y la revocación de todas las sesiones propias, incluida la actual, se confirmarán atómicamente; será necesario acceder de nuevo.

La comprobación de la contraseña actual estará sujeta a RNF-01. Si es incorrecta, se devolverá un error genérico 422; si ya existe un bloqueo, se devolverá 403. El quinto fallo activa el bloqueo y devuelve 422. Los errores no revocarán sesiones ni modificarán la credencial. No se registrarán secretos.

**RF-22 · Panel inicial.** El sistema deberá mostrar los recuentos correspondientes al rol, actualizados al acceder y al volver al panel:

- USER: total de incidencias propias y recuento por estado.
- AGENT: total de incidencias, recuento por estado, incidencias abiertas sin asignar y abiertas asignadas al propio agente.
- ADMIN: cuentas activas e inactivas, cuentas por rol (incluidas las activas e inactivas) y categorías activas e inactivas.

Se deberán mostrar explícitamente los valores cero y facilitar el acceso a los listados autorizados. Los recuentos adicionales de soporte pueden solaparse con los de estado. No se proporcionarán recuentos de incidencias a ADMIN.

**RF-23 · Validación e integridad de operaciones.** El sistema deberá validar en el servidor los dominios de §3.3, la autorización, las precondiciones y las reglas de negocio. Las operaciones se confirmarán atómicamente y se gestionará la concurrencia, rechazando las operaciones incompatibles con el estado actualizado de acuerdo con §8.1 y 8.2. No se efectuarán cambios parciales ni se ampliará el significado de una acción solicitada. Se registrarán los hechos operativos establecidos en §8.2.

## 5. Reglas de negocio

Las reglas de negocio establecen las condiciones invariantes de las operaciones.

### 5.1. Invariantes

**RN-01.** Cada cuenta tiene un único rol inmutable. ADMIN no puede consultar incidencias. El ejercicio de otro rol requiere una cuenta nueva; la identidad y las referencias de la anterior permanecen independientes.

**RN-02.** El USER que registra una incidencia es su propietario permanente. Una cuenta inactiva no puede operar, pero conserva sus incidencias y referencias. El servidor establece el propietario y los autores.

**RN-03.** En NEW no existen responsable, fecha de inicio de atención, solución definitiva ni fecha de cierre. IN_PROGRESS requiere el primer inicio de atención y admite la presencia o ausencia de responsable, pero no solución definitiva ni cierre. CLOSED conserva el primer inicio de atención y requiere solución definitiva, autor, responsable final y fecha de cierre; es terminal. El autor de la solución coincide con el responsable final y su fecha con la del cierre (apartado 3.3). Se consideran abiertos NEW e IN_PROGRESS.

**RN-04.** Al registrar una incidencia o cambiar su categoría, la categoría seleccionada debe estar activa. Su desactivación no altera las incidencias existentes, que muestran el nombre vigente de la categoría. Debe mantenerse al menos una categoría activa. La prioridad se selecciona en el alta y permanece inmutable.

**RN-05.** Una incidencia tiene como máximo un responsable. La responsabilidad solo puede adquirirse mediante la asunción propia de un AGENT activo sobre un ticket abierto sin responsable. Al desactivar al responsable, se liberan atómicamente sus incidencias abiertas sin modificar el estado ni las fechas; se conservan las referencias finales de CLOSED. La reactivación no restaura asignaciones. Cambiar o restablecer la contraseña no retira la responsabilidad si la cuenta permanece activa.

**RN-06.** Los comentarios públicos son inmutables y solo pueden publicarse en incidencias abiertas. Las propuestas de solución y las manifestaciones de conformidad o disconformidad se expresan mediante comentarios. El responsable registra la solución definitiva al cerrar; no se exige confirmación del solicitante ni se presume su aceptación. CLOSED no admite mutaciones, salvo los cambios de presentación de nombres de referencias externas.

**RN-07.** Los instantes se establecen en el servidor en UTC, con precisión de milisegundos, al confirmar la operación y una vez comprobadas las precondiciones. Los efectos de una misma operación comparten instante. Se conserva el orden causal entre creación, primer inicio de atención y cierre, aunque los instantes coincidan. Las fechas y horas se muestran con zona UTC. Los comentarios se ordenan por instante ascendente y, en caso de empate, por ID canónico textual ascendente.

**RN-08.** Las sesiones son independientes, persistentes y revocables. La desactivación y los cambios de contraseña invalidan todas las sesiones de la cuenta, sin rehabilitarlas posteriormente. Al confirmar una operación protegida se requiere cuenta activa y sesión vigente. Debe existir al menos un ADMIN activo.

### 5.2. Operaciones y transiciones

**Tabla 4. Operaciones del ticket**

| Operación / actor                   | Origen y condición                                            | Resultado                                                                  |
| ----------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Crear / USER                        | Datos válidos                                                 | NEW; sin responsable; fija creación.                                       |
| Clasificar / AGENT                  | Abierto; otra categoría activa o categoría actual sin cambios | Actualiza la categoría si cambia; conserva estado, asignación y prioridad. |
| Comentar / USER propietario o AGENT | Abierto                                                       | Añade un comentario; conserva estado, asignación y demás datos del ticket. |
| Asumir / AGENT                      | NEW sin responsable                                           | IN_PROGRESS, responsable = actor; fija primer inicio de atención.          |
| Asumir / AGENT                      | IN_PROGRESS sin responsable                                   | IN_PROGRESS; responsable = actor; conserva inicio.                         |
| Liberar / responsable               | IN_PROGRESS propio                                            | IN_PROGRESS sin responsable.                                               |
| Liberación administrativa           | Desactivación de AGENT responsable de un ticket IN_PROGRESS   | IN_PROGRESS sin responsable; conserva fechas.                              |
| Resolver y cerrar / responsable     | IN_PROGRESS propio; solución válida                           | CLOSED; fija solución, autor y cierre; conserva responsable final.         |

No se retorna a NEW desde IN_PROGRESS. Una incidencia IN_PROGRESS sin responsable está pendiente de nueva asunción. CLOSED es terminal.

**Figura 2. Ciclo de vida de una incidencia**

```mermaid
stateDiagram-v2
    [*] --> NEW: Crear
    NEW --> NEW: Comentar o clasificar
    NEW --> IN_PROGRESS: Asumir
    IN_PROGRESS --> IN_PROGRESS: Comentar, clasificar, liberar, asumir si libre o desactivar responsable
    IN_PROGRESS --> CLOSED: Resolver y cerrar
```

Los bucles representan operaciones sin cambio de estado; sus condiciones figuran en la Tabla 4. La consulta y los cambios de presentación de RN-06 no son transiciones.

## 6. Casos de uso

Los casos de uso describen las interacciones principales sin prescribir el diseño de la interfaz. Todos los CU protegidos requieren sesión vigente y autorización; los rechazos se rigen por §8.1.

**CU-01 · Iniciar, mantener y cerrar sesión.**

- **Actores:** USER, AGENT y ADMIN; el acceso inicial no requiere sesión previa.
- **Flujo y resultado:** el actor presenta sus credenciales. Si son válidas, se establece la sesión y se muestra la vista del rol; la sesión se mantiene según RF-03 y se revoca al salir.
- **Alternativas:** se rechaza el acceso inválido y se solicita nueva autenticación si la sesión pierde vigencia. Ante un fallo de comunicación al salir, se informa sin confirmar la revocación (RF-02).
- **Requisitos:** RF-01, RF-02, RF-03, RF-04.

**CU-02 · Registrar incidencia.**

- **Actor:** USER.
- **Flujo y resultado:** el solicitante selecciona una categoría activa y una prioridad, introduce asunto y descripción y confirma. Si los datos son válidos, se registra el ticket en NEW y aparece en su listado y en la cola común.
- **Alternativas:** se rechazan datos inválidos; si se pierde la respuesta, se facilita consultar el listado antes de repetir el alta.
- **Requisitos:** RF-08, RF-09, RF-10, RF-13, RF-23.

**CU-03 · Consultar y comentar ticket propio.**

- **Actor:** USER propietario para detalle y comentarios.
- **Flujo y resultado:** consulta su listado y detalle, publica comentarios en abiertos y consulta la solución en CLOSED. Un comentario válido se conserva sin alterar el estado ni la asignación.
- **Alternativas:** listado vacío, rechazo del acceso ajeno o de modificaciones de incidencias cerradas.
- **Requisitos:** RF-10, RF-11, RF-12, RF-19.4.

**CU-04 · Administrar cuentas.**

- **Actor:** ADMIN.
- **Flujo y resultado:** consulta y crea cuentas, cambia su nombre o estado o restablece su contraseña. Para otro rol crea una cuenta independiente. Se confirman los cambios autorizados, con las revocaciones y liberaciones previstas en RF-06 y RF-07.
- **Alternativas:** se rechazan datos inválidos, duplicados, cambios prohibidos y la retirada del último ADMIN activo. Si se revoca la sesión propia, se solicita nuevo acceso.
- **Requisitos:** RF-03, RF-06, RF-07, RF-23.

**CU-05 · Administrar categorías.**

- **Actor:** ADMIN.
- **Flujo y resultado:** consulta, crea, renombra, desactiva o reactiva categorías; se conserva el cambio confirmado y las referencias existentes.
- **Alternativas:** se rechazan duplicados, operaciones inválidas y la desactivación de la última categoría activa.
- **Requisitos:** RF-08, RF-23.

**CU-06 · Localizar, clasificar y asumir o liberar.**

- **Actor:** AGENT.
- **Flujo y resultado:** consulta la cola, busca, filtra y accede al detalle. Puede reclasificar una incidencia abierta, asumir una sin responsable o liberar una propia en IN_PROGRESS según RF-16 y RF-17. La asunción desde NEW inicia la atención.
- **Alternativas:** consulta sin resultados o rechazo de mutaciones incompatibles con sus precondiciones.
- **Requisitos:** RF-13, RF-14, RF-15, RF-16, RF-17, RF-23.

**CU-07 · Atender incidencia.**

- **Actores:** AGENT y USER mediante CU-03; la publicación exige incidencia abierta.
- **Flujo y resultado:** el agente consulta el detalle y solicita información o propone soluciones mediante comentarios públicos. El solicitante responde mediante CU-03. Si el problema persiste, continúa la atención según RF-19.2. Se conserva la conversación sin cambiar el estado ni la asignación por comentar.
- **Alternativas:** se rechaza la publicación no autorizada o incompatible con el estado. No se exige interpretar automáticamente los comentarios.
- **Requisitos:** RF-12, RF-14, RF-18, RF-19.2.

**CU-08 · Resolver y cerrar incidencia.**

- **Actor:** AGENT responsable; incidencia propia IN_PROGRESS.
- **Flujo y resultado:** cuando considera concluida la atención, registra una solución definitiva válida. Se confirman solución, autor, fecha y CLOSED atómicamente, conservando responsable final y conversación. No existe cierre posterior.
- **Alternativas:** se rechazan solicitudes incompatibles con responsabilidad, estado, sesión o validez de la solución. No se exige confirmación formal del solicitante.
- **Requisitos:** RF-19, RF-20, RF-23.

**CU-09 · Consultar perfil y cambiar contraseña.**

- **Actores:** USER, AGENT y ADMIN.
- **Flujo y resultado:** consulta el perfil y, para cambiar la contraseña, acredita la actual e introduce y confirma otra válida y distinta. Se confirma el cambio, se revocan todas las sesiones propias y se solicita nuevo acceso.
- **Alternativas:** se rechazan comprobaciones o nuevas contraseñas inválidas según RF-21 y RNF-01, sin revocar sesiones por esos errores.
- **Requisitos:** RF-03, RF-05, RF-21.

**CU-10 · Consultar panel.**

- **Actores:** USER, AGENT y ADMIN.
- **Flujo y resultado:** consulta el panel de su rol y accede a listados autorizados. Al volver, se actualizan los recuentos, mostrando cero cuando no hay elementos y excluyendo datos no autorizados.
- **Requisitos:** RF-04, RF-22.

## 7. Requisitos no funcionales

Los atributos de calidad se complementan con las restricciones tecnológicas de §2.3 y se verifican según §9.

**RNF-01 · Seguridad de contraseñas.** El sistema deberá derivar las contraseñas mediante Argon2id con memoria ≥19 MiB, dos iteraciones, paralelismo 1 y sal aleatoria individual ≥16 bytes. No almacenará ni mostrará contraseñas en claro.

Bloqueará nuevos accesos durante 15 minutos desde el quinto fallo consecutivo del mismo identificador (según §3.3) en ventana móvil de 15 minutos. Durante el bloqueo rechazará accesos sin prolongarlo ni reiniciar el contador. Un éxito antes del umbral o la expiración limpia el contador. Se aplicará la misma política y respuesta genérica 401 a cuentas activas, inactivas e inexistentes.

La comprobación de contraseña actual (RF-21) comparte contador y bloqueo; una comprobación correcta limpia el contador antes de validar la nueva. Una nueva contraseña inválida no cuenta como fallo de credenciales. El bloqueo no revoca sesiones vigentes. Se aplican los códigos de RF-21 a la comprobación de contraseña actual.

**RNF-02 · Seguridad de sesiones.** El sistema deberá mantener sesiones en servidor con identificadores opacos, impredecibles y no reutilizables tras revocación. La cookie será persistente, HttpOnly, SameSite y Secure bajo HTTPS. Se exige HTTPS salvo desarrollo local en loopback. Se restringirán dominio y ruta al ámbito necesario.

Se protegerá frente a fijación de sesión, apropiación de identificadores y CSRF en las operaciones que modifican estado, incluidos acceso y salida. No se incluirán identificadores secretos en URL, registros ni cuerpos de respuestas de negocio. Se rechazarán identificadores desconocidos, alterados o revocados y sesiones de cuentas inactivas.

La vigencia y revocación se conservarán de forma duradera (por eliminación o marca durable) para impedir que un reinicio recupere accesos invalidados. Se aplica la política de RF-03, con persistencia de cookie dentro de los límites del navegador. La ausencia de caducidad autónoma no garantiza seguridad indefinida de una cookie sustraída. El SAD concretará configuración, protección CSRF, revocación, cookies y concurrencia.

**RNF-03 · Confidencialidad.** El sistema deberá impedir las lecturas y mutaciones no autorizadas, así como la exposición indebida de información a través de campos, filtros, respuestas o recuentos, según §3.

**RNF-04 · Errores y validación.** El sistema deberá aplicar el contrato de errores de §8.1, sin exponer secretos ni trazas internas.

**RNF-05 · Integridad.** El sistema deberá garantizar la atomicidad y el tratamiento de la concurrencia según §8.2, sin pérdidas ni cambios parciales.

**RNF-06 · Durabilidad.** El sistema deberá recuperar los datos confirmados de RF-20 tras un reinicio ordinario, incluidas las sesiones vigentes, los bloqueos activos y las referencias.

**RNF-07 · Trazabilidad.** El sistema deberá conservar la conversación, la solución definitiva y las fechas conforme a RF-20, así como los registros operativos durante 90 días según el apartado 8.2. No se exige un historial genérico de mutaciones del ticket.

**RNF-08 · Rendimiento.** El sistema deberá satisfacer, en cada ejecución del ensayo, un percentil 95 (p95) de tiempo de respuesta ≤2 s para las peticiones de listado, las de detalle y el conjunto de ambas.

El ensayo se realizará en un entorno local documentado: CPU y núcleos, RAM, sistema operativo, versiones de Java/JVM, aplicación, PostgreSQL, navegador, herramienta de carga y red. Se utilizarán 1.000 incidencias sintéticas y diez sesiones concurrentes (cuatro USER y seis AGENT), con los tres estados, las cuatro prioridades, incidencias con y sin responsable y comentarios. Se fijarán la distribución y la semilla. Se realizarán tres ejecuciones independientes con los mismos datos y entorno.

En cada ejecución se excluirán 30 peticiones de calentamiento por tipo. Se medirán al menos 200 peticiones de listado y 200 de detalle, repartidas entre las diez sesiones, con un 50 % de peticiones medidas de cada tipo y sin pausas artificiales. Se medirá desde el inicio del envío hasta la recepción completa de la respuesta. Cada p95 se calculará por rango más próximo (techo de 0,95 × n). Los fallos de conexión, tiempos agotados y respuestas HTTP no satisfactorias constituyen incumplimientos; no se admitirán errores inesperados. Se registrarán el entorno, la distribución, las muestras, los percentiles y los errores.

**RNF-09 · Usabilidad.** El sistema deberá permitir completar las tareas críticas que se enumeran a continuación. El desarrollador será el único evaluador, con apoyo del LLM, y utilizará exclusivamente datos sintéticos en un entorno local, aislado y reproducible. Simulará las interacciones de USER, AGENT y ADMIN mediante inspección manual de la interfaz y pruebas funcionales automatizadas de extremo a extremo (E2E):

- USER: registrar una incidencia, consultar y comentar, localizar una cerrada y consultar su solución.
- AGENT: localizar mediante filtros, cambiar categoría, asumir, responder y cerrar; liberar otra incidencia propia.
- ADMIN: crear una cuenta y crear/renombrar una categoría.
- Todos los roles: consultar el panel, cambiar la contraseña propia y acceder de nuevo.

Todos los recorridos críticos deberán poder completarse correctamente. Los controles deberán ser comprensibles y los mensajes de error deberán permitir identificar y corregir los problemas. Se registrarán los escenarios evaluados, resultados esperados y observados, incidencias detectadas y correcciones realizadas. La evidencia se limita a la inspección de la interfaz y al comportamiento observado en los escenarios simulados.

**RNF-10 · Accesibilidad básica.** El sistema deberá proporcionar controles con etiqueta o nombre programático, foco visible y orden coherente. Los recorridos críticos deberán poder completarse mediante teclado (Tab, Mayús+Tab, Intro/Espacio y flechas cuando proceda), sin trampas de teclado. Los errores se expresarán textualmente y se asociarán al campo correspondiente, sin depender únicamente del color. La verificación será manual en Firefox y Chrome; todos los controles críticos deberán cumplir estas condiciones. No se exige certificación integral.

**RNF-11 · Compatibilidad.** El sistema deberá permitir completar los recorridos de los casos de uso en las versiones estables de Firefox y Chrome vigentes en la fecha de aceptación, a resoluciones de 1280×720 y 1920×1080 píxeles CSS, sin pérdida de contenido esencial ni controles necesarios inaccesibles. Se registrarán las versiones y resoluciones utilizadas.

**RNF-12 · Reproducibilidad.** Se deberán documentar las versiones, la preparación del entorno, la inicialización, los datos sintéticos, el arranque y las pruebas desde una copia limpia, sin secretos versionados. La instalación documentada deberá permitir ejecutar las funcionalidades y las suites de pruebas previstas.

## 8. Interfaces, datos y consistencia

### 8.1. Interacción y contrato de errores

La interfaz deberá proporcionar, como mínimo, las vistas de acceso, perfil con cambio de contraseña, panel por rol, listado, alta y detalle del solicitante, cola técnica con filtros y detalle, y administración de cuentas y categorías. En el alta se exigirá seleccionar expresamente la prioridad. Los controles de asunción, liberación y cierre se ajustarán a los permisos y al estado de la incidencia. Para cerrar se solicitará la solución definitiva y se advertirá del carácter irreversible de la operación. Se mostrarán confirmaciones o errores. Las incidencias cerradas se consultarán en modo de solo lectura.

La API REST se ajustará a §3 y 4. Las rutas y los formatos JSON se concretarán en el SAD. Las mutaciones recibirán los datos autorizados y el identificador del recurso cuando corresponda, y devolverán el resultado y únicamente datos autorizados.

Si se pierde la respuesta de una mutación, se informará de la incertidumbre y no se reenviará automáticamente. En el caso de un alta, se facilitará la consulta del listado antes de repetirla. La eventual idempotencia se valorará en el SAD, sin establecer aquí una obligación adicional. Si falla la salida se aplicará RF-02.

Cuando una operación revoque la sesión propia (salida, cambio de contraseña o actuación administrativa), se devolverá únicamente la confirmación, sin datos protegidos, se retirará la cookie y se solicitará un nuevo acceso para continuar. Si se pierde esa respuesta, se comprobará la vigencia o el estado tras una nueva autenticación cuando proceda. Una respuesta tardía no restablecerá en la interfaz una sesión cerrada.

**Tabla 5. Errores**

| Código HTTP | Condición                                                                                                                                                      |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | Formato malformado o ID no interpretable.                                                                                                                      |
| 401         | Sesión ausente/inválida o credenciales de acceso rechazadas, incluido bloqueo.                                                                                 |
| 403         | Acción no autorizada sobre recurso visible o permiso general denegado; comprobación de contraseña actual bloqueada; petición protegida sin prueba CSRF válida. |
| 404         | Recurso inexistente o no visible.                                                                                                                              |
| 409         | Estado, asignación observada u otra precondición de negocio incompatible; conflicto concurrente; protección último ADMIN/categoría activa.                     |
| 422         | Datos semánticamente inválidos, incluido U+0000 en campos textuales ordinarios, duplicados, categoría destino inactiva o contraseña actual incorrecta.                                                         |
| 500         | Fallo interno genérico.                                                                                                                                        |

Los controles se aplicarán en el siguiente orden, conforme a su aplicabilidad: autenticación (salvo inicio de sesión), protección CSRF, permiso general, ID interpretable, visibilidad y permiso sobre el recurso; posteriormente, formato y datos, precondiciones de negocio y concurrencia. Cuando el actor disponga del rol y la visibilidad adecuados, pero ya no cumpla una condición de estado o asignación observada, se devolverá 409. Si pretende actuar sobre una incidencia de otro responsable sin una intención propia previamente válida, se devolverá 403. El SAD definirá la representación del estado observado y la distinción de acciones obsoletas, sin confiar en el cliente para autorizar.

Si se alcanza la validación semántica de un campo textual ordinario con U+0000, se devolverá 422. En el inicio de sesión, un identificador que lo contenga se rechazará como credencial fuera de dominio con el 401 genérico de RF-01 y RNF-01 una vez superado CSRF y con formato interpretable. Una entrada con formato malformado sigue el control de formato.

La modificación de la prioridad o del rol constituye una falta de permiso (403). Las respuestas 404 correspondientes a recursos inexistentes y no visibles serán iguales en código, mensaje y estructura; no se exige equivalencia temporal. Si concurren varios defectos, prevalecerá el primer control aplicable. No se devolverán secretos ni trazas. Las operaciones denegadas no modificarán datos de negocio, aunque podrán actualizar los contadores de autenticación y los registros operativos.

### 8.2. Integridad, concurrencia y conservación

**Atomicidad.** Se deberán confirmar conjuntamente los cambios asociados a una misma operación: alta; asunción con inicio de atención; liberación; comentario y referencias; solución con cierre; cambio de contraseña con revocación; y desactivación con revocación y liberación de incidencias. Los cambios administrativos y su registro operativo de éxito se confirmarán de forma consistente. Ante un fallo previo a la confirmación, se revertirán los efectos de negocio y se registrará el fallo por separado. Deberá mantenerse al menos un ADMIN activo y una categoría activa, incluso en concurrencia.

**Conflictos.** Las operaciones se revalidarán al confirmarlas. Una acción obsoleta solo podrá continuar si conserva su intención, autorización, precondiciones y efecto. No se transformará una asunción en sustitución ni se liberará una asignación distinta de la observada.

Cuando se produzcan dos asunciones simultáneas de la misma incidencia, solo se confirmará una, incluso si ambas proceden del mismo agente. Si la liberación precede al cierre, se rechazará el cierre incompatible; si el cierre precede a la liberación, se rechazará esta última. Una nueva asunción tras una liberación constituye una asignación nueva. Por tanto, las solicitudes de liberar o cerrar basadas en la asignación anterior se rechazarán incluso cuando el mismo agente vuelva a asumir la incidencia. La comprobación de la asignación observada se concretará en el SAD. Una segunda solicitud de cierre no sustituirá la solución definitiva.

Si la publicación de un comentario o la clasificación precede al cierre, se conservará el cambio; en el orden inverso, se denegará la mutación. Si una categoría se desactiva antes de seleccionarla, se rechazará la selección con 422; si se selecciona primero, se conservará la referencia. Se rechazará un segundo cambio incompatible de categoría basado en un valor obsoleto.

Una actualización autorizada al mismo nombre, categoría o estado administrativo, cuyo origen observado sea compatible, no producirá cambios ni revocaciones. El restablecimiento de contraseña es una operación explícita y revoca las sesiones aunque la credencial coincida. El cambio de la contraseña propia por la misma contraseña se rechazará.

**Sesiones y administración.** Si la revocación precede a la confirmación de una operación protegida, se denegará dicha operación; si la operación se confirma primero, se conservará su resultado. Si se confirma la desactivación de un técnico antes de que asuma o cierre una incidencia, se impedirá la operación. En el orden inverso, se liberarán únicamente las incidencias que permanezcan abiertas y se conservarán las referencias de las cerradas.

Ante un cambio de contraseña propia y un restablecimiento concurrentes, se revalidarán la sesión y la credencial vigentes antes de confirmar. Una operación que revoque la sesión propia no se invalidará retroactivamente. La vigencia de las sesiones y los bloqueos no dependerá de la retención de registros. No se rehabilitarán sesiones al reactivar una cuenta ni al reiniciar el entorno.

**Historial funcional.** Se conservarán la creación, el primer inicio de atención, el cierre, la solución definitiva y los comentarios. No se exige un subsistema de eventos que registre cada cambio de la incidencia. La consulta no modifica datos de negocio. La asignación actual o final y la categoría vigente no constituyen un historial de asignaciones o reclasificaciones anteriores.

**Registro operativo.** Se deberán registrar los accesos exitosos y fallidos, la salida, la revocación, los cambios de contraseña, los cambios administrativos (entidad y valores anteriores y nuevos no secretos), las solicitudes denegadas y los fallos internos. Se excluirán las contraseñas, derivaciones, cookies e identificadores secretos de sesión, así como el texto de incidencias, comentarios y soluciones.

El responsable técnico o evaluador podrá inspeccionar los registros fuera de la aplicación; no existe una interfaz de consulta para los roles de aplicación. Se conservarán durante 90 días desde su registro. Los registros vencidos se eliminarán al iniciar y mediante el mantenimiento documentado, sin exigir una tarea periódica. La limpieza no alterará los datos de negocio, bloqueos vigentes ni sesiones.

**Conservación.** Las cuentas, categorías, incidencias y comentarios se conservarán durante la demostración, sin permitir el borrado físico desde la aplicación. El responsable del entorno podrá archivar privadamente o eliminar los datos sintéticos según las necesidades de evidencia. No se establece una política de retención para producción.

### 8.3. Interfaces externas y asignación arquitectónica

**Tabla 6. Interfaces y dependencias**

| Tipo           | Interfaz o dependencia                                                                                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Usuario        | Navegador de escritorio; vistas de §8.1 y recorridos de RNF-09, RNF-10 y RNF-11.                                                                                                               |
| Software       | La aplicación utiliza PostgreSQL 18 para datos y sesiones; interfaz de persistencia a concretar en el SAD (§2.3). No se requiere integración con aplicaciones externas de negocio.             |
| Comunicaciones | Intercambio web y API REST interna mediante HTTP sobre loopback en desarrollo local o HTTPS en los demás entornos (RNF-02). Los formatos y contratos se concretarán en el SAD conforme a §8.1. |
| Hardware       | Equipo de propósito general para ejecutar aplicación, almacenamiento y navegador; no se requieren dispositivos especializados. El entorno de evaluación se documentará según RNF-08 y RNF-12.  |

El SAD asignará los RF y RNF a componentes y contratos, conservando sus identificadores y referencias de verificación.

## 9. Verificación, aceptación y trazabilidad

### 9.1. Criterios de aceptación

Cada CA puede verificarse mediante una o varias pruebas, que deberán cubrir las obligaciones asociadas, incluidas reglas, permisos y contratos. El plan de pruebas concretará datos, pasos, técnicas y combinaciones sin modificar los resultados exigidos.

**CA-01 · Acceso y sesiones.** Comprobar que las credenciales válidas de los tres roles permiten acceder y que las inválidas, las cuentas inactivas o bloqueadas no generan sesión. Verificar la persistencia con cookie válida al recargar, reabrir el navegador y reiniciar, y la ausencia de caducidad autónoma mediante reloj controlado y configuración. Probar pérdida de cookie, sesiones simultáneas independientes, salida individual, revocación global y reutilización de identificadores invalidados. Un fallo de comunicación no confirma la salida. Comprobar la cookie protegida, la protección frente a fijación de sesión y peticiones inducidas por terceros, HTTPS y ausencia de secretos conforme a RNF-02. Incluir un identificador con U+0000 en un JSON válido con CSRF válido y verificar el 401 genérico de §8.1 y la ausencia de una nueva sesión.

**CA-02 · Autorización y privacidad.** Ejercitar las operaciones permitidas y denegadas de la Tabla 2 para los distintos roles, propiedad, estado y responsabilidad. Comprobar que los listados, detalle, comentarios, filtros, errores y paneles respetan el apartado 3.2, que USER no recibe la identidad de técnicos y que ADMIN no recibe incidencias ni recuentos de ellas. Cuando corresponda el control de visibilidad, las respuestas a recursos no visibles e inexistentes deberán coincidir en código, mensaje y estructura según el apartado 8.1. No se admitirán lecturas ni mutaciones no autorizadas.

**CA-03 · Inicialización y cuentas.** Comprobar que una base vacía se inicializa con ADMIN y el catálogo, sin secretos versionados ni sustitución al repetir el arranque. Verificar que ADMIN crea cuentas válidas de rol único, que se rechazan duplicados y datos inválidos y que se mantiene al menos un ADMIN activo, incluso en concurrencia. En el alta administrativa, probar el rechazo de U+0000 en identificador y nombre y la aceptación del carácter en una contraseña inicial válida según CA-13 y CA-15.

**CA-04 · Mantenimiento de cuentas.** Verificar el cambio de nombre, la desactivación, la reactivación y el restablecimiento de contraseña. Al desactivar o restablecer se revocan todas las sesiones; la desactivación de AGENT libera sus incidencias IN_PROGRESS asignadas y conserva las referencias CLOSED. El restablecimiento de contraseña de una cuenta activa no libera incidencias. Reactivar no recupera sesiones ni asignaciones. Comprobar el rechazo de la modificación de rol e identificador, incluso al mismo valor, y de la retirada del último ADMIN activo. Una cuenta nueva no hereda propiedad, asignaciones ni sesiones. Verificar la autodesactivación o el autorrestablecimiento cuando estén permitidos y su respuesta mínima. Probar el rechazo de U+0000 en el nombre y el restablecimiento con una contraseña válida que lo contenga según CA-13 y CA-15.

**CA-05 · Categorías.** Verificar creación, renombrado, desactivación, reactivación, unicidad y protección de la última categoría activa. USER y AGENT consultan las activas. Se conservan las referencias y el nombre vigente en las incidencias existentes, incluidas las cerradas; una categoría inactiva no se selecciona como destino nuevo. Probar la concurrencia entre selección y desactivación. Probar el rechazo de U+0000 en el nombre al crear y renombrar según CA-13.

**CA-06 · Registro y consulta propia.** Comprobar que un alta válida crea un único ticket NEW sin responsable, solución ni fechas de atención o cierre, con el propietario autenticado y la prioridad elegida. El ticket aparece en el listado propio y en la cola común. Probar prioridad omitida, nula o inválida, valores de control impuestos, categoría no activa y datos fuera de dominio. Verificar el orden descendente y desempate de RF-10 y el listado vacío. Ante pérdida de respuesta, se informa de la incertidumbre, se facilita la comprobación y no se reenvía automáticamente. Probar por separado el rechazo de U+0000 en asunto y descripción según CA-13.

**CA-07 · Cola y filtros.** Comprobar los estados, prioridades y filtros de asignación, incluidos los responsables históricos inactivos, la búsqueda por ID o asunto, las combinaciones AND, el orden y desempate, la ausencia de coincidencias y los campos del detalle técnico. Probar el rechazo de U+0000 en la búsqueda por asunto según CA-13.

**CA-08 · Clasificación y prioridad.** Comprobar que solo AGENT puede cambiar la categoría en incidencias abiertas y que la nueva categoría debe estar activa. Se conservan el estado, la asignación y la prioridad. Probar la actualización sin cambios, incluida la conservación de la categoría actual inactiva conforme a RF-16, y el rechazo de la modificación de prioridad para todos los roles, incluso al valor original. Se rechazan las mutaciones de incidencias CLOSED.

**CA-09 · Asunción y liberación.** Verificar que asumir NEW asigna e inicia la atención atómicamente, asumir IN_PROGRESS libre conserva la fecha de inicio y liberar una incidencia propia la deja en IN_PROGRESS sin responsable. Probar la nueva asunción por otro agente, la asignación ya ocupada (incluido el mismo agente), la liberación ajena, la asignación a terceros, la cuenta inactiva y los estados terminales. Verificar la desactivación y la reactivación según RN-05.

**CA-10 · Comunicación.** Comprobar que USER propietario y AGENT, incluso si no es responsable, publican comentarios en incidencias abiertas. Verificar la comunicación previa a la asunción, las propuestas y disconformidades sucesivas sin cambio de estado, el autor, la fecha, el orden, la inmutabilidad, los límites, la visibilidad y la denegación tras el cierre. Probar el rechazo de U+0000 en el texto del comentario para USER y AGENT según CA-13.

**CA-11 · Resolución y cierre.** Comprobar que solo el responsable activo de una incidencia IN_PROGRESS puede registrar una solución válida y pasar a CLOSED atómicamente. Probar el cierre sin confirmación formal, tras comentarios de conformidad, sin respuesta y tras documentar una incidencia errónea comunicada por el solicitante (mediante el mismo cierre de RF-19, sin una operación de cancelación). Las propuestas de solución no cierran; ante disconformidad se continúa la atención mediante comentarios, sin exigir interpretación automática. Verificar la conservación de la solución final, autor, fechas y responsable; y el rechazo de cierre sin responsable, por tercero, desde NEW, sin solución, duplicado o con sesión revocada. CLOSED no admite modificación ni reapertura; puede registrarse una nueva incidencia. Probar el rechazo de U+0000 en la solución definitiva y comprobar que la incidencia sigue abierta y sin solución según CA-13.

**CA-12 · Integridad y concurrencia.** Inducir fallos previos a la confirmación y comprobar la ausencia de efectos parciales. Probar dos asunciones (actores distintos y mismo actor), liberación y cierre en ambos órdenes, acción obsoleta tras liberar y volver a asumir, doble cierre, comentario y cierre, categoría y cierre, dos cambios incompatibles de categoría, desactivación y asunción o cierre, selección y desactivación de categoría, revocación y mutación, cambio propio y restablecimiento, y protección concurrente del último ADMIN y de la última categoría activa. Comprobar el apartado 8.2 y los códigos de §8.1.

**CA-13 · Validación y errores.** Verificar los dominios de §3.3: límites de longitud, Unicode, unicidad, valores obligatorios, contraseña y reglas de negocio. Comprobar los códigos y su precedencia, las respuestas genéricas, la ausencia de secretos y la ausencia de mutaciones denegadas, salvo los efectos de seguridad autorizados. En peticiones de formato válido, suministrar U+0000 en cada campo textual ordinario afectado y confirmar el rechazo en servidor sin eliminarlo, sustituirlo ni persistirlo. Esperar 422 al alcanzar la validación semántica, con el tratamiento de credenciales y los controles anteriores definidos en §8.1. Comprobar también que se conservan el cómputo en puntos de código, el recorte y las reglas de comparación sin normalización canónica de §3.3, así como el tratamiento de contraseñas de CA-15 y CA-16.

**CA-14 · Persistencia e historial.** Tras reiniciar la aplicación y el almacenamiento, comprobar la recuperación de cuentas, categorías, incidencias, conversación, solución, fechas, referencias, registros no vencidos, sesiones vigentes y bloqueos activos. No se rehabilitan sesiones revocadas, no se recuperan asignaciones retiradas ni se pierden cambios confirmados. Se mantiene la inmutabilidad de los datos definidos como inmutables en §3.3 y de los comentarios, las fechas ya fijadas y la solución definitiva, sin impedir las modificaciones expresamente autorizadas de otros datos. No se exigen eventos históricos de asignación.

**CA-15 · Contraseñas y registros de seguridad.** Verificar Argon2id y los parámetros de RNF-01, las sales individuales y la ausencia de contraseñas en claro. Probar quinto fallo, ventana móvil, duración, no prolongación, limpieza y respuesta genérica para cuentas activas, inactivas e inexistentes. Comprobar los registros operativos previstos, la exclusión de secretos y contenido, y la retención de 90 días sin efecto sobre las sesiones ni los datos de negocio. Verificar, con contraseñas válidas que contengan U+0000, el alta, el acceso y el restablecimiento. La secuencia exacta deberá verificar correctamente y deberán rechazarse las variantes que omitan o sustituyan el carácter o que trunquen la contraseña en ese punto.

**CA-16 · Perfil y cambio de contraseña.** Comprobar que cada rol consulta su perfil y cambia la contraseña con la actual correcta y una nueva distinta y válida. Probar la confirmación en la interfaz, el código 422 por contraseña actual incorrecta, 403 durante el bloqueo, quinto fallo, contador compartido y nueva contraseña inválida o igual. El éxito revoca todas las sesiones y exige un nuevo acceso con la nueva contraseña; la anterior no permite acceder. Los errores no cambian la credencial ni revocan sesiones. Verificar la concurrencia con el restablecimiento. Incluir un cambio con contraseñas actual y nueva distintas que contengan U+0000 y comprobar la revocación y el nuevo acceso con la secuencia exacta de la nueva contraseña.

**CA-17 · Paneles.** Con datos conocidos, comprobar los totales, estados y recuentos de asignación de RF-22, incluidos cero, estados abiertos, cuentas por rol activas e inactivas, categorías y actualización al volver. USER no cuenta incidencias ajenas y ADMIN no recibe recuentos de incidencias. Los accesos a listados respetan los permisos.

**CA-18 · Rendimiento.** Comprobar el cumplimiento de RNF-08 en las tres ejecuciones con los tamaños, reparto, muestras y p95 previstos. Documentar los resultados y errores.

**CA-19 · Usabilidad.** En el entorno local, aislado y reproducible de RNF-09 y con datos exclusivamente sintéticos, el desarrollador, con apoyo del LLM, simulará los tres roles mediante inspección manual de la interfaz y pruebas funcionales E2E automatizadas. Comprobará la finalización correcta de todas las tareas críticas, la comprensión de sus controles y que los mensajes de error permiten identificar y corregir el problema. Registrará para cada escenario el resultado esperado, el observado, las incidencias detectadas y las correcciones realizadas.

**CA-20 · Accesibilidad.** Verificar manualmente RNF-10 en Firefox y Chrome para todos los controles críticos de los recorridos, incluidos teclado, foco, etiquetas y errores asociados a campos.

**CA-21 · Compatibilidad.** Completar los recorridos de RNF-11 en ambos navegadores y resoluciones, sin pérdida de contenido esencial ni controles necesarios inaccesibles. Registrar versiones y resoluciones.

**CA-22 · Reproducibilidad.** Preparar e inicializar el entorno desde una copia limpia, cargar datos sintéticos y ejecutar la aplicación y las pruebas siguiendo únicamente la documentación, sin secretos versionados.

### 9.2. Matriz de trazabilidad y métodos

La Tabla 7 expresa cobertura prevista, no resultados de pruebas ni cobertura exhaustiva de cada requisito por un solo CA. CA-02 verifica autorización y visibilidad. «Transversal» identifica verificaciones de varios CU o del entorno. Las RN y contratos se verifican con sus RF/RNF; los vínculos a requisitos padre incluyen sus subrequisitos cuando proceda.

**Tabla 7. Trazabilidad de verificación**

| CA    | Requisitos cubiertos                                                                                                                                                                                   | CU                                                                   | Método                              |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- | ----------------------------------- |
| CA-01 | RF-01, RF-02, RF-03, RF-04, RNF-01, RNF-02                                                                                                                                                             | CU-01                                                                | Integración / E2E                   |
| CA-02 | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RF-08, RF-09, RF-10, RF-11, RF-12, RF-13, RF-14, RF-15, RF-16, RF-17, RF-17.1, RF-17.2, RF-17.3, RF-18, RF-19, RF-19.1, RF-19.4, RF-21, RF-22, RNF-03 | CU-01, CU-02, CU-03, CU-04, CU-05, CU-06, CU-07, CU-08, CU-09, CU-10 | Integración                         |
| CA-03 | RF-06, RF-07, RF-08, RF-23, RNF-01, RNF-04, RNF-12                                                                                                                                                     | CU-04, CU-05                                                         | Integración / inspección            |
| CA-04 | RF-03, RF-06, RF-07, RF-17, RF-23, RNF-01, RNF-02, RNF-04                                                                                                                                              | CU-04                                                                | Integración                         |
| CA-05 | RF-08, RF-09, RF-16, RF-23, RNF-04                                                                                                                                                                     | CU-02, CU-05, CU-06                                                  | Integración                         |
| CA-06 | RF-09, RF-10, RF-11, RF-13, RF-23, RNF-04                                                                                                                                                              | CU-02, CU-03, CU-06                                                  | Integración / E2E                   |
| CA-07 | RF-13, RF-14, RF-15, RF-23, RNF-04                                                                                                                                                                     | CU-06                                                                | Integración                         |
| CA-08 | RF-04, RF-16, RF-19.4, RF-23                                                                                                                                                                           | CU-06                                                                | Integración                         |
| CA-09 | RF-04, RF-07, RF-17, RF-17.1, RF-17.2, RF-17.3, RF-23                                                                                                                                                  | CU-04, CU-06                                                         | Integración                         |
| CA-10 | RF-04, RF-11, RF-12, RF-14, RF-18, RF-19.2, RF-20, RNF-03, RF-23, RNF-04                                                                                                                               | CU-03, CU-07                                                         | Integración                         |
| CA-11 | RF-04, RF-19, RF-19.1, RF-19.2, RF-19.3, RF-19.4, RF-20, RF-23, RNF-04                                                                                                                                 | CU-08                                                                | Integración / E2E                   |
| CA-12 | RF-02, RF-03, RF-04, RF-07, RF-08, RF-09, RF-12, RF-16, RF-17, RF-17.1, RF-17.2, RF-17.3, RF-18, RF-19, RF-19.1, RF-19.3, RF-19.4, RF-20, RF-21, RF-23, RNF-05                                         | Transversal                                                          | Integración                         |
| CA-13 | RF-01, RF-06, RF-07, RF-08, RF-09, RF-12, RF-15, RF-16, RF-18, RF-19, RF-19.1, RF-21, RF-23, RNF-01, RNF-04                                                                                            | Transversal                                                          | Unitaria / integración              |
| CA-14 | RF-03, RF-20, RNF-06, RNF-07                                                                                                                                                                           | Transversal                                                          | Integración                         |
| CA-15 | RF-01, RF-06, RF-07, RF-20, RF-21, RF-23, RNF-01, RNF-07                                                                                                                                               | CU-01, CU-04, CU-09                                                  | Unitaria / integración / inspección |
| CA-16 | RF-03, RF-05, RF-21, RF-23, RNF-01, RNF-02                                                                                                                                                             | CU-09                                                                | Integración / E2E                   |
| CA-17 | RF-04, RF-22, RNF-03                                                                                                                                                                                   | CU-10                                                                | Integración / E2E                   |
| CA-18 | RNF-08                                                                                                                                                                                                 | CU-03, CU-06                                                         | Medición                            |
| CA-19 | RNF-09                                                                                                                                                                                                 | CU-01, CU-02, CU-03, CU-04, CU-05, CU-06, CU-07, CU-08, CU-09, CU-10 | Inspección manual / E2E             |
| CA-20 | RNF-10                                                                                                                                                                                                 | Transversal                                                          | Inspección / demostración           |
| CA-21 | RNF-11                                                                                                                                                                                                 | Transversal                                                          | E2E / demostración                  |
| CA-22 | RF-06, RNF-12                                                                                                                                                                                          | Transversal                                                          | Demostración / inspección           |

### 9.2.1. Trazabilidad hacia necesidades y objetivos

Las necesidades sintetizan §1–2 y justifican el origen lógico de los requisitos; no son actas de entrevistas ni evidencias independientes de elicitación. Cada requisito se vincula a una necesidad y a criterios y métodos de §9.2.

**Tabla 8. Trazabilidad hacia necesidades y objetivos**

| ID   | Origen                                    | Necesidad y justificación                                                                                                                  | RF/RNF derivados                                                 |
| ---- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| N-01 | ACT-01 / USER                             | Registrar, consultar y comunicar incidencias propias para solicitar ayuda y conocer su resultado.                                          | RF-08, RF-09, RF-10, RF-11, RF-12, RF-22                         |
| N-02 | ACT-02 / AGENT                            | Localizar, clasificar, asumir, liberar, atender y cerrar incidencias para organizar y documentar el soporte.                               | RF-08, RF-13, RF-14, RF-15, RF-16, RF-17, RF-18, RF-19, RF-22    |
| N-03 | ACT-03 / ADMIN                            | Mantener cuentas y categorías para habilitar el funcionamiento y la administración del servicio sin acceder a tickets.                     | RF-06, RF-07, RF-08, RF-22                                       |
| N-04 | Todos los actores; seguridad del producto | Acceder con identidad propia y proteger credenciales, sesiones y datos según los permisos definidos.                                       | RF-01, RF-02, RF-03, RF-04, RF-05, RF-21, RNF-01, RNF-02, RNF-03 |
| N-05 | Objetivo de integridad del producto       | Conservar información confirmada, evitar efectos incompatibles y disponer de evidencia operativa para asegurar consistencia y diagnóstico. | RF-20, RF-23, RNF-04, RNF-05, RNF-06, RNF-07                     |
| N-06 | Objetivo de calidad de uso                | Facilitar la ejecución de las tareas en navegadores de escritorio, con respuesta medible y controles accesibles.                           | RNF-08, RNF-09, RNF-10, RNF-11                                   |
| N-07 | Objetivo académico del sistema            | Permitir reproducir la demostración y verificar sus resultados en un entorno documentado.                                                  | RF-06, RNF-12                                                    |

Los subrequisitos de RF-17 y RF-19 heredan el origen y la justificación de sus requisitos padre. Su cobertura de verificación se indica explícitamente en la Tabla 7.

### 9.3. Estrategia y evidencias

Se combinarán pruebas unitarias (dominios y reglas), de integración (API, autorización, persistencia y concurrencia) y E2E. Se demostrarán alta, asunción, conversación con propuestas no satisfactorias, solución y cierre; liberación y nueva asunción; administración, paneles, cambio de contraseña y revocación. Se cubrirán escenarios válidos, denegados, límites y fallos, y se evaluarán rendimiento y accesibilidad. La verificación de usabilidad se realizará mediante la inspección manual y las pruebas funcionales E2E de RNF-09 y CA-19.

Para cada criterio de aceptación se registrarán la versión de la ERS y del software, el método, el entorno, la evidencia, el resultado esperado y observado y el estado (pendiente, conforme o no conforme). La aprobación de la ERS no acredita la aceptación del producto, que requiere evidencia satisfactoria de los RF y RNF obligatorios y el tratamiento documentado de los defectos o excepciones aprobadas. La evidencia de CA-19 incluirá además el rol simulado, las incidencias detectadas y las correcciones realizadas.

## 10. Glosario

- **ERS:** Especificación de Requisitos Software. **SAD:** documento de arquitectura software. **RF/RNF:** requisito funcional/no funcional. **RN:** regla de negocio. **CU:** caso de uso. **CA:** criterio de aceptación. **N:** necesidad u objetivo de origen.
- **RBAC:** control de acceso basado en roles. **API REST:** interfaz de servicios. **E2E:** prueba de extremo a extremo. **UTC:** tiempo universal coordinado. **CSRF:** falsificación de peticiones entre sitios.
- **Ticket:** registro estable de incidencia. **Solicitante:** cuenta USER creadora. **Responsable:** AGENT asignado; en CLOSED, referencia final. **Asumir:** adquirir responsabilidad propia sobre un ticket libre. **Liberar:** retirar la asignación propia conservando la atención iniciada. **Solución definitiva:** texto registrado por el responsable al cerrar. **Historial funcional:** conversación y datos conservados de la atención. **Registro operativo:** evidencia técnica separada de los datos del ticket.
- **Sesión de servidor:** vínculo persistente entre una cuenta autenticada y su acceso, identificado mediante cookie opaca. **Revocación:** invalidación de la sesión en servidor. **Prioridad:** clasificación de urgencia, sin plazo asociado.

## 11. Referencias bibliográficas

[1] *Systems and software engineering — Life cycle processes — Requirements engineering*, ISO/IEC/IEEE 29148:2018, 2.ª ed., nov. 2018. [En línea]. Disponible en: https://www.iso.org/standard/72089.html
