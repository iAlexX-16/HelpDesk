---
title: "Especificación de requisitos software"
subtitle: "HelpDesk · Sistema de gestión de incidencias · Versión 1.2"
date: "2 de diciembre de 2026"
lang: es-ES
---

# Especificación de requisitos software de HelpDesk

## 0. Control documental

**Versión 1.2.** Línea base vigente, aprobada y congelada el 02/12/2026 mediante SC-03.

| Versión | Cambios principales | Estado |
|---|---|---|
| 1.0 | Especificación inicial de HelpDesk. | Línea base histórica. |
| 1.1 | Revisión de la evaluación de usabilidad y del dominio textual mediante SC-01 y SC-02. | Línea base histórica sustituida. |
| 1.2 | Simplificación de requisitos y verificación para la demostración académica. | Línea base vigente. |

El control de cambios conserva el registro de la aprobación y de las versiones anteriores. [Control de cambios de HelpDesk](control-de-cambios.md)

## 1. Propósito y alcance

HelpDesk es una aplicación web para gestionar las incidencias de soporte técnico de una organización. El solicitante registra el problema y sigue su atención. El personal de soporte consulta una cola común, se hace cargo de las incidencias y documenta su resolución. La administración mantiene las cuentas y las categorías que permiten prestar el servicio.

### 1.1. Límites y supuestos

El alcance comprende una demostración académica local con datos sintéticos. La prioridad indica la urgencia de una incidencia sin fijar plazos de atención. El solicitante y el técnico se comunican mediante comentarios públicos. El responsable decide el cierre y registra la solución definitiva.

Quedan fuera del alcance los adjuntos, el correo electrónico, las notificaciones, el autorregistro y las integraciones externas. También se excluyen la asignación automática o a terceros, la cancelación, la reapertura, la validación formal de soluciones, el cierre programado y los informes avanzados. La demostración abarca el uso local con el servicio y el almacenamiento disponibles, sin explotación en producción, disponibilidad contractual ni recuperación ante desastres.

Se parte de un navegador de escritorio, un reloj de servidor consistente y una inicialización de cuentas y categorías que pueda reproducirse.

### 1.2. Criterios metodológicos

Los requisitos describen el comportamiento esperado de HelpDesk y las restricciones que afectan al producto. Las matrices de verificación vinculan cada requisito con la necesidad que lo motiva y con los criterios que permiten comprobarlo.

## 2. Contexto, actores y restricciones

### 2.1. Perspectiva del producto

La aplicación reúne una interfaz web y una API REST interna. El servidor controla el acceso y aplica las reglas de negocio. El almacenamiento conserva los cambios confirmados. La figura 1 muestra la relación de HelpDesk con las personas que intervienen en el registro, la atención y la administración.

**Figura 1. Contexto funcional de HelpDesk**

```mermaid
flowchart LR
    U["USER · Solicitante"] <-->|"Registro, consulta y comentarios"| H["HelpDesk · Gestión de incidencias"]
    A["AGENT · Soporte"] <-->|"Cola, clasificación, atención y cierre"| H
    D["ADMIN · Administración"] <-->|"Cuentas y categorías"| H
```

### 2.2. Actores del sistema

**ACT-01 · Solicitante (USER).** Forma parte de la organización y utiliza el navegador para dar de alta sus incidencias, elegir una categoría y una prioridad, consultar su evolución y responder al personal de soporte. El uso de estas funciones requiere un manejo básico del navegador.

**ACT-02 · Técnico de soporte (AGENT).** Localiza incidencias en la cola, las clasifica, asume o libera su responsabilidad y participa en la conversación. Sus conocimientos técnicos le permiten diagnosticar problemas, proponer soluciones y cerrar las incidencias de las que es responsable.

**ACT-03 · Administrador (ADMIN).** Mantiene las cuentas y el catálogo de categorías. Su ámbito de trabajo comprende esos dos recursos y sus recuentos.

Cada cuenta tiene un único rol inmutable. Las funciones comunes son iniciar y cerrar sesión, consultar el perfil y el panel inicial, y cambiar la contraseña propia. Los perfiles describen la experiencia prevista y orientan el diseño de la interfaz. El acceso se rige por los permisos de la cuenta con independencia de la formación de la persona.

### 2.3. Restricciones tecnológicas

El backend utiliza Java 21, Spring Boot 3 y Spring Security. Se establece una API REST con OpenAPI y Swagger, persistencia mediante JPA y control de acceso basado en roles. PostgreSQL 18 conserva los datos de negocio. La interfaz se desarrolla con React, TypeScript, Vite, Tailwind CSS y shadcn/ui. Las versiones y dependencias concretas se documentarán al preparar un entorno reproducible.

### 2.4. Herramientas de verificación

Se utilizarán JUnit 5 y Mockito para las pruebas unitarias, Spring Boot Test para la integración y JaCoCo para observar la cobertura. La configuración se concretará al preparar las pruebas.

## 3. Autorización y datos

### 3.1. Modelo de autorización

El servidor comprueba la vigencia de la sesión, el estado activo de la cuenta y su rol. Para operar sobre una incidencia comprueba además la propiedad, la responsabilidad y el estado cuando corresponda. Toda petición protegida parte de la denegación por defecto y depende de los controles del servidor. El acceso inicial puede realizarse sin sesión autenticada y, al igual que la salida, está protegido frente a peticiones inducidas por terceros.

**Tabla 1. Permisos por rol**

| Operación | USER | AGENT | ADMIN | Condición |
|---|---|---|---|---|
| Iniciar sesión (RF-01) | Sí | Sí | Sí | Credenciales válidas y acceso permitido por RNF-01. |
| Mantener y cerrar sesión (RF-02, RF-03) | Sí | Sí | Sí | Sesión propia. |
| Consultar el perfil y cambiar la contraseña (RF-05, RF-21) | Sí | Sí | Sí | Perfil propio y verificación de la contraseña actual para el cambio. |
| Crear incidencia (RF-09) | Sí | No | No | Categoría activa y prioridad elegida. |
| Consultar listado y detalle (RF-10, RF-11, RF-13, RF-14) | Propietario | Sí | No | Cualquier estado. |
| Buscar y filtrar la cola (RF-15) | No | Sí | No | Cualquier estado. |
| Publicar un comentario (RF-12, RF-18) | Propietario | Sí | No | Incidencia abierta. |
| Cambiar la categoría (RF-16) | No | Sí | No | Incidencia abierta. |
| Modificar la prioridad (RF-16) | No | No | No | La prioridad es inmutable tras el alta. |
| Asumir responsabilidad (RF-17) | No | Sí | No | Incidencia abierta sin responsable. |
| Liberar la incidencia (RF-17) | No | Responsable | No | Incidencia en IN_PROGRESS. |
| Resolver y cerrar (RF-19) | No | Responsable | No | Incidencia en IN_PROGRESS y solución definitiva válida. |
| Consultar y administrar cuentas (RF-06, RF-07) | No | No | Sí | Se protege el último ADMIN activo y se aplican los límites de administración de la cuenta propia. |
| Consultar categorías (RF-08) | Activas | Activas | Todas | Selección o mantenimiento según el rol. |
| Administrar categorías (RF-08) | No | No | Sí | Se protege la última categoría activa. |
| Consultar el panel (RF-22) | Sí | Sí | Sí | Recuentos autorizados para el rol. |

Los estados NEW e IN_PROGRESS permiten consultar, reclasificar y comentar según el rol y la propiedad. AGENT puede realizar estas operaciones en la cola común con independencia de la asignación. La asunción es propia y la liberación ordinaria corresponde al responsable. La administración puede liberar las incidencias abiertas como efecto de desactivar al técnico.

### 3.2. Visibilidad

USER consulta exclusivamente sus incidencias. El detalle muestra el ID, asunto, descripción, categoría con su nombre vigente, prioridad, estado, conversación y fechas de creación, primer inicio de atención y cierre, cuando existan. En CLOSED incluye la solución definitiva. Los comentarios muestran texto, instante y autoría con las denominaciones «Solicitante» y «Soporte». Esta última se utiliza también para la solución. La vista pública excluye nombres, identificadores y alias individuales de técnicos, asignaciones y metadatos que permitan deducirlos. El personal técnico debe evitar incluir información reservada en los comentarios públicos. La protección de la aplicación se centra en los datos que expone y el tratamiento del contenido de los comentarios corresponde a sus autores.

AGENT puede consultar el conjunto de incidencias, la conversación con el ID y nombre de sus autores, el responsable actual o final y, cuando existe, la solución definitiva con autor y fecha. ADMIN accede exclusivamente a su ámbito de cuentas y categorías. Los nombres visibles reflejan el valor vigente de la cuenta o categoría sin alterar los datos de la incidencia.

La visibilidad se aplica a la interfaz y a la API, incluidos listados, búsquedas, resultados de operaciones, errores y recuentos. Los registros técnicos se consultan fuera de la aplicación.

### 3.3. Diccionario lógico

**Tabla 2. Entidades y atributos**

| Entidad o atributo | Dominio y restricciones |
|---|---|
| Cuenta · ID e identificador de acceso | ID único, estable y sin reutilización. Identificador único de 3–64 caracteres entre letras ASCII, dígitos, punto, guion y guion bajo. |
| Cuenta · nombre, rol y estado | Nombre de 1–120 caracteres. Rol inmutable USER, AGENT o ADMIN. Estado activo o inactivo. |
| Cuenta · credencial | Contraseña de 15–128 caracteres protegida según RNF-01. |
| Sesión de servidor | Acceso autenticado y revocable asociado a una cuenta. Su identificador opaco se transporta en una cookie protegida. |
| Categoría | ID estable sin reutilización. Nombre de 1–120 caracteres, único incluso entre categorías inactivas. Estado activo o inactivo. |
| Incidencia · ID y solicitante | ID único sin reutilización y referencia inmutable al USER creador. |
| Incidencia · asunto y descripción | Asunto de 10–120 y descripción de 20–5.000 caracteres, inmutables tras el alta. |
| Incidencia · categoría y prioridad | Categoría activa al seleccionarla. Prioridad obligatoria e inmutable. Los valores son BAJA, NORMAL, ALTA y CRÍTICA. |
| Incidencia · estado y responsable | NEW, IN_PROGRESS o CLOSED. Como máximo un AGENT responsable. Se aplican RN-03 y RN-05. |
| Incidencia · fechas | Creación obligatoria, primer inicio de atención al asumir desde NEW y cierre al pasar a CLOSED. Son inmutables una vez fijadas y se almacenan en UTC. |
| Incidencia · solución definitiva | Texto de 10–2.000 caracteres, autor y fecha. Obligatoria e inmutable en CLOSED y ausente en abiertos. El autor es el responsable final y la fecha coincide con la del cierre. |
| Comentario | ID estable, incidencia, autor, texto de 1–2.000 caracteres e instante. Inmutable. |

Las longitudes se expresan en puntos de código Unicode. Para los textos de negocio, el servidor comprueba los límites en el valor recibido y después de retirar espacios, tabulaciones y saltos de línea exteriores. Los campos obligatorios deben conservar contenido tras ese recorte. El identificador de acceso se valida tal como se recibe.

Los nombres, asuntos, descripciones, comentarios y soluciones admiten caracteres Unicode, incluidos acentos. La comparación del identificador y del nombre de categoría y la búsqueda por asunto siguen una convención uniforme y documentada. Se distinguen los acentos y se comparan las letras con independencia de que estén en mayúsculas o minúsculas. Se rechazan las secuencias Unicode mal formadas y U+0000 antes de usar cualquier campo textual, incluidas las contraseñas.

Las contraseñas admiten Unicode y espacios. La verificación utiliza la secuencia exacta introducida, sin recortarla, truncarla ni normalizarla. Una contraseña debe contener al menos un carácter distinto de espacio en blanco.

El catálogo inicial comprende las categorías activas Software, Hardware, Accesos y Otros. El servidor establece fechas, propietarios, responsables y autores. La aplicación prohíbe el borrado físico de cuentas, categorías, incidencias y comentarios.

## 4. Requisitos funcionales

Los requisitos funcionales recogen las operaciones disponibles para cada rol y el resultado que debe obtenerse al realizarlas.

### 4.1. Identidad y administración

**RF-01 · Inicio de sesión.** El sistema debe autenticar a las cuentas activas con credenciales válidas y acceso permitido según RNF-01. Al autenticar debe establecer una sesión con un identificador nuevo y mostrar la vista del rol. Si rechaza las credenciales, debe informar de forma genérica y conservar el estado de autenticación anterior.

**RF-02 · Cierre de sesión.** El sistema debe invalidar en servidor la sesión presentada, retirar su cookie y mostrar la pantalla de acceso. Las demás sesiones de la cuenta conservan su vigencia. Si falla la comunicación, la interfaz debe indicar que el resultado está por comprobar.

**RF-03 · Mantenimiento de sesión.** El sistema debe mantener el acceso al navegar y al recargar la página mientras la sesión siga vigente. La sesión puede caducar por inactividad mediante una configuración documentada. Una sesión ausente, caducada o inválida requiere volver a autenticarse. La desactivación de la cuenta y el cambio o restablecimiento de su contraseña invalidan todas sus sesiones según RF-07 y RF-21. Una cuenta reactivada necesita una nueva autenticación.

**RF-04 · Autorización.** El servidor debe aplicar en cada petición protegida los permisos y las restricciones de visibilidad del apartado 3. Las operaciones que modifican datos deben respetar además el estado y las reglas de negocio al aplicarse.

**RF-05 · Perfil.** El sistema debe permitir que cada actor consulte su identificador, nombre y rol en el perfil y acceda desde allí al cambio de contraseña.

**RF-06 · Alta de usuarios.** El sistema debe permitir a ADMIN crear cuentas activas con identificador único, nombre, rol y contraseña inicial válidos. En una base de datos vacía debe inicializar un ADMIN activo y el catálogo inicial con credenciales externas al repositorio. Repetir el arranque debe conservar los datos existentes. Se prohíbe el alta pública. Para ejercer otro rol se crea una cuenta independiente con un identificador distinto.

**RF-07 · Mantenimiento de cuentas.** El sistema debe permitir a ADMIN consultar el ID, identificador, nombre, rol y estado de las cuentas, modificar su nombre, desactivarlas o reactivarlas y restablecer las contraseñas de otras cuentas. Debe impedir la desactivación de la propia cuenta y del último ADMIN activo, así como el restablecimiento administrativo de la contraseña propia. El identificador y el rol son inmutables.

Al desactivar un AGENT, el sistema debe confirmar el cambio de estado y la liberación de sus incidencias abiertas en una sola transacción de negocio. Las incidencias cerradas conservan sus referencias. El restablecimiento de contraseña conserva las asignaciones de las cuentas que permanecen activas. Después de confirmar una desactivación o un restablecimiento, el sistema debe invalidar todas las sesiones afectadas antes de comunicar el éxito. La reactivación mantiene retiradas las asignaciones liberadas y las sesiones invalidadas.

**RF-08 · Categorías.** El sistema debe permitir a ADMIN consultar el ID, nombre y estado de todas las categorías, crear categorías activas, cambiar su nombre, desactivarlas y reactivarlas. USER y AGENT pueden consultar el ID y el nombre de las categorías activas para seleccionarlas. El sistema debe preservar el ID y las referencias existentes e impedir los nombres duplicados, incluso si la categoría existente está inactiva, el borrado físico y la desactivación de la última categoría activa.

### 4.2. Operaciones del solicitante

**RF-09 · Registro de incidencia.** El sistema debe permitir a USER registrar una incidencia con asunto, descripción, una categoría activa y una prioridad elegida expresamente, sin valor predeterminado. El servidor establece el ID, el propietario, la fecha de creación y el estado NEW. La incidencia inicial carece de responsable, fecha de atención y solución. El servidor debe rechazar los datos inválidos y los valores de control impuestos por el cliente, incluidos propietario, estado, fechas y responsable. El alta se confirma de forma atómica.

**RF-10 · Listado propio.** El sistema debe mostrar a USER únicamente sus incidencias, con ID, asunto, estado, prioridad y fecha de creación. El listado se ordena por fecha de creación descendente y, en caso de empate, por ID canónico textual ascendente. Si el usuario carece de incidencias, el listado queda vacío.

**RF-11 · Detalle propio.** El sistema debe permitir a USER consultar únicamente el detalle público de sus incidencias, con los campos del apartado 3.2, los comentarios y la solución definitiva cuando exista.

**RF-12 · Comentario del solicitante.** El sistema debe permitir a USER comentar sus incidencias abiertas antes o durante la atención. El solicitante puede aportar información y manifestar conformidad o disconformidad con una propuesta de solución. Se conservan el autor, el texto y el instante de cada comentario. El comentario es inmutable y mantiene el estado y la asignación de la incidencia.

### 4.3. Operaciones de soporte

**RF-13 · Cola común.** El sistema debe mostrar a AGENT todas las incidencias, en cualquier estado, tengan o no responsable. El listado incluye ID, asunto, estado, categoría, prioridad, fecha de creación y, cuando existe responsable, su ID y nombre. Se aplica el orden de RF-15.

**RF-14 · Detalle de soporte.** El sistema debe permitir a AGENT consultar el detalle de cualquier incidencia. Puede ver la conversación con sus autores, el responsable, las fechas y la solución definitiva cuando existe, según el ámbito descrito en el apartado 3.2.

**RF-15 · Búsqueda y filtros.** El sistema debe permitir filtrar la cola por estado, prioridad y asignación. El filtro de asignación admite todos, propios y sin asignar. El modo propios comprende las incidencias cuyo responsable actual o final es el actor. La búsqueda admite el ID exacto o una subcadena literal del asunto sin distinguir mayúsculas. Los filtros y la búsqueda se combinan mediante AND. Los resultados se ordenan por fecha de creación descendente y, en caso de empate, por ID canónico textual ascendente. Se devuelve un listado vacío si no hay coincidencias.

**RF-16 · Clasificación.** El sistema debe permitir a AGENT cambiar la categoría de una incidencia abierta a otra activa y mantener su estado, responsable y prioridad. La prioridad es inmutable desde el alta. Solicitar la misma categoría en una incidencia abierta conserva la referencia, aunque esa categoría esté inactiva.

**RF-17 · Asunción y liberación.** El sistema debe gestionar la responsabilidad de las incidencias según las condiciones siguientes.

- **RF-17.1.** AGENT puede asumir para sí una incidencia abierta sin responsable. Si está en NEW, se confirman juntos la asignación, el primer inicio de atención y el paso a IN_PROGRESS. Si ya está en IN_PROGRESS, se conservan el estado y la fecha de inicio.
- **RF-17.2.** Solo el responsable puede liberar una incidencia propia en IN_PROGRESS. Al retirar la asignación se conservan el estado, las fechas y la conversación.
- **RF-17.3.** El sistema debe rechazar la asignación a terceros, la sustitución directa del responsable y la asunción de una incidencia ya asignada, incluso si el propio actor es su responsable.

**RF-18 · Comunicación de soporte.** El sistema debe permitir a AGENT publicar comentarios en incidencias abiertas con independencia de su asignación. Solicitar información o proponer una solución mantiene el estado. Se conservan el texto, el autor y el instante sin edición ni borrado, con la visibilidad que corresponda.

**RF-19 · Resolución y cierre.** El sistema debe resolver y cerrar la incidencia en una sola operación, según las condiciones siguientes.

- **RF-19.1.** Solo el AGENT habilitado que sea responsable de una incidencia en IN_PROGRESS puede cerrarla. Para ello debe registrar una solución definitiva válida que documente el resultado de la atención.
- **RF-19.2.** Las propuestas de solución y las respuestas del solicitante se expresan mediante comentarios. El estado y el responsable se conservan. El responsable decide cuándo cerrar según el resultado de la atención, con independencia de que el solicitante manifieste conformidad, disconformidad o no responda.
- **RF-19.3.** El sistema debe confirmar juntos la solución, el autor, la fecha y el estado CLOSED, y conservar la conversación y el responsable final.
- **RF-19.4.** El sistema debe impedir el cierre sin responsable, por un agente distinto del responsable o por segunda vez, así como la reapertura y cualquier cambio posterior en la incidencia o sus mensajes. Los nombres de las referencias pueden mostrarse con su valor vigente. Si el problema persiste tras el cierre, el solicitante puede registrar una nueva incidencia.

### 4.4. Funciones transversales

**RF-20 · Conservación de la información.** El sistema debe recuperar, después de un reinicio, los datos confirmados de cuentas, categorías, incidencias, comentarios y soluciones definitivas. Debe preservar las fechas, los propietarios, los autores y los responsables actuales o finales. La conversación y la solución constituyen el historial funcional de la atención.

**RF-21 · Cambio de contraseña propio.** El sistema debe permitir a los tres roles cambiar su contraseña desde el perfil tras verificar la actual y validar una nueva distinta de la vigente. La interfaz debe pedir que se confirme la nueva contraseña antes de enviarla. La comprobación de la actual está sujeta a la limitación de RNF-01. Una vez confirmado el cambio, se invalidan todas las sesiones propias antes de comunicar el éxito y se requiere un nuevo acceso. Los rechazos dejan intactas la credencial y las sesiones.

**RF-22 · Panel inicial.** El sistema debe actualizar los recuentos al acceder y al volver al panel. USER ve el total de incidencias propias y su distribución por estado. AGENT ve el total de la cola, el recuento por estado y las incidencias abiertas sin asignar o asignadas a sí mismo. Estos últimos grupos pueden solaparse con los recuentos por estado. ADMIN ve cuentas activas e inactivas, cuentas por rol en ambos estados y categorías activas e inactivas. Los paneles muestran los ceros y enlazan con los listados autorizados. El panel de ADMIN excluye recuentos de incidencias.

**RF-23 · Validación e integridad de operaciones.** El servidor debe comprobar los datos, los permisos y las reglas de negocio. Debe rechazar las operaciones incompatibles con el estado del recurso y puede rechazar las que se basen en datos obsoletos. Una operación de negocio fallida no debe dejar cambios parciales. Los eventos se registran según lo establecido en el apartado 8.2.

## 5. Reglas de negocio

### 5.1. Invariantes

**RN-01.** Cada cuenta tiene un único rol inmutable. ADMIN carece de acceso a incidencias. Para desempeñar otro rol se utiliza una cuenta nueva, independiente de la identidad y las referencias anteriores.

**RN-02.** El USER que crea una incidencia es su propietario permanente. Una cuenta inactiva conserva sus incidencias y referencias y queda inhabilitada para operar. El servidor establece el propietario y los autores.

**RN-03.** Una incidencia NEW carece de responsable, inicio de atención, solución y cierre. En IN_PROGRESS debe constar el primer inicio de atención. Puede existir un responsable, pero todavía no hay solución definitiva ni cierre. CLOSED es terminal y conserva el inicio, el responsable final, la solución y el cierre. El autor y la fecha de la solución coinciden con el responsable final y la fecha de cierre. NEW e IN_PROGRESS son estados abiertos.

**RN-04.** Dar de alta una incidencia o cambiar su categoría requiere seleccionar una categoría activa. Desactivarla no altera las incidencias que la referencian y estas muestran su nombre vigente. Debe haber al menos una categoría activa. La prioridad elegida en el alta es inmutable.

**RN-05.** Una incidencia tiene como máximo un responsable. La responsabilidad se adquiere cuando un AGENT activo asume para sí una incidencia abierta y libre. Al desactivarlo, sus incidencias abiertas se liberan de forma atómica y conservan sus estados y fechas. Las incidencias cerradas mantienen sus referencias finales. Reactivar la cuenta deja libres las asignaciones retiradas. Un cambio o restablecimiento de contraseña conserva la responsabilidad mientras la cuenta siga activa.

**RN-06.** Los comentarios públicos son inmutables y solo pueden publicarse mientras la incidencia esté abierta. La conversación recoge propuestas y respuestas. El responsable registra la solución definitiva al cerrar. CLOSED es inmutable, aunque la presentación puede reflejar los nombres vigentes de las cuentas y categorías referenciadas.

**RN-07.** El servidor establece los instantes y los almacena en UTC. Al mostrarlos se indica la zona horaria. La conversación se ordena por instante ascendente y, en caso de empate, por ID canónico textual ascendente.

**RN-08.** Solo una cuenta activa con sesión vigente puede acceder a operaciones protegidas. La sesión puede caducar por inactividad y se invalida al salir, desactivar la cuenta, cambiar su contraseña o restablecerla, con el alcance definido para cada operación. Debe mantenerse al menos un ADMIN activo.

### 5.2. Operaciones y transiciones

El ciclo de atención comienza con el alta y pasa a IN_PROGRESS en la primera asunción. Si se libera la incidencia, queda disponible para una nueva asunción y conserva la atención iniciada. El cierre fija la solución definitiva y pone fin a las operaciones que modifican la incidencia.

**Tabla 3. Operaciones de la incidencia**

| Operación | Origen y condición | Resultado |
|---|---|---|
| Crear | USER con datos válidos. | NEW sin responsable y con fecha de creación. |
| Clasificar | AGENT sobre una incidencia abierta. Si cambia la categoría, el destino debe estar activo. | Se actualiza o conserva la categoría. El estado, la asignación y la prioridad permanecen. |
| Comentar | USER propietario o AGENT sobre una incidencia abierta. | Se añade un comentario. Se conservan el estado, la asignación y los demás datos funcionales. |
| Asumir desde NEW | AGENT sobre una incidencia libre. | IN_PROGRESS con el actor como responsable y primer inicio de atención. |
| Asumir desde IN_PROGRESS | AGENT sobre una incidencia libre. | Se asigna al actor y se conservan estado e inicio. |
| Liberar | Responsable de una incidencia en IN_PROGRESS. | IN_PROGRESS sin responsable. |
| Liberar al desactivar un técnico | ADMIN desactiva al responsable de una incidencia en IN_PROGRESS. | IN_PROGRESS sin responsable. Se conservan las fechas. |
| Resolver y cerrar | Responsable de una incidencia en IN_PROGRESS con solución válida. | CLOSED con solución, autor, fecha de cierre y responsable final. |

**Figura 2. Ciclo de vida de una incidencia**

```mermaid
stateDiagram-v2
    [*] --> NEW: Crear
    NEW --> NEW: Comentar o clasificar
    NEW --> IN_PROGRESS: Asumir
    IN_PROGRESS --> IN_PROGRESS: Comentar, clasificar, liberar, asumir si libre o desactivar responsable
    IN_PROGRESS --> CLOSED: Resolver y cerrar
```

La figura distingue las transiciones de estado de las acciones que se realizan dentro del mismo estado. La consulta y la presentación de los nombres vigentes se realizan sin avanzar el ciclo.

## 6. Casos de uso

Cada caso describe lo que un actor quiere conseguir y la respuesta que espera de HelpDesk. Los casos protegidos requieren sesión vigente y autorización.

**CU-01 · Iniciar, mantener y cerrar sesión.** USER, AGENT y ADMIN presentan sus credenciales en la pantalla de acceso. Si se aceptan, se establece la sesión y se muestra la vista del rol. El actor puede navegar y recargar mientras la sesión esté vigente y finaliza el acceso al salir. El sistema rechaza las credenciales inválidas y pide autenticarse de nuevo si la sesión ha perdido vigencia. Cuando falla la comunicación al salir, se informa de que el resultado está por comprobar.

**Requisitos relacionados.** RF-01, RF-02, RF-03, RF-04.

**CU-02 · Registrar incidencia.** USER selecciona una categoría activa y una prioridad, completa el asunto y la descripción y confirma el alta. Una incidencia válida se registra en NEW y aparece en su listado y en la cola. Los datos inválidos se rechazan. Si se pierde la respuesta, el solicitante puede comprobar su listado antes de decidir si repite el alta.

**Requisitos relacionados.** RF-08, RF-09, RF-10, RF-13, RF-23.

**CU-03 · Consultar y comentar una incidencia propia.** USER consulta su listado, que puede estar vacío, y puede abrir el detalle de una incidencia propia. Puede comentar mientras esté abierta y leer la solución cuando se cierre. Un comentario válido se conserva con el estado y la asignación existentes. El sistema rechaza el acceso ajeno y las modificaciones de una incidencia cerrada.

**Requisitos relacionados.** RF-10, RF-11, RF-12, RF-19.4.

**CU-04 · Administrar cuentas.** ADMIN consulta o crea cuentas, cambia sus nombres o estados permitidos y restablece contraseñas de otras cuentas. Para otro rol crea una cuenta independiente. Los cambios confirmados aplican las revocaciones y las liberaciones que correspondan. Se rechazan datos inválidos, duplicados, cambios prohibidos, la desactivación de la cuenta propia o del último ADMIN activo y el restablecimiento administrativo propio.

**Requisitos relacionados.** RF-03, RF-06, RF-07, RF-23.

**CU-05 · Administrar categorías.** ADMIN consulta, crea, renombra, desactiva o reactiva categorías. El cambio confirmado conserva las referencias existentes. Se rechazan los duplicados, las operaciones inválidas y la desactivación de la última categoría activa.

**Requisitos relacionados.** RF-08, RF-23.

**CU-06 · Localizar, clasificar, asumir o liberar.** AGENT busca y filtra en la cola, consulta el detalle y puede reclasificar una incidencia abierta, asumir una abierta sin responsable o liberar una propia en IN_PROGRESS. La asunción desde NEW inicia la atención. La búsqueda puede quedar vacía y el sistema rechaza los cambios incompatibles con las condiciones de la operación.

**Requisitos relacionados.** RF-13, RF-14, RF-15, RF-16, RF-17, RF-23.

**CU-07 · Atender una incidencia.** AGENT consulta el detalle y solicita información o propone una solución mediante un comentario público. USER puede responder en el detalle propio mientras la incidencia siga abierta. Las intervenciones se conservan con independencia de la respuesta del solicitante y mantienen el estado y el responsable. Se rechazan comentarios no autorizados o incompatibles con el estado. La interpretación de los comentarios corresponde a los participantes.

**Requisitos relacionados.** RF-12, RF-14, RF-18, RF-19.2.

**CU-08 · Resolver y cerrar una incidencia.** El AGENT responsable de una incidencia en IN_PROGRESS registra una solución definitiva válida cuando considera concluida la atención. La operación confirma la solución, el autor, la fecha y CLOSED y conserva la conversación y el responsable final. No se exige confirmación formal del solicitante. Se rechaza el cierre si la sesión, el estado, la responsabilidad o la solución son incompatibles. Una incidencia cerrada no puede volver a cerrarse.

**Requisitos relacionados.** RF-19, RF-20, RF-23.

**CU-09 · Consultar el perfil y cambiar la contraseña.** Cualquier actor consulta su perfil y puede cambiar la contraseña acreditando la actual e introduciendo y confirmando una nueva válida y distinta. El cambio confirmado invalida todas sus sesiones y requiere otro acceso. Una comprobación o una contraseña nueva rechazada deja activas las sesiones que estaban vigentes.

**Requisitos relacionados.** RF-03, RF-05, RF-21.

**CU-10 · Consultar el panel.** Cada actor consulta los recuentos de su rol y puede abrir los listados permitidos. Al volver al panel se muestran recuentos actualizados, incluidos los valores cero, dentro del ámbito autorizado.

**Requisitos relacionados.** RF-04, RF-22.

## 7. Requisitos no funcionales

Los requisitos de calidad establecen las condiciones de seguridad, integridad, respuesta y facilidad de uso de las operaciones.

**RNF-01 · Seguridad de contraseñas.** El sistema debe derivar las contraseñas mediante Argon2id, con al menos 19 MiB de memoria, dos iteraciones, paralelismo 1 y una sal aleatoria individual de al menos 16 bytes. La persistencia, las respuestas y los registros excluyen contraseñas en claro.

El quinto fallo consecutivo de contraseña de una cuenta debe bloquear el inicio de sesión durante quince minutos. Para una contraseña incorrecta o una cuenta inexistente, inactiva o bloqueada se ofrece un mensaje genérico. El sistema debe limitar los intentos de comprobar la contraseña actual mediante una política independiente y documentada. El tamaño del estado de limitación debe ser acotado y puede reiniciarse con la aplicación.

**RNF-02 · Seguridad de sesiones.** El sistema debe utilizar sesiones de servidor con identificadores opacos e impredecibles y cookies HttpOnly, SameSite y Secure bajo HTTPS. La cookie se limita al ámbito necesario. La demostración y evaluación se realizan por HTTPS. En desarrollo local se permite HTTP sobre loopback.

El sistema debe proteger frente a la fijación de sesión y frente a CSRF en las peticiones que cambian estado, incluido el acceso y la salida. Los identificadores inválidos o revocados no dan acceso a operaciones protegidas. Las URL, los registros y los datos de negocio excluyen credenciales, cookies e identificadores secretos de sesión.

**RNF-03 · Confidencialidad.** El sistema debe impedir lecturas, cambios y exposición de datos fuera del ámbito autorizado. Los permisos se aplican también a campos, filtros, respuestas y recuentos.

**RNF-04 · Errores y validación.** El sistema debe aplicar el contrato del apartado 8.1 con respuestas uniformes, sin secretos ni trazas internas.

**RNF-05 · Integridad.** El sistema debe conservar las invariantes del ciclo de negocio y confirmar juntos los cambios de una misma operación, incluso ante peticiones concurrentes.

**RNF-06 · Durabilidad.** El sistema debe recuperar los datos de negocio confirmados y sus referencias después de un reinicio ordinario.

**RNF-07 · Trazabilidad.** El sistema debe conservar el historial funcional de RF-20. Los registros técnicos deben permitir el diagnóstico de accesos fallidos, eventos de seguridad, errores internos y cambios administrativos según el apartado 8.2.

**RNF-08 · Rendimiento.** El percentil 95 del tiempo de respuesta debe ser igual o inferior a dos segundos tanto para las operaciones habituales de listado como para las de detalle. Se medirá con 1.000 incidencias sintéticas y diez usuarios concurrentes en un entorno local documentado. El procedimiento de evaluación fijará las consultas representativas, las muestras y el registro de resultados.

**RNF-09 · Usabilidad.** El sistema debe permitir completar los recorridos críticos de los tres roles. USER registra una incidencia, la consulta y comenta, y localiza una cerrada para leer su solución. AGENT localiza con filtros, cambia una categoría, asume, responde y cierra una incidencia, y libera otra propia. ADMIN crea una cuenta y crea o renombra una categoría. Los tres roles consultan el panel, cambian su contraseña y vuelven a acceder.

El desarrollador será el único evaluador y utilizará inspección manual y pruebas funcionales de extremo a extremo con apoyo del LLM. Simulará los tres roles exclusivamente con datos sintéticos en un entorno local, aislado y reproducible. Se comprobará que las tareas se completan correctamente, que los controles son comprensibles y que los mensajes permiten localizar y corregir los errores. Se registrarán los escenarios, resultados esperados y observados, incidencias y correcciones. La evidencia se limita a la inspección y al comportamiento observado en los escenarios simulados.

**RNF-10 · Accesibilidad básica.** El sistema debe ofrecer controles con etiqueta o nombre programático, foco visible y orden coherente. Los recorridos críticos deben poder completarse con teclado, sin trampas de teclado, mediante Tab, Mayús+Tab, Intro o Espacio y flechas cuando proceda. Los errores deben indicarse mediante texto asociado al campo, con independencia del color. La comprobación manual se realiza en Firefox y Chrome para todos los controles críticos. Se evalúa la accesibilidad básica de esos recorridos.

**RNF-11 · Compatibilidad.** El sistema debe permitir completar los recorridos principales de RNF-09 con las versiones estables de Chrome y Firefox utilizadas en la aceptación, a resoluciones de escritorio de 1280×720 y 1920×1080 píxeles CSS. El contenido y los controles necesarios deben permanecer disponibles. Se registrarán las versiones y resoluciones utilizadas.

**RNF-12 · Reproducibilidad.** Se deben documentar las versiones, la preparación del entorno, la inicialización, los datos sintéticos, el arranque y las pruebas desde una copia limpia, sin secretos versionados. El entorno reconstruido debe permitir ejecutar las funcionalidades y las suites de pruebas previstas.

## 8. Interfaces, datos y consistencia

### 8.1. Interacción y contrato de errores

La interfaz ofrece las vistas de acceso, perfil con cambio de contraseña y panel por rol. Para USER incluye listado, alta y detalle. Para AGENT incluye cola con filtros y detalle técnico. ADMIN dispone de vistas para mantener cuentas y categorías. El alta exige elegir la prioridad. Los controles de atención se ajustan al estado y a los permisos. Antes del cierre se advierte que es definitivo y el detalle cerrado se presenta en modo de solo lectura.

El servidor comprueba los cuerpos, parámetros y demás entradas de la API. Cada operación recibe y devuelve los datos que permiten los permisos del actor. Si falla la comunicación en una operación que modifica datos, la interfaz informa de la incertidumbre y permite consultar el estado antes de decidir un nuevo envío, que será explícito.

**Tabla 4. Errores de la API REST**

| HTTP | Condición |
|---|---|
| 400 | Petición o datos inválidos. |
| 401 | Sesión autenticada ausente o inválida, o credenciales de inicio de sesión rechazadas. |
| 403 | Operación fuera del permiso del actor o control de seguridad rechazado. |
| 404 | Recurso inexistente o no visible. |
| 409 | Conflicto con el estado vigente, una regla de negocio o una versión obsoleta. |
| 500 | Error interno genérico. |

Las respuestas de error tienen una forma uniforme y excluyen secretos, datos no autorizados y trazas internas. Cuando procede, indican cómo corregir la entrada. El control de visibilidad ofrece la misma respuesta 404 tanto para un recurso inexistente como para uno fuera del ámbito del actor. Si concurren varios defectos, el código puede corresponder a cualquiera de los rechazos aplicables. Los permisos y la privacidad se mantienen en todos los casos.

### 8.2. Integridad, concurrencia y conservación

La confirmación de una operación abarca el conjunto de datos afectados. Se guardan de forma atómica la asunción inicial y el inicio de atención, la solución definitiva y el cierre, y la desactivación de un técnico y la liberación de sus incidencias abiertas. Si una operación de negocio falla, se revierten sus cambios.

Las peticiones concurrentes deben respetar las invariantes. Comentar y reclasificar exigen que la incidencia siga abierta al aplicar el cambio. El cierre corresponde al responsable autorizado y conserva una única solución definitiva. Las nuevas selecciones requieren una categoría activa en el momento de la operación. También se mantienen los mínimos de un ADMIN activo y una categoría activa. Si se rechaza una acción por obsolescencia, el usuario puede actualizar el recurso antes de decidir de nuevo.

Después de confirmar una desactivación o un cambio de credenciales, el sistema invalida las sesiones afectadas para nuevas peticiones antes de comunicar el éxito. Las peticiones que ya superaron el control de sesión siguen las reglas transaccionales de su operación.

Las consultas del historial recuperan la conversación, la solución, sus referencias, los responsables actuales o finales y las fechas. Los cambios de nombre de cuenta o categoría conservan las referencias originales. Los datos de negocio se conservan durante la demostración y no se pueden borrar físicamente desde la aplicación.

Los registros técnicos recogen los accesos fallidos, los eventos relevantes de seguridad, los errores internos y los cambios administrativos relevantes. El registro de éxito corresponde a un resultado confirmado. Estos registros se revisan fuera de la aplicación y excluyen contraseñas, derivaciones, cookies, tokens, otros secretos y el contenido privado de las incidencias.

### 8.3. Interfaces externas y asignación arquitectónica

HelpDesk se utiliza desde un navegador de escritorio y funciona en un equipo de propósito general con aplicación y almacenamiento disponibles. PostgreSQL 18 conserva los datos de negocio. El funcionamiento es autónomo respecto de otros sistemas de negocio.

La interfaz web y la API se sirven por HTTPS durante la demostración y evaluación, con la excepción de HTTP sobre loopback en desarrollo local. Se documentará el entorno de evaluación. La arquitectura asigna los requisitos a los componentes y a las interfaces conservando sus identificadores y criterios de verificación.

## 9. Verificación, aceptación y trazabilidad

### 9.1. Criterios de aceptación

Cada criterio se comprueba mediante una o varias pruebas. La preparación de la verificación concreta los datos, los pasos y los resultados esperados para las reglas, permisos y operaciones que se evalúan.

**CA-01 · Acceso y sesiones.** Comprobar el acceso y salida de los tres roles, la continuidad al navegar y recargar y la caducidad por inactividad con una configuración de prueba. Verificar que salir impide volver a utilizar la sesión presentada, que se renueva el identificador de acceso, que se rechazan mutaciones sin CSRF válido y que la cookie y el transporte cumplen RNF-02. Verificar rechazos de credenciales sin crear acceso autenticado. La revocación global se verifica en CA-04 y CA-16.

**CA-02 · Autorización y privacidad.** Ejercitar las operaciones permitidas y denegadas de la tabla 1 para los distintos roles, propiedad, estado y responsabilidad. Comprobar que los listados, detalle, comentarios, filtros, errores y paneles respetan el apartado 3.2, que USER no recibe la identidad de técnicos y que ADMIN no recibe incidencias ni recuentos de ellas. Cuando corresponda el control de visibilidad, las respuestas a recursos no visibles e inexistentes deberán coincidir en código, mensaje y estructura según el apartado 8.1. No se admitirán lecturas ni mutaciones no autorizadas.

**CA-03 · Inicialización y cuentas.** Inicializar una base vacía con ADMIN y las cuatro categorías. Repetir el arranque y comprobar que conserva los datos y que los secretos se toman de una fuente externa al repositorio. Probar un alta válida, los rechazos por identificador duplicado y datos inválidos, y la protección del último ADMIN activo según CA-04 y CA-12.

**CA-04 · Mantenimiento de cuentas.** Verificar consulta, cambio de nombre, desactivación, reactivación y restablecimiento de otra cuenta. Comprobar la invalidación de todas las sesiones afectadas, la liberación de las incidencias abiertas de un técnico desactivado y la conservación de sus referencias finales. Al reactivar, las sesiones invalidadas y las asignaciones retiradas siguen sin recuperarse. Restablecer la credencial de una cuenta activa conserva sus asignaciones. Probar el rechazo de la autodesactivación, del restablecimiento administrativo propio y de cambios de rol o identificador. Verificar que una nueva cuenta conserva su identidad independiente.

**CA-05 · Categorías.** Verificar la creación, consulta, renombrado, desactivación y reactivación. Comprobar unicidad, mínimo activo y catálogo visible para USER y AGENT. Las incidencias existentes, incluidas las cerradas, conservan la referencia y muestran el nombre vigente. Se rechaza una categoría inactiva como destino nuevo. La carrera con una selección se cubre en CA-12.

**CA-06 · Registro y consulta propia.** Comprobar alta válida y atómica en NEW, con propietario autenticado, prioridad elegida y ausencia de responsable, solución y fechas de atención o cierre. Verificar el listado propio y la cola, el orden y el caso vacío. Probar datos inválidos, una prioridad omitida y un atributo de control impuesto por el cliente. Ante una respuesta perdida, se informa de la incertidumbre y se permite comprobar el listado antes de decidir un nuevo envío.

**CA-07 · Cola y filtros.** Comprobar filtros de estado, prioridad y asignación en todos, propios y sin asignar, búsquedas por ID exacto o asunto sin distinguir mayúsculas y combinaciones AND. Verificar orden, ausencia de coincidencias y campos autorizados del listado y detalle técnico.

**CA-08 · Clasificación y prioridad.** Comprobar que AGENT cambia a una categoría activa en una incidencia abierta y conserva estado, responsable y prioridad. Si solicita la misma categoría, se conserva la referencia, incluso si está inactiva. Verificar que se rechazan cambios de prioridad y mutaciones de incidencias cerradas.

**CA-09 · Asunción y liberación.** Comprobar asunción propia con inicio de atención atómico desde NEW y asunción o liberación en IN_PROGRESS conservando la fecha inicial. Probar asignación ya ocupada, liberación ajena, asignación a terceros y rechazo en CLOSED. Verificar los efectos administrativos de RN-05 con CA-04 y CA-12.

**CA-10 · Comunicación.** Comprobar que USER propietario y AGENT pueden comentar incidencias abiertas antes y durante la atención. Verificar contenido, autoría, orden, inmutabilidad y visibilidad. Comprobar que la conversación conserva estado y asignación y que se deniega un nuevo comentario tras el cierre.

**CA-11 · Resolución y cierre.** Comprobar que únicamente el responsable activo de una incidencia IN_PROGRESS puede cerrarla con una solución válida. El cierre confirma juntos solución, autor, fecha y estado, y conserva responsable final y conversación. Probar un cierre decidido por el responsable sin confirmación formal y el rechazo de un cierre ajeno, incompleto o duplicado. Verificar la terminalidad de CLOSED.

**CA-12 · Integridad y concurrencia.** Comprobar carreras representativas de doble asunción, doble cierre, comentario frente a cierre, desactivación de un técnico frente a una operación de responsabilidad y desactivación de una categoría frente a su selección. Verificar una acción obsoleta, la protección de los mínimos activos con intentos concurrentes y la reversión de los cambios ante un fallo de negocio. Los resultados deberán respetar las invariantes y los rechazos de §8.2.

**CA-13 · Validación y errores.** Probar casos representativos de obligatoriedad, límites, enumeraciones, unicidad y Unicode, incluido el rechazo de U+0000 en un texto ordinario y en una contraseña. Verificar el contrato de §8.1 con defectos aislados, la equivalencia del 404 de visibilidad y la ausencia de secretos y efectos parciales.

**CA-14 · Persistencia e historial.** Reiniciar la aplicación y PostgreSQL. Comprobar la recuperación de los datos confirmados, conversación, solución, fechas, responsables y referencias de RF-20. Verificar que se conservan la inmutabilidad de los datos aplicables y las liberaciones confirmadas.

**CA-15 · Contraseñas y registros de seguridad.** Verificar Argon2id, los parámetros de RNF-01, las sales individuales y la exclusión de secretos. Probar el quinto fallo consecutivo, la recuperación tras quince minutos y la respuesta genérica en accesos rechazados. Inspeccionar que los registros técnicos incluyen eventos representativos y cambios administrativos confirmados y excluyen secretos y contenido privado.

**CA-16 · Perfil y cambio de contraseña.** Comprobar el perfil y el cambio de contraseña en los tres roles. Verificar la confirmación en interfaz, los rechazos de contraseña actual incorrecta o nueva inválida o igual y la limitación independiente de intentos. Probar que una contraseña válida con espacios exteriores se comprueba íntegramente. Tras el éxito, todas las sesiones propias quedan invalidadas y el acceso requiere la nueva contraseña.

**CA-17 · Paneles.** Con datos conocidos, comprobar los totales, estados y recuentos de asignación de RF-22, incluidos cero, estados abiertos, cuentas por rol activas e inactivas, categorías y actualización al volver. USER no cuenta incidencias ajenas y ADMIN no recibe recuentos de incidencias. Los accesos a listados respetan los permisos.

**CA-18 · Rendimiento.** Medir listados y detalles según RNF-08 en un entorno local documentado, con 1.000 incidencias sintéticas y diez usuarios concurrentes. Registrar las condiciones, latencias, p95 por tipo y errores según el procedimiento de evaluación.

**CA-19 · Usabilidad.** En el entorno local, aislado y reproducible de RNF-09 y con datos exclusivamente sintéticos, el desarrollador, con apoyo del LLM, simulará los tres roles mediante inspección manual de la interfaz y pruebas funcionales E2E automatizadas. Comprobará la finalización correcta de todas las tareas críticas, la comprensión de sus controles y que los mensajes de error permiten identificar y corregir el problema. Registrará para cada escenario el resultado esperado, el observado, las incidencias detectadas y las correcciones realizadas.

**CA-20 · Accesibilidad.** Verificar manualmente RNF-10 en Firefox y Chrome para todos los controles críticos de los recorridos, incluidos teclado, foco, etiquetas y errores asociados a campos.

**CA-21 · Compatibilidad.** Completar los recorridos principales en Chrome y Firefox, en las resoluciones de RNF-11. Registrar versiones, recorridos y disponibilidad del contenido y los controles necesarios.

**CA-22 · Reproducibilidad.** Preparar e inicializar el entorno desde una copia limpia, cargar datos sintéticos y ejecutar la aplicación y las pruebas siguiendo únicamente la documentación, sin secretos versionados.

### 9.2. Matriz de trazabilidad y métodos

La matriz indica qué se verificará y mediante qué método. CA-02 abarca permisos y visibilidad. «Transversal» identifica verificaciones de varios casos de uso o del entorno. Los criterios de los requisitos principales cubren también sus subrequisitos cuando corresponde.

**Tabla 5. Trazabilidad de verificación**

| CA | Requisitos cubiertos | CU | Método |
|---|---|---|---|
| CA-01 | RF-01–RF-04, RNF-01, RNF-02 | CU-01 | Integración / E2E |
| CA-02 | RF-01–RF-19, RF-21, RF-22, RNF-03 | CU-01–CU-10 | Integración |
| CA-03 | RF-06–RF-08, RF-23, RNF-01, RNF-04, RNF-12 | CU-04, CU-05 | Integración / inspección |
| CA-04 | RF-03, RF-06, RF-07, RF-17, RF-20, RF-23, RNF-01–RNF-05 | CU-04 | Integración |
| CA-05 | RF-08, RF-09, RF-16, RF-23, RNF-04 | CU-02, CU-05, CU-06 | Integración |
| CA-06 | RF-09–RF-11, RF-13, RF-23, RNF-04, RNF-05 | CU-02, CU-03, CU-06 | Integración / E2E |
| CA-07 | RF-13–RF-15, RF-23, RNF-04 | CU-06 | Integración |
| CA-08 | RF-04, RF-16, RF-19.4, RF-23 | CU-06 | Integración |
| CA-09 | RF-04, RF-07, RF-17, RF-17.1–RF-17.3, RF-23 | CU-04, CU-06 | Integración |
| CA-10 | RF-04, RF-11, RF-12, RF-14, RF-18, RF-19.2, RF-20, RF-23, RNF-03, RNF-04 | CU-03, CU-07 | Integración |
| CA-11 | RF-04, RF-19, RF-19.1–RF-19.4, RF-20, RF-23, RNF-05 | CU-08 | Integración / E2E |
| CA-12 | RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-23, RNF-05 | Transversal | Integración con PostgreSQL |
| CA-13 | RF-01, RF-06–RF-09, RF-12, RF-15, RF-16, RF-18, RF-19.1, RF-21, RF-23, RNF-01, RNF-03, RNF-04 | Transversal | Unitaria / integración |
| CA-14 | RF-20, RNF-06, RNF-07 | Transversal | Integración |
| CA-15 | RF-01, RF-06, RF-07, RF-23, RNF-01, RNF-07 | CU-01, CU-04, CU-09 | Unitaria / integración / inspección |
| CA-16 | RF-03, RF-05, RF-21, RF-23, RNF-01, RNF-02 | CU-09 | Integración / E2E |
| CA-17 | RF-04, RF-22, RNF-03 | CU-10 | Integración / E2E |
| CA-18 | RNF-08 | CU-03, CU-06 | Medición |
| CA-19 | RNF-09 | CU-01–CU-10 | Inspección manual / E2E |
| CA-20 | RNF-10 | Transversal | Inspección / demostración |
| CA-21 | RNF-11 | Transversal | E2E / demostración |
| CA-22 | RF-06, RNF-12 | Transversal | Demostración / inspección |

### 9.2.1. Trazabilidad hacia necesidades y objetivos

Las necesidades vinculan el propósito del sistema y la actividad de sus actores con los requisitos que se deben verificar.

**Tabla 6. Trazabilidad hacia necesidades y objetivos**

| ID   | Origen                                    | Necesidad y justificación                                                                                                                  | RF/RNF derivados                                                 |
| ---- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| N-01 | ACT-01 / USER                             | Registrar, consultar y comunicar incidencias propias para solicitar ayuda y conocer su resultado.                                          | RF-08, RF-09, RF-10, RF-11, RF-12, RF-22                         |
| N-02 | ACT-02 / AGENT                            | Localizar, clasificar, asumir, liberar, atender y cerrar incidencias para organizar y documentar el soporte.                               | RF-08, RF-13, RF-14, RF-15, RF-16, RF-17, RF-18, RF-19, RF-22    |
| N-03 | ACT-03 / ADMIN                            | Mantener cuentas y categorías para habilitar el funcionamiento y la administración del servicio sin acceder a tickets.                     | RF-06, RF-07, RF-08, RF-22                                       |
| N-04 | Todos los actores y la seguridad del producto | Acceder con identidad propia y proteger credenciales, sesiones y datos según los permisos definidos.                                       | RF-01, RF-02, RF-03, RF-04, RF-05, RF-21, RNF-01, RNF-02, RNF-03 |
| N-05 | Objetivo de integridad del producto       | Conservar información confirmada, evitar efectos incompatibles y disponer de evidencia operativa para asegurar consistencia y diagnóstico. | RF-20, RF-23, RNF-04, RNF-05, RNF-06, RNF-07                     |
| N-06 | Objetivo de calidad de uso                | Facilitar la ejecución de las tareas en navegadores de escritorio, con respuesta medible y controles accesibles.                           | RNF-08, RNF-09, RNF-10, RNF-11                                   |
| N-07 | Objetivo académico del sistema            | Permitir reproducir la demostración y verificar sus resultados en un entorno documentado.                                                  | RF-06, RNF-12                                                    |

Los subrequisitos de RF-17 y RF-19 heredan el origen y la justificación de sus requisitos padre. Su cobertura figura en la tabla 5.

### 9.3. Estrategia y evidencias

Las pruebas unitarias comprueban los dominios y las reglas. Las de integración cubren la API, la autorización, la persistencia y la concurrencia. Los recorridos de extremo a extremo abarcan el ciclo de una incidencia, la liberación y nueva asunción, la administración, los paneles y la gestión de credenciales y sesiones. Se incluyen entradas válidas, denegaciones, valores límite y fallos, y se evalúan el rendimiento, la accesibilidad y la usabilidad.

Para cada criterio se registrarán las versiones de la especificación y del software, el método, el entorno, la evidencia y el resultado esperado y observado. Se indicará si queda pendiente, es conforme o presenta una desviación. Para CA-19 se añaden el rol simulado, las incidencias detectadas y las correcciones. La aceptación del producto requiere evidencia de las obligaciones aplicables y el tratamiento documentado de defectos o excepciones aprobadas.

## 10. Glosario

- **Incidencia o ticket.** Registro de una solicitud de soporte.
- **Solicitante y responsable.** El solicitante crea la incidencia. El responsable es el AGENT asignado y, en CLOSED, queda como referencia final.
- **Asunción y liberación.** La primera adquiere la responsabilidad sobre una incidencia libre. La segunda retira la asignación y mantiene la atención iniciada.
- **Historial funcional.** Conversación, solución y datos que se conservan de la atención. El registro técnico recoge eventos para diagnóstico.
- **Sesión de servidor.** Acceso vigente de una cuenta autenticada, identificado mediante una cookie opaca. La revocación invalida ese acceso.
- **CSRF.** Falsificación de peticiones entre sitios. **RBAC.** Control de acceso basado en roles. **E2E.** Prueba de extremo a extremo. **UTC.** Tiempo universal coordinado.
