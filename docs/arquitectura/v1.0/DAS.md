# Documento de Arquitectura Software de HelpDesk

## 0. Control documental

| Campo | Valor |
|---|---|
| Producto | Documento de Arquitectura Software de HelpDesk (DAS) |
| Versión | 1.0 |
| Fecha de elaboración | 01/12/2026 |
| Estado | Aprobado y congelado el 01/12/2026 |
| Línea base de requisitos | ERS v1.1 de HelpDesk, aprobada y congelada el 01/12/2026 |

## 1. Introducción

Este documento describe la arquitectura seleccionada para HelpDesk, una aplicación web que permite registrar, atender y cerrar incidencias de soporte, y conservar su conversación y solución definitiva. El alcance comprende una organización, una cola de soporte común y una demostración académica local con datos sintéticos. Se describen la estructura del sistema, los datos, los mecanismos que hacen cumplir las reglas de negocio y las condiciones para verificar el diseño.

## 2. Drivers arquitectónicos

El solicitante necesita acceso privado a sus incidencias. Soporte necesita que cada acción sobre la cola común conserve el efecto que observó el técnico. Administración gestiona cuentas y categorías y preserva los mínimos activos y las referencias. La demostración y su evaluación deben ser reproducibles en un TFG individual de 297 horas. Las restricciones tecnológicas fijan Java 21, Spring Boot 3, Spring Security, JPA, control de acceso basado en roles (RBAC), REST con OpenAPI y Swagger, PostgreSQL 18, y React, TypeScript, Vite, Tailwind CSS y shadcn/ui para el frontend. La adopción de una aplicación de página única (SPA) corresponde a DEC-01.

| Driver | Necesidad y respuesta arquitectónica | Referencias a la ERS v1.1 |
|---|---|---|
| DA-01 · Identidad y sesión | Las sesiones son independientes, revocables y se recuperan tras reiniciar con cookie válida y cuenta activa. PostgreSQL conserva las huellas y el contador que comparten el acceso y el cambio de contraseña propio. | RF-01–RF-03, RF-05, RF-21, RN-08, RNF-01, RNF-02, RNF-06, CU-01, CU-09, CA-01, CA-14–CA-16 |
| DA-02 · Autorización y privacidad | USER accede a sus incidencias con autorías públicas, AGENT opera sobre la cola y ADMIN se limita a cuentas y categorías. El servidor aplica rol, propiedad y responsabilidad a las operaciones, los datos devueltos y los recuentos. La SPA vincula los resultados a la generación del perfil verificado. | RF-04, RF-10, RF-11, RF-13–RF-15, RF-17–RF-19, RF-22, RN-01, RN-02, RNF-03, CU-03, CU-06–CU-08, CU-10, CA-02, CA-17 |
| DA-03 · Ciclo de vida y conservación | El responsable cierra la incidencia con una solución y se conserva la conversación. La transacción fija el estado, la solución y los datos finales. Las consultas resuelven los nombres vigentes de las referencias. | RF-09, RF-12, RF-16–RF-20, RN-02–RN-07, RNF-06, RNF-07, CU-02, CU-03, CU-06–CU-08, CA-06, CA-08–CA-14 |
| DA-04 · Administración y mínimos activos | Deben quedar al menos un ADMIN y una categoría activos. La desactivación reúne en una transacción cuenta, revocación, liberación de incidencias abiertas cuando procede y registro operativo. | RF-06–RF-08, RF-20, RF-23, RN-04, RN-05, RN-08, RNF-05–RNF-07, CU-04, CU-05, CA-03–CA-05, CA-12, CA-14 |
| DA-05 · Integridad concurrente | Las acciones protegidas mantienen su autorización, precondiciones y efecto al confirmar. La entrada ordena las transacciones y revalida sesión, recurso y observación. Liberar y cerrar dependen de la asignación observada. | RF-02–RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-21, RF-23, RN-03–RN-08, RNF-05, §§8.1–8.2, CA-12 |
| DA-06 · Validación y resultados inciertos | El texto ordinario excluye U+0000 y la contraseña conserva su secuencia exacta (SC-02). La captura reversible preserva el valor antes de validar. Rige el primer rechazo aplicable. La SPA comunica la incertidumbre de una mutación y facilita comprobar su efecto antes de decidir otra acción. | §§3.3 y 8.1–8.2, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RN-07, RNF-01, RNF-04, CU-01–CU-09, CA-01, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15, CA-16 |
| DA-07 · Rendimiento de consulta | El p95 debe ser ≤ 2 s por tipo de lectura y para el conjunto, con 1.000 incidencias y diez sesiones. La carga orienta las proyecciones, los índices y el acceso concurrente de lectura. | RF-10, RF-11, RF-13–RF-15, RF-22, RN-07, RNF-08, CU-03, CU-06, CU-10, CA-07, CA-17, CA-18 |
| DA-08 · Calidad de uso | Los tres roles necesitan recorridos operables por teclado y errores corregibles en Chrome y Firefox estables. El desarrollador verifica los recorridos con inspección manual y pruebas de extremo a extremo (E2E), con apoyo del LLM según SC-01. | §8.1, RF-09, RF-19, RF-21, RF-22, RNF-09–RNF-11, §9.3, CU-01–CU-10, CA-19–CA-21 |
| DA-09 · Plataforma y reproducción | La evaluación exige reconstrucción desde una copia limpia, datos sintéticos y HTTPS. Un JAR integrado, PostgreSQL local y dependencias fijadas permiten reproducir el entorno. | §§1.1, 8.3 y 9.3, RF-06, RF-20, RNF-02, RNF-06, RNF-12, CA-14, CA-22 |
| DA-10 · Trazabilidad operativa | Se conservan las referencias y el historial funcional. El registro operativo reúne hechos de seguridad y administración con correlación y 90 días de retención, con acceso solo para inspección técnica. | RF-20, RF-23, RNF-04, RNF-06, RNF-07, §8.2, CA-12–CA-15 |

## 3. Arquitectura del sistema

HelpDesk adopta una arquitectura cliente-servidor. El navegador ejecuta una SPA React que utiliza `fetch` para intercambiar JSON con la API REST de Spring Boot. El backend se comunica con PostgreSQL 18 por una única fuente de datos. En desarrollo, Vite sirve la SPA y reenvía la API por loopback. En demostración, un JAR ejecutable sirve la SPA compilada y la API desde el mismo origen HTTPS. La operación técnica local prepara las bases, carga los datos sintéticos y consulta los registros permitidos.

El backend es un monolito modular. Una organización y una cola permiten compartir despliegue y confirmar los cambios entre módulos en una sola transacción relacional. Dividir la solución en servicios introduciría comunicaciones y coordinación de escrituras distribuidas. La agrupación por ámbito mantiene próximas las reglas y sus casos de uso frente a una organización de capas globales. Las capas `web`, `application`, `domain` y `persistence` se aplican dentro de cada módulo según sus responsabilidades. La presentación despacha a aplicación, que aplica las reglas del dominio y utiliza los repositorios.

**Figura 1. Arquitectura general de HelpDesk.**

```mermaid
flowchart LR
    subgraph Local["Equipo local de HelpDesk"]
        subgraph Dev["Desarrollo local · autoridad 127.0.0.1:5173"]
            DevBrowser["Navegador · SPA React"]
            Vite["Vite · SPA y proxy"]
            Api["Spring Boot · API REST y Swagger UI"]
            DevBrowser <-->|"HTTP en loopback"| Vite
            Vite <-->|"Proxy local /api/v1 · conserva Host y Origin"| Api
        end
        subgraph Demo["Demostración y evaluación · autoridad localhost:8443"]
            DemoBrowser["Navegador · SPA React"]
            App["JAR Spring Boot<br/>SPA compilada y API REST"]
            DemoBrowser <-->|"HTTPS de mismo origen · CA local confiable"| App
        end
        Db[("PostgreSQL 18 nativo<br/>Base separada por entorno")]
        Oper["Operación técnica<br/>PowerShell y psql"]
        Api <-->|"JPA y JDBC en loopback"| Db
        App <-->|"JPA y JDBC en loopback"| Db
        Oper -->|"Preparación, mantenimiento e inspección"| Db
    end
```

| Módulo o componente | Responsabilidad y colaboración |
|---|---|
| `identity` | Gestiona credenciales, cuentas, perfil y sesiones. Provee autenticación a la entrada, invoca a `tickets` para liberar incidencias abiertas al desactivar un AGENT y registra los efectos correspondientes en `audit`. |
| `catalog` | Administra categorías y ofrece el contrato de consulta y selección que usa `tickets`. Registra los cambios de catálogo en `audit`. |
| `tickets` | Gestiona cola, conversación, clasificación, responsabilidad y cierre. Obtiene los nombres vigentes de cuentas mediante un JOIN y una proyección propia. La dependencia con las cuentas se limita al esquema de datos. |
| `dashboard` | Compone recuentos por rol. Consulta `tickets` para USER y AGENT, e `identity` y `catalog` para ADMIN. |
| `audit` | Escribe y depura los eventos operativos. Usa los valores comunes y limita los datos al conjunto permitido para cada tipo de evento. |
| `common` | Proporciona el actor como valor inmutable, el reloj, las convenciones de error y las reglas de texto Unicode. Carece de dependencias hacia los módulos funcionales o la infraestructura. |
| `infrastructure/entry` | Centraliza el registro de métodos y rutas, la seguridad, el límite de la transacción y el despacho. Los casos de uso aplican los permisos sobre recursos. `infrastructure/config` compone los componentes. |

Las flechas continuas de la Figura 2 indican dependencias de código y las discontinuas, comunicación o acceso a datos en ejecución. La colaboración de escritura entre identidad e incidencias tiene un solo sentido y comparte la transacción de la desactivación.

**Figura 2. Componentes del backend.**

```mermaid
flowchart TB
    Spa["SPA React"]

    subgraph Backend["Monolito Spring Boot"]
        Web["Spring MVC · controlador API único"]
        Entry["infrastructure/entry<br/>Registro, Spring Security, CSRF y transacción"]
        Common["common<br/>Actor, errores, reloj y Unicode"]
        Identity["identity<br/>Credenciales, cuentas y sesiones"]
        Catalog["catalog<br/>Categorías"]
        Tickets["tickets<br/>Cola, conversación, asignación y cierre"]
        Dashboard["dashboard<br/>Consultas por rol"]
        Audit["audit<br/>Eventos operativos"]
        Web --> Entry
        Entry -->|"Proveedor de autenticación"| Identity
        Entry --> Tickets
        Entry --> Catalog
        Entry --> Dashboard
        Entry -->|"Rechazo o fallo"| Audit
        Entry --> Common
        Identity -->|"Contrato de liberación al desactivar"| Tickets
        Identity -->|"Acceso y cambios de cuenta"| Audit
        Catalog -->|"Cambios de catálogo"| Audit
        Tickets -->|"Selección de categoría"| Catalog
        Dashboard -->|"Panel USER y AGENT"| Tickets
        Dashboard -->|"Panel ADMIN"| Identity
        Dashboard -->|"Panel ADMIN"| Catalog
        Identity --> Common
        Catalog --> Common
        Tickets --> Common
        Dashboard --> Common
        Audit --> Common
    end

    Spa -.->|"API REST de mismo origen"| Web
    Entry -.->|"Bloqueo asesor"| Pg[("PostgreSQL 18<br/>DataSource compartido")]
    Identity -.->|"Cuenta y sesión"| Pg
    Catalog -.->|"Categorías"| Pg
    Tickets -.->|"Incidencias y JOIN de nombres vigentes"| Pg
    Audit -.->|"Eventos"| Pg
```

En el frontend, React Router organiza el acceso público, el perfil, el panel y las vistas de incidencias o administración según el rol. Las guardas esperan la restauración del perfil. Un contexto React mantiene en memoria el perfil y la prueba CSRF. El cliente API centraliza cabeceras, errores y cancelación de lecturas. El estado de formularios queda en cada pantalla, los filtros de la cola se reflejan en la URL y los datos se consultan de nuevo al regresar a la vista o confirmar una acción. El panel muestra los ceros y enlaza a los listados autorizados. Se prevén vistas por funcionalidad, controles semánticos, foco visible y errores asociados a sus campos. Los campos que lo requieren admiten la captura por escapes descrita en §5.1.

## 4. Modelo de dominio y persistencia

Las entidades funcionales son cuenta, categoría, incidencia y comentario. Una cuenta tiene un rol inmutable. Cada incidencia pertenece al USER que la creó, conserva una categoría y admite hasta un AGENT responsable. Cada comentario pertenece a una incidencia y tiene una cuenta autora. La solución definitiva es un valor de la incidencia cerrada. La sesión pertenece a una cuenta, la limitación se asocia a la clave del identificador aunque todavía no exista una cuenta y el registro operativo conserva referencias opcionales al actor y a la entidad administrativa afectada.

**Figura 3. Modelo de dominio y conceptos técnicos.**

```mermaid
classDiagram
    direction LR
    note "Los textos ordinarios excluyen U+0000 según §3.3. La credencial se persiste como derivación Argon2id."

    class Cuenta {
        <<Entidad>>
        UUID id
        String identificador
        String nombre
        Rol rol
        boolean activa
        String derivacionPHC
    }
    class Categoria {
        <<Entidad>>
        UUID id
        String nombre
        boolean activa
    }
    class Incidencia {
        <<Entidad>>
        UUID id
        String asunto
        String descripcion
        Prioridad prioridad
        Estado estado
        Instant creacion
        Instant primerInicio
        Instant cierre
        long revisionCategoria
        long revisionAsignacion
    }
    class Comentario {
        <<Entidad>>
        UUID id
        String texto
        Instant instante
    }
    class SolucionDefinitiva {
        <<Valor>>
        String texto
        Instant instanteIgualACierre
    }
    class Sesion {
        <<Técnico>>
        bytes32 huella
        Instant creacion
        Instant revocacion
        bytes32 pruebaCsrf
    }
    class LimitacionAcceso {
        <<Técnico>>
        bytes claveIdentificador
        List~Instant~ fallosRecientes
        Instant finBloqueo
    }
    class RegistroOperativo {
        <<Técnico>>
        UUID id
        Instant instante
        TipoEvento tipo
        Resultado resultado
        String operacion
        UUID correlacion
        JSON valoresPermitidos
    }
    class Rol {
        <<enumeration>>
        USER
        AGENT
        ADMIN
    }
    class Estado {
        <<enumeration>>
        NEW
        IN_PROGRESS
        CLOSED
    }
    class Prioridad {
        <<enumeration>>
        BAJA
        NORMAL
        ALTA
        CRÍTICA
    }

    Cuenta "1" <-- "0..*" Incidencia : solicitante USER
    Cuenta "0..1" <-- "0..*" Incidencia : responsable AGENT
    Categoria "1" <-- "0..*" Incidencia : categoría vigente
    Incidencia "1" *-- "0..*" Comentario : conversación
    Cuenta "1" <-- "0..*" Comentario : autor
    Incidencia "1" *-- "0..1" SolucionDefinitiva : al cerrar
    SolucionDefinitiva ..> Cuenta : autor es responsable final
    Cuenta "1" <-- "0..*" Sesion : titular
    Cuenta "0..1" <-- "0..*" RegistroOperativo : actor
    Cuenta "0..1" <-- "0..*" RegistroOperativo : cuenta afectada
    Categoria "0..1" <-- "0..*" RegistroOperativo : categoría afectada
    Cuenta ..> Rol
    Incidencia ..> Estado
    Incidencia ..> Prioridad
```

| Estado | Invariantes y transiciones |
|---|---|
| `NEW` | El alta fija propietario, prioridad explícita y fecha de creación. El ticket nace libre, con categoría activa y sin inicio, cierre ni solución. La primera asunción fija responsable e inicio de atención y pasa a `IN_PROGRESS` en la misma operación. |
| `IN_PROGRESS` | Conserva el primer inicio y puede estar libre o asignado. Liberar o desactivar al responsable retira la asignación sin alterar el estado ni las fechas. Una asunción posterior conserva el primer inicio. |
| `CLOSED` | El responsable confirma en un solo cambio la solución y el cierre. Se preservan el responsable final, la conversación y las fechas. La solución se atribuye al responsable final y su instante coincide con el cierre. El estado es terminal y de solo lectura. |

En los dos estados abiertos se admite la reclasificación por AGENT y la publicación de comentarios inmutables por el USER propietario o por un AGENT. Las propuestas de solución y las respuestas forman parte de la conversación y conservan el estado y la asignación. El responsable decide manualmente cuándo concluye la atención. Una selección nueva requiere una categoría activa. Al desactivar cuentas se preservan la propiedad, las autorías y los responsables finales. También se conservan las referencias a categorías desactivadas. Las referencias visibles se presentan con sus nombres vigentes. Propietario, asunto, descripción y prioridad quedan fijados tras el alta. El servidor genera los UUID y toma un único instante por operación, en UTC con milisegundos, preservando el orden causal de creación, primer inicio y cierre.

PostgreSQL 18 conserva siete tablas. `account`, `category`, `ticket` y `ticket_comment` representan el dominio. La solución se obtiene de `solution_text`, `responsible_id` y `closed_at` de `ticket`. `server_session`, `access_throttle` y `operational_event` conservan el estado técnico. Se usan claves primarias UUID o binarias según el concepto, claves foráneas restrictivas, unicidad de identificador y nombre de categoría también para registros inactivos y restricciones `CHECK` para dominios, fechas y forma de cada estado. Los casos de uso protegen las invariantes entre filas bajo el guardián transaccional. Los permisos de ejecución excluyen el borrado físico del dominio y limitan los comentarios a inserción y lectura.

Los índices sirven al listado por propietario y la cola general en orden de creación descendente e ID ascendente, al filtro y la liberación por responsable, y a la conversación por ticket, instante e ID ascendentes. Un índice parcial permite localizar las sesiones vigentes de una cuenta y otro por instante facilita la purga de eventos. Las consultas proyectan los campos requeridos y los paneles agregan en SQL.

**Figura 4. Modelo entidad-relación.**

```mermaid
erDiagram
    account {
        uuid id PK
        text identifier
        bytea identifier_key UK
        text name
        varchar(5) role
        boolean active
        text password_hash
    }
    category {
        uuid id PK
        text name
        bytea name_key UK
        boolean active
    }
    ticket {
        uuid id PK
        uuid owner_id FK
        text subject
        bytea subject_key
        text description
        uuid category_id FK
        bigint category_revision
        varchar(7) priority
        varchar(11) status
        uuid responsible_id FK "NULL cuando está libre"
        bigint assignment_revision
        timestamptz(3) created_at
        timestamptz(3) started_at "NULL en NEW"
        timestamptz(3) closed_at "NULL en abiertos"
        text solution_text "NULL en abiertos"
    }
    ticket_comment {
        uuid id PK
        uuid ticket_id FK
        uuid author_id FK
        text body
        timestamptz(3) posted_at
    }
    server_session {
        bytea token_hash PK
        uuid account_id FK
        timestamptz(3) created_at
        timestamptz(3) revoked_at "NULL si vigente"
        bytea csrf_token "NULL si revocada"
    }
    access_throttle {
        bytea identifier_key PK
        timestamptz(3)[] failure_times
        timestamptz(3) blocked_until "NULL si libre"
    }
    operational_event {
        uuid id PK
        timestamptz(3) occurred_at
        varchar(32) event_type
        varchar(16) outcome
        varchar(64) operation
        uuid actor_id FK "NULL si desconocido"
        uuid correlation_id
        uuid target_account_id FK "NULL si no aplica"
        uuid target_category_id FK "NULL si no aplica"
        jsonb old_value "NULL si no aplica"
        jsonb new_value "NULL si no aplica"
    }
    account ||..o{ ticket : solicita
    account |o..o{ ticket : responde
    category ||..o{ ticket : clasifica
    ticket ||..o{ ticket_comment : contiene
    account ||..o{ ticket_comment : escribe
    account ||..o{ server_session : posee
    account |o..o{ operational_event : actúa
    account |o..o{ operational_event : cuenta_afectada
    category |o..o{ operational_event : categoría_afectada
```

SC-02 excluye U+0000 de los textos ordinarios. Tras decodificar la entrada se valida la secuencia de escalares y se recortan los extremos según `White_Space`. Antes de comparar, buscar o persistir se rechaza U+0000 y se comprueban las longitudes en puntos de código. Se admiten 3–64 para el identificador de cuenta, 1–120 para nombres, 10–120 para el asunto, 20–5.000 para la descripción, 1–2.000 para comentarios y 10–2.000 para la solución. El mapeo `String` a `text` en PostgreSQL UTF-8 conserva la grafía tras recortar. ICU4J genera las claves `bytea` de identificador, nombre de categoría y asunto con plegado Unicode independiente de la configuración regional, sin normalización canónica. Las claves sustentan la unicidad, el acceso, la limitación y la búsqueda literal de subcadenas. Actualizar ICU exige revisar equivalencias y colisiones y regenerar las claves afectadas. Las contraseñas conservan su secuencia exacta, incluidos los espacios y U+0000, y se rechazan si todos sus puntos de código pertenecen a `White_Space`.

JPA con Hibernate mapea las cuatro entidades de negocio. JDBC parametrizado se reserva para sesiones, limitación, guardián, auditoría y consultas específicas. Ambos comparten el `DataSource`, la conexión transaccional y el gestor `JpaTransactionManager`. Las proyecciones se construyen dentro de la transacción. Ante una escritura masiva que eluda el contexto JPA se aplica `flush` antes de ejecutarla y `clear` después para volver a leer el estado vigente. Flyway versiona las migraciones SQL y Hibernate valida el esquema al arrancar.

Con el dominio vacío, la inicialización crea en una transacción un ADMIN activo con credencial externa y las categorías activas Software, Hardware, Accesos y Otros. Los arranques posteriores comprueban los mínimos y preservan los datos existentes. La carga sintética se ejecuta por separado. Tras un reinicio ordinario se conservan los cambios confirmados, las referencias, la conversación y la solución, las sesiones vigentes, las marcas de revocación, los bloqueos activos y los eventos operativos dentro de su plazo de retención.

## 5. Seguridad, concurrencia e interfaces

### 5.1. Seguridad

Se reutilizan los mecanismos de autenticación y autorización de Spring Security. Un proveedor específico resuelve la sesión y reconstruye el contexto de seguridad por petición, sin usar `HttpSession`. El repositorio JDBC participa directamente en la transacción que revalida la vigencia y confirma el cambio de negocio o la revocación. Esta integración da un único límite de confirmación a esos efectos. La autorización se deniega por defecto. La entrada comprueba el rol y los casos de uso aplican los permisos sobre el recurso, incluida la propiedad de USER y la responsabilidad de AGENT cuando procede.

Solo un acceso válido emite una nueva credencial opaca de 32 bytes aleatorios en Base64url canónico sin relleno. PostgreSQL conserva su huella SHA-256 única y las marcas de revocación, que impiden reutilizar la credencial después de un reinicio o reactivación. Se acepta una sola cookie canónica con huella vigente y cuenta activa. `HDSESSION` es *host-only*, con `Path=/api/v1`, `HttpOnly`, `SameSite=Strict` y `Secure` bajo HTTPS. Su persistencia de hasta 400 días está sujeta al navegador. En servidor la sesión carece de caducidad autónoma o por inactividad. La salida revoca solo la sesión presentada. Desactivar la cuenta, cambiar la contraseña propia o restablecerla revoca todas sus sesiones. El cambio y el restablecimiento conservan las asignaciones de cuentas activas. Si se revoca la sesión que inició la operación, tras confirmar se retira la cookie y se devuelve un `204` sin datos protegidos. Solo el acceso correcto y la revocación propia confirmada modifican `HDSESSION`.

Toda mutación, incluidos acceso y salida, exige el `Origin` configurado y una prueba contra la falsificación de peticiones entre sitios (CSRF) en `X-CSRF-Token`. `GET /csrf` proporciona los 32 bytes aleatorios vinculados a la sesión vigente. En el modo previo al acceso, `HDCSRF` contiene un nonce de 32 bytes y usa los mismos atributos de ámbito y protección que `HDSESSION` durante la sesión del navegador. La prueba previa es HMAC-SHA-256 con la clave de firma, sobre `helpdesk:csrf:anon:v1`, el origen canónico y el nonce codificado, separados por LF. Las pruebas se codifican en Base64url canónico sin relleno y se comparan en tiempo constante. La SPA conserva la prueba en memoria. Un controlador único con registro de métodos y rutas reutiliza las abstracciones CSRF de Spring y aplica la precedencia de §5.3. El despacho se limita a ese registro y las peticiones proceden del mismo origen.

Las contraseñas de 15 a 128 puntos de código se deserializan de JSON y se entregan completas, sin recorte ni normalización, a Argon2id con Bouncy Castle. Su secuencia UTF-8 conserva NUL, CR, LF y caracteres suplementarios. Se emplean 19 MiB, dos iteraciones, paralelismo 1 y sal aleatoria individual de 16 bytes. Se persiste únicamente el formato PHC con la derivación, sal y parámetros. El acceso y la verificación de la contraseña actual comparten contador durable por clave de identificador. El quinto fallo consecutivo dentro de una ventana móvil de 15 minutos bloquea los nuevos accesos durante 15 minutos, sin ampliar ese plazo por nuevos intentos ni revocar sesiones vigentes. Una comprobación correcta o la expiración limpia el contador según RNF-01. El acceso rechazado usa el mismo 401 para cuentas activas, inactivas e inexistentes. En el cambio propio, una contraseña actual incorrecta devuelve 422, incluido el quinto fallo, y un bloqueo ya vigente devuelve 403. Una contraseña actual correcta limpia el contador antes de validar que la nueva sea válida y distinta. La interfaz solicita confirmarla antes de enviarla. El restablecimiento administrativo revoca las sesiones incluso si la credencial coincide.

Los campos de contraseña permanecen enmascarados con `type="password"` tanto en modo literal como por escapes. El modo literal admite el texto que el control conserva. En el modo por escapes, `\\` representa una barra inversa y `\u{H…}` un escalar Unicode con uno a seis dígitos hexadecimales, hasta U+10FFFF y fuera de U+D800–U+DFFF. Los escalares que el control puede conservar también se pueden escribir literalmente. Así, `\u{0}\u{D}\u{A}\u{1F600}` conserva NUL, CR, LF y un carácter suplementario en ese orden. El cambio de modo conserva la secuencia capturada y solo vuelve al modo literal si el control puede conservarla. La interfaz indica el modo y los errores de sintaxis sin mostrar la contraseña. Antes de validar, comparar la confirmación o serializar JSON se decodifican los escapes una sola vez. Los límites en puntos de código se aplican al valor obtenido, sin truncar su representación.

La misma captura se aplica a los campos de texto ordinario cuyos controles pueden alterar caracteres, incluido el filtro por asunto. Un área multilínea admite LF directamente y usa escapes para distinguir CR y CRLF. Si el pegado literal expone caracteres que el control alteraría, se evita esa inserción y se indica el modo por escapes. El recorte y el rechazo de U+0000 en texto ordinario se aplican al valor decodificado según el dominio de §4.

Las consultas y los DTO limitan la información a la visibilidad del rol. USER recibe autorías públicas como «Solicitante» o «Soporte» y la solución atribuida a «Soporte». AGENT recibe la identidad visible de autores y responsables. El ámbito de ADMIN comprende cuentas y categorías, incluidos sus recuentos. El registro operativo conserva accesos correctos y fallidos, salidas, revocaciones, cambios de credencial y administrativos, denegaciones y fallos internos. Cada evento recoge instante, resultado, actor cuando se conoce y correlación, con la entidad y los valores administrativos permitidos cuando proceda. El registro excluye contraseñas y derivaciones, cookies, huellas e identificadores de sesión, pruebas CSRF, observaciones y texto de incidencias, comentarios y soluciones. La inspección se realiza con acceso técnico fuera de la aplicación. La limpieza al arrancar o mediante mantenimiento aplica la retención de 90 días con independencia de las sesiones, los bloqueos y los datos de negocio.

### 5.2. Concurrencia e integridad

La entrada delimita cada operación con `TransactionTemplate` en `READ COMMITTED`. Antes de leer la sesión o los recursos, la conexión transaccional adquiere el guardián de PostgreSQL, un bloqueo asesor transaccional con la clave `(10413, 1)` por base. Las lecturas toman `pg_advisory_xact_lock_shared` y pueden coexistir. Las escrituras, incluidos los cambios de identidad, la inicialización y el mantenimiento, toman `pg_advisory_xact_lock` y excluyen otras operaciones hasta confirmar o revertir. Se revalidan sesión, cuenta, autorización y precondiciones bajo el guardián. El servidor emite el resultado de éxito después del `COMMIT`.

La desactivación de un AGENT, la revocación de sus sesiones, la liberación de sus incidencias abiertas y su registro de éxito se confirman juntos. El mismo mecanismo conserva el último ADMIN activo y la última categoría activa, ordena revocaciones frente a operaciones protegidas y mantiene atómicos la asunción inicial y el cierre. Los fallos previos a confirmar revierten los efectos de negocio y se registran en una transacción posterior. Si PostgreSQL está indisponible se conserva un diagnóstico local sanitizado. Una denegación esperada puede confirmar los efectos autorizados del contador y del registro operativo.

La incidencia mantiene revisiones independientes de categoría y asignación, inicialmente en cero. Cada cambio real de categoría avanza su revisión y cada asunción o liberación avanza la de asignación. El detalle técnico emite `observation` en formato `T1.<payload>.<tag>`, que la SPA reenvía intacta en `X-Ticket-Observation`. El contenido ASCII separa mediante `:` el estado, el UUID y la revisión de categoría, el UUID del responsable o `-` y la revisión de asignación. Las revisiones se escriben en decimal canónico. La etiqueta HMAC-SHA-256 firma `helpdesk:ticket-observation:v1`, el UUID del actor, el UUID de la incidencia y el contenido ya codificado, separados por LF. El contenido y la etiqueta usan Base64url canónico sin relleno.

Reclasificar compara categoría y revisión en una incidencia abierta, aunque haya cambiado la asignación. Asumir exige que siga libre con el estado y la revisión observados. Liberar y cerrar exigen que siga vigente la asignación propia observada en `IN_PROGRESS`. La firma acredita lo observado y el servidor decide con los permisos vigentes. Si una liberación o un cierre sobre una asignación ajena carece de prueba de una intención propia previa, se devuelve 403. Si se acredita esa intención y, con los datos ya validados, la asignación cambió, se devuelve 409 incluso si el mismo AGENT volvió a asumirla.

Ante dos asunciones de la misma incidencia, solo se confirma la primera. Si el cierre confirma antes de un comentario, una reclasificación o una liberación, se rechaza la mutación incompatible. Si una categoría se desactiva antes de seleccionarla como nuevo destino, se devuelve 422. Si se seleccionó primero, se conserva la referencia. Una revocación confirmada antes de una acción protegida da 401 y, si la acción confirmó primero, se conserva su resultado. El límite local de espera de bloqueo es de cinco segundos. Su agotamiento, un interbloqueo o un fallo de serialización revierten la transacción y producen un 409 de concurrencia. Si se pierde la conexión durante `COMMIT`, el resultado puede ser incierto. Se comunica mediante 500 genérico cuando todavía es posible responder y la SPA aplica la recuperación del contrato.

La SPA usa el bloqueo `helpdesk-session` de Web Locks en modo exclusivo para coordinar la obtención de CSRF, el acceso, la salida, el cambio de contraseña y las operaciones administrativas de estado y restablecimiento de cuenta. Requiere un contexto seguro, Web Locks y persistencia de la marca. Antes de un intercambio que pueda cambiar la identidad, el coordinador relee la generación compartida, descarta intenciones obsoletas y registra la marca del intento en `localStorage`. La marca suspende el envío protegido ordinario y la aplicación de sus respuestas, incluso si el navegador ya procesó `Set-Cookie`. La marca sobrevive al cierre de la pestaña e impide iniciar otro intercambio de sesión. El coordinador solo permite los pasos del intercambio pendiente o de su recuperación.

Las peticiones protegidas ordinarias conservan la generación de su perfil verificado. El cliente toma brevemente el mismo bloqueo en modo compartido y comprueba la ausencia de marca y la coincidencia entre la generación de la petición, la compartida y la de la vista. Comprueba antes de invocar `fetch`, sin esperar la respuesta bajo el bloqueo, y repite justo antes de aplicar efectivamente cualquier resultado, incluso un 200. Si el bloqueo o el estado compartido no están disponibles, la actividad protegida sigue suspendida. Un 401 antiguo también se descarta. La publicación de la invalidez de un 401 vigente repite la comprobación bajo exclusión.

El coordinador usa `GET /me` por separado bajo el bloqueo exclusivo para restaurar o reconciliar la sesión. Durante una transición, el resultado sirve para comprobar la identidad sin publicar datos protegidos. Tras un acceso correcto se comprueba la identidad esperada antes de publicar la nueva generación. El coordinador avanza la generación al confirmar un cambio de identidad o invalidar la vista y resuelve la marca bajo la misma exclusión. Al observar la transición se ocultan los datos protegidos. Si una pestaña accede con una cuenta distinta, la vista anterior descarta toda respuesta de la generación anterior, incluso si contiene datos de la nueva cuenta. Antes de mostrar el nuevo perfil verificado se retiran el perfil, la prueba CSRF y los resultados anteriores.

Ante una salida incierta, el reintento explícito exige la misma generación, la marca y la prueba CSRF original. Si se perdió esa prueba, se comprueba la sesión presentada mediante `GET /me` y se requiere una nueva intención explícita de cerrarla antes de obtener su prueba y enviar otra solicitud de salida. Un 204 confirma la revocación y un 401 acredita la invalidez observada. Si aún pueden llegar cabeceras de un intercambio que afecte a `HDSESSION`, se mantiene la suspensión. La recuperación utiliza un contexto con cookies independientes o exige reiniciar por completo el navegador de ese perfil y comprobar la vigencia antes de reanudar.

**Figura 5. Asignación observada.**

```mermaid
sequenceDiagram
    actor A as Agente A
    actor B as Agente B
    participant API as Entrada API
    participant DB as PostgreSQL

    A->>API: GET detalle técnico asignado a A
    API->>DB: Transacción compartida y sesión vigente
    DB-->>API: IN_PROGRESS, A, revisión 1
    DB-->>API: COMMIT y liberación del guardián
    API-->>A: 200 con observación inicial opaca para A

    A->>API: Liberar con observación inicial
    API->>DB: Exclusivo, sesión y revisión actuales
    API->>DB: Quitar responsable y avanzar revisión a 2
    DB-->>API: COMMIT y liberación del guardián
    API-->>A: 200 con observación de ticket libre
    A->>API: Asumir con observación de ticket libre
    API->>DB: Exclusivo, sesión y revisión actuales
    API->>DB: Asignar a A y avanzar revisión a 3
    DB-->>API: COMMIT y liberación del guardián
    API-->>A: 200 con observación de la nueva asignación

    A->>API: Cerrar con observación inicial
    API->>DB: Exclusivo, sesión vigente, A y revisión 3
    API->>DB: Registrar denegación sin cambios de negocio
    DB-->>API: COMMIT y liberación del guardián
    API-->>A: 409 por asignación observada incompatible
    B->>API: Cerrar la asignación ajena sin intención propia verificable
    API->>DB: Exclusivo, sesión vigente y responsable A
    API->>DB: Registrar denegación sin cambios de negocio
    DB-->>API: COMMIT y liberación del guardián
    API-->>B: 403 por permiso sobre el recurso
```

**Figura 6. Desactivación y operación protegida.**

```mermaid
sequenceDiagram
    actor Admin as ADMIN
    actor Agent as AGENT
    participant Svc as Entrada y servicios de aplicación
    participant DB as PostgreSQL

    alt Primero se confirma la desactivación
        Admin->>Svc: Desactivar cuenta de AGENT
        Svc->>DB: Exclusivo, sesión ADMIN y origen compatible
        Svc->>DB: Desactivar, revocar sesiones, liberar abiertos y auditar
        DB-->>Svc: COMMIT y liberación del guardián
        Svc-->>Admin: 200 con la cuenta desactivada
        Agent->>Svc: Asumir o cerrar con cookie anterior
        Svc->>DB: Exclusivo y comprobación de sesión
        Svc->>DB: Registrar denegación sin cambios de negocio
        DB-->>Svc: COMMIT y liberación del guardián
        Svc-->>Agent: 401 por sesión revocada
    else Primero se confirma la operación protegida
        Agent->>Svc: Asumir o cerrar con observación
        Svc->>DB: Exclusivo, sesión vigente y precondiciones
        Svc->>DB: Confirmar asignación o cierre
        DB-->>Svc: COMMIT y liberación del guardián
        Svc-->>Agent: 200 con el resultado autorizado
        Admin->>Svc: Desactivar cuenta de AGENT
        Svc->>DB: Exclusivo, desactivar y revocar
        Svc->>DB: Liberar abiertos, conservar referencias CLOSED y auditar
        DB-->>Svc: COMMIT y liberación del guardián
        Svc-->>Admin: 200 con la cuenta desactivada
    end
```

**Figura 7. Cambio y restablecimiento de credencial.**

```mermaid
sequenceDiagram
    actor User as Titular
    actor Admin as ADMIN
    participant Svc as Entrada e identidad
    participant DB as PostgreSQL
    Note over Svc,DB: Argon2id recibe la contraseña exacta, incluido U+0000. PostgreSQL conserva el PHC.

    alt Restablecimiento confirmado primero
        Admin->>Svc: Restablecer credencial de otra cuenta
        Svc->>DB: Exclusivo, validar ADMIN y cuenta objetivo
        Svc->>DB: Derivación nueva, revocación global y auditoría
        DB-->>Svc: COMMIT
        Svc-->>Admin: 204
        User->>Svc: Cambiar contraseña con cookie anterior
        Svc->>DB: Exclusivo y comprobación de sesión
        Svc-->>User: 401 por sesión revocada
    else Cambio propio se evalúa primero
        User->>Svc: Presentar actual y nueva
        Svc->>DB: Exclusivo, sesión vigente y limitación compartida
        alt Bloqueo activo antes de comprobar la actual
            Svc->>DB: Conservar contador y límite y registrar denegación
            DB-->>Svc: COMMIT
            Svc-->>User: 403 ACCESO_BLOQUEADO
        else Actual correcta y nueva válida y distinta
            Svc->>DB: Limpiar contador, escribir derivación, revocar y auditar
            DB-->>Svc: COMMIT
            Svc-->>User: 204 y retirada de cookie
            Note over Admin,DB: El ADMIN con sesión independiente puede restablecer después
        else Actual incorrecta con acceso evaluable, incluido quinto fallo
            Svc->>DB: Confirmar fallo, posible bloqueo y evento
            DB-->>Svc: COMMIT
            Svc-->>User: 422 CREDENCIAL_ACTUAL_INVALIDA
        else Actual correcta y nueva inválida o igual a la vigente
            Svc->>DB: Limpiar contador y registrar denegación
            Note over Svc,DB: Se conservan la credencial vigente y las sesiones
            DB-->>Svc: COMMIT y liberación del guardián
            Svc-->>User: 422 DATOS_INVALIDOS
        end
    end
```

**Figura 8. Coordinación de sesión entre pestañas.**

```mermaid
sequenceDiagram
    actor A as Pestaña A
    actor B as Pestaña B
    participant L as Web Locks del origen
    participant M as Estado local del origen
    participant S as API HelpDesk

    alt Acceso con otra cuenta mientras A muestra la anterior
        A->>L: Tomar bloqueo compartido para una lectura ordinaria
        A->>M: Comprobar marca y generación del perfil de A
        A->>S: Iniciar GET protegido con la generación observada
        A->>L: Liberar sin esperar la respuesta
        B->>L: Obtener bloqueo exclusivo
        B->>M: Releer generación y registrar intercambio pendiente
        B->>S: GET /csrf si hace falta y POST /session con la otra cuenta
        S-->>B: 200 con nueva HDSESSION
        Note over B,S: El navegador instala la cookie antes de publicar la generación
        A->>L: Solicitar comprobación para otro envío protegido
        S-->>A: 200 tardío de la petición en vuelo
        A->>L: Solicitar comprobación antes de aplicar el 200
        Note over A,L: Con el intercambio pendiente no hay un nuevo envío ni se aplica el 200
        B->>S: GET /me coordinado bajo el bloqueo exclusivo
        S-->>B: 200 del perfil esperado para la nueva cookie
        B->>M: Avanzar generación y resolver la marca
        B->>L: Liberar tras reconciliar
        L-->>A: Conceder las comprobaciones compartidas
        A->>M: Releer marca y generación al enviar y al aplicar
        Note over A,M: Descartar el envío y el 200 de la generación anterior.<br/>Limpiar los datos al adoptar la nueva generación.
    else Salida pendiente y acceso concurrente
        A->>L: Obtener bloqueo exclusivo
        A->>M: Releer generación y registrar salida pendiente
        A->>S: GET /csrf si hace falta y DELETE /session
        B->>L: Solicitar acceso en la generación anterior
        Note over B,L: El acceso espera sin enviar una petición HTTP

        alt Respuesta completa recibida
            S-->>A: 204 con retirada de HDSESSION
            Note over A,S: El navegador procesa Set-Cookie en el intercambio
            A->>M: Resolver pendiente y avanzar generación
            A->>L: Liberar tras procesar la respuesta
            L-->>B: Conceder bloqueo
            B->>M: Releer estado y detectar intención antigua
            Note over B,M: Solo una nueva intención puede preparar un acceso
            B->>L: Liberar
        else Posible envío y cierre de pestaña o fallo de red
            Note over A,M: Sigue la marca de salida pendiente
            L-->>B: Conceder tras terminar el intercambio o documento
            B->>M: Releer marca y suspender accesos nuevos
            B->>L: Liberar sin enviar el acceso

            alt A conserva en memoria la prueba CSRF original
                A->>L: Obtener bloqueo para reintento explícito
                A->>M: Revalidar generación e intento pendiente
                A->>S: DELETE /session con la prueba original
                S-->>A: Resultado del reintento
                Note over A,S: La prueba original vincula el reintento a la sesión que se quiso revocar
                A->>L: Liberar tras procesar el intercambio
            else Se perdió la prueba CSRF original
                B->>L: Obtener bloqueo para comprobar la sesión
                B->>M: Revalidar generación e intento pendiente
                B->>S: GET /me de comprobación, sin mostrar datos protegidos
                S-->>B: 200 si la sesión presentada sigue vigente o 401 si es inválida
                B->>L: Liberar tras la comprobación
                opt Sesión vigente y nueva intención explícita de salir
                    B->>L: Obtener bloqueo para cerrar la sesión presentada
                    B->>M: Revalidar generación y estado compartido
                    B->>S: GET /csrf para la sesión presentada
                    S-->>B: Prueba de la sesión presentada
                    B->>S: DELETE /session con esa prueba
                    S-->>B: Resultado de la nueva solicitud de salida
                    B->>L: Liberar tras procesar el intercambio
                end
            end
            Note over A,S: Un 204 confirma la revocación. Un 401 solo acredita la invalidez observada.<br/>Mientras puedan llegar cabeceras tardías, la marca mantiene suspendidos los accesos.
            Note over B,M: Recuperar en un contexto con cookies independientes o reiniciar por completo<br/>el navegador de ese perfil y comprobar la vigencia antes de reanudar explícitamente.
        end
    end
```

### 5.3. API REST

La API de mismo origen agrupa 28 operaciones en 23 rutas bajo `/api/v1`. Los objetos de transferencia de datos (DTO) fijan los campos de entrada y salida por operación y rol. Los cuerpos son JSON UTF-8. Los identificadores se devuelven como UUID canónicos en minúsculas y los instantes en UTC con milisegundos y sufijo `Z`. Una lista vacía se representa con `[]`. Las respuestas incluyen `Cache-Control: no-store` y `X-Request-Id` para correlación. El archivo `openapi.yaml` contiene la especificación OpenAPI 3.1.1 para la implementación.

| Rol o ámbito | Operaciones relativas a `/api/v1` | Datos y resultados |
|---|---|---|
| Acceso público | `GET /csrf`, `POST /session` | Obtener `{token}` para el modo aplicable. Acceder con `{identifier, password}` y CSRF válido. El acceso correcto devuelve el perfil y emite una sesión. |
| Cualquier rol autenticado | `DELETE /session`, `GET /me`, `POST /me/password`, `GET /dashboard` | Cerrar la sesión presentada, consultar `{identifier, name, role}`, cambiar la credencial con `{currentPassword, newPassword}` o consultar el panel. El cambio propio confirma la revocación global. |
| USER y AGENT | `GET /categories` | Categorías activas con identificador y nombre. |
| USER, listado y alta | `GET /me/tickets`, `POST /me/tickets` | Listar incidencias propias o registrar una con `{subject, description, categoryId, priority}`. La categoría debe estar activa y la prioridad es explícita. El servidor fija propietario, estado, fechas y asignación inicial. |
| USER, detalle y conversación | `GET /me/tickets/{ticketId}`, `POST /me/tickets/{ticketId}/comments` | Consultar un ticket propio o publicar `{text}` si está abierto. |
| AGENT, cola y detalle | `GET /support/tickets`, `GET /support/responsibles`, `GET /support/tickets/{ticketId}` | Consultar todos los estados, los responsables actuales o finales de incidencias visibles y el detalle técnico. |
| AGENT, clasificación | `PUT /support/tickets/{ticketId}/category` | Reclasificar con `{categoryId}` y la observación. El nuevo destino debe estar activo. |
| AGENT, asignación | `POST /support/tickets/{ticketId}/assignment`, `DELETE /support/tickets/{ticketId}/assignment` | Asumir para sí un ticket libre o liberar su asignación vigente. Ambas operaciones llevan observación y carecen de cuerpo. |
| AGENT, conversación y cierre | `POST /support/tickets/{ticketId}/comments`, `POST /support/tickets/{ticketId}/closure` | Publicar `{text}` en un ticket abierto. Cerrar la asignación propia con `{solution}` y la observación. |
| ADMIN, cuentas | `GET /admin/accounts`, `POST /admin/accounts`, `PUT /admin/accounts/{accountId}/name`, `PUT /admin/accounts/{accountId}/status`, `POST /admin/accounts/{accountId}/password-reset` | Listar todas las cuentas, crear con `{identifier, name, role, password}`, cambiar nombre o estado, y restablecer con `{newPassword}`. El restablecimiento confirma con 204 y retira la cookie si afecta a la sesión propia. |
| ADMIN, categorías | `GET /admin/categories`, `POST /admin/categories`, `PUT /admin/categories/{categoryId}/name`, `PUT /admin/categories/{categoryId}/status` | Listar todas las categorías, crear con `{name}` y cambiar nombre o estado. |

El resumen de un ticket incluye ID, asunto, estado, prioridad y creación. El listado de soporte añade categoría y responsable. El detalle añade descripción, categoría, fechas, conversación y solución definitiva cuando existe. En el detalle, AGENT ve el responsable actual o final, las autorías identificadas y los campos `assignedToMe` y `observation`. El panel de USER cuenta sus tickets, con total y estados. El de AGENT cuenta toda la cola y añade abiertos libres y abiertos propios. El de ADMIN cuenta cuentas activas, inactivas y por rol, y categorías activas e inactivas. Los paneles incluyen ceros y actualizan los recuentos al volver a la vista.

La cola combina `status`, `priority` y `assignment` mediante AND. La asignación admite `ALL` por defecto, `UNASSIGNED`, `MINE` y `RESPONSIBLE`. Solo `RESPONSIBLE` requiere y admite `responsibleId`. Se incluyen responsables inactivos con incidencias visibles y se devuelve `[]` si el ID consultado carece de ellas. Se puede combinar el filtro con `id` exacto o con `subject` como subcadena literal con plegado Unicode. Ambas formas de búsqueda son excluyentes. Los listados se ordenan por creación descendente y, en empate, por ID ascendente. Los comentarios se ordenan por instante e ID ascendentes. La SPA codifica la secuencia decodificada de `subject` como consulta UTF-8.

Los cambios administrativos de nombre reciben `{observedName, name}` y los de estado, `{observedActive, active}`. Con un origen compatible, conservar el nombre, estado o categoría vigentes es una operación sin efecto, incluso si la categoría actual está inactiva. Las altas de cuentas, categorías, tickets y comentarios devuelven 201. El alta de un ticket incluye `Location`. Las demás respuestas de éxito con representación usan 200. Las confirmaciones de cuerpo vacío usan 204, incluida la autodesactivación permitida, que retira la cookie.

Con el guardián adquirido se aplica la primera condición de rechazo. El orden es autenticación en rutas protegidas, CSRF, permiso general, ID interpretable, visibilidad y permiso sobre el recurso, formato y datos, y finalmente precondiciones de negocio y concurrencia. El acceso inicial comprueba las credenciales tras CSRF y formato. Un 400 indica formato o ID no interpretable. El 401 indica sesión inválida o acceso rechazado. El 403 cubre permisos, CSRF o bloqueo vigente en el cambio propio. Si el cuerpo es interpretable, modificar atributos protegidos como el rol o la prioridad es una denegación de permiso. La misma respuesta 404 sirve para recursos inexistentes y no visibles. El 409 distingue las precondiciones incompatibles, los mínimos protegidos y los conflictos concurrentes, incluidos los fallos de adquisición del guardián previstos. El 422 cubre datos semánticamente inválidos, U+0000 en texto ordinario, duplicados, categoría no seleccionable y contraseña actual incorrecta. Un identificador de acceso con U+0000 recibe el 401 genérico una vez superados CSRF y formato. El 500 comunica un fallo interno. El error contiene `{code, message, correlationId, fields?}`. Los campos corregibles excluyen valores rechazados, y ninguna respuesta de error incluye secretos ni trazas internas.

Si se pierde una respuesta de mutación, se informa de la incertidumbre y se facilita consultar el listado para un alta, o el detalle o la vista administrativa correspondiente para otras acciones. El reenvío requiere una decisión explícita del usuario. La consulta previa evita deducir el resultado de una falta de respuesta. Una nueva alta o publicación puede crear otro recurso si el primer intento se confirmó. Ante un 409 confirmado se renueva la observación antes de decidir otra acción. Las operaciones que afectan a la sesión siguen la recuperación de §5.2.

## 6. Tecnologías y despliegue

| Ámbito | Selección y finalidad |
|---|---|
| Backend | Java 21 (Temurin 21.0.13.1+2 como referencia), Maven 3.9.16 con Maven Wrapper y Spring Boot 3.5.16. Spring MVC y Tomcat embebido sirven la API y la SPA. Spring Security, Hibernate y pgJDBC siguen las versiones del catálogo de Spring Boot. |
| Persistencia y datos | PostgreSQL 18, con 18.7 como referencia local, y HikariCP. Flyway 11.20.3, incluido su módulo PostgreSQL de la misma versión, aplica las migraciones. ICU4J 78.3 fija el plegado Unicode y Bouncy Castle 1.87 soporta Argon2id. |
| Frontend | Node.js 24.19.0 y npm 11.17.0 para compilar con Vite 8.4.0. La interfaz emplea React y React DOM 19.3.0, TypeScript 6.0.3, React Router 8.5.3 y Tailwind CSS 4.3.5. El CLI de shadcn 4.23.1 genera los componentes seleccionados. |
| Contrato y verificación | OpenAPI 3.1.1 y Swagger UI mediante springdoc 2.10.1. JUnit 5, Mockito y Spring Boot Test se gestionan con Spring Boot. JaCoCo 0.8.16 mide cobertura y Playwright 1.65.1 cubre recorridos E2E. |

En desarrollo, Vite sirve `http://127.0.0.1:5173` y reenvía la API a Spring Boot en `127.0.0.1:8080`, preservando `Host` y `Origin`. Swagger UI se limita a ese entorno y permite consultar la especificación versionada en modo lectura. En demostración y evaluación, Spring Boot sirve la SPA y la API desde el JAR en `https://localhost:8443`. PostgreSQL es local y usa bases independientes en UTF-8 para desarrollo, demostración e integración. Los hosts distintos separan las cookies. La demostración utiliza un almacén PKCS#12 externo con un certificado válido para `localhost` y una autoridad certificadora local cuya confianza se verifica en Chrome y Firefox.

La configuración externa distingue credenciales de migración, ejecución e inspección técnica, y aporta los datos del ADMIN inicial y el almacén TLS. Cada perfil fija `HELPDESK_ORIGIN` y valida su autoridad. Se deshabilitan CORS y la interpretación de cabeceras de reenvío. El fallback de la SPA se limita a sus rutas conocidas. `HELPDESK_SIGNING_KEY` contiene 32 bytes aleatorios en Base64url sin relleno y permanece estable tras un reinicio ordinario. Las credenciales y las claves se mantienen fuera del repositorio. El entorno de Windows requiere una contraseña inicial transportable sin U+0000. La cuenta inicial puede establecer después una contraseña con el dominio completo mediante la API.

La reproducción desde una copia limpia usa Maven Wrapper, el catálogo de Spring Boot y versiones explícitas para las dependencias fuera del catálogo. El frontend se resuelve con `npm ci` y `package-lock.json`. Los componentes generados se versionan y los estáticos compilados se empaquetan en el JAR. Flyway prepara el esquema antes de la inicialización de datos. Las cargas sintéticas usan distribución y semilla reproducibles. Estas versiones son de referencia para la implementación, en la que se comprobarán la resolución de artefactos, el arranque y las versiones efectivas de cada ensayo.

## 7. Decisiones arquitectónicas y trazabilidad

| ID | Decisión seleccionada | Justificación y consecuencia | Referencias a la ERS v1.1 |
|---|---|---|---|
| DEC-01 | SPA y API de mismo origen en un JAR con monolito modular por capas y PostgreSQL 18. | Simplifica el despliegue y permite confirmar en una transacción los efectos entre módulos. Los módulos comparten empaquetado y despliegue. | §1.1, RF-23, RNF-05, RNF-12 |
| DEC-02 | `common` para valores auxiliares y `infrastructure/entry` para seguridad y transacciones. `identity` invoca la liberación de incidencias y `tickets` proyecta nombres mediante JOIN. | Mantiene las reglas por ámbito y la dependencia de escritura en un solo sentido. El JOIN para visualizar nombres depende del esquema relacional. | RF-04, RF-07, RF-20, RNF-03 |
| DEC-03 | Spring Security y repositorio JDBC de sesiones opacas con huella durable. | La vigencia y la revocación se resuelven en la transacción de negocio. La aplicación gestiona la emisión y la revocación y conserva las huellas ya revocadas durante la demostración. | RF-01–RF-04, RF-07, RF-21, RNF-01, RNF-02 |
| DEC-04 | Entrada MVC única y comprobación CSRF según el modo de autenticación. | Aplica seguridad y validación en el orden de §5.3. La garantía depende de que todos los métodos y rutas de la API pasen por esa entrada. | §8.1, RF-01, RF-02, RF-04, RNF-02, RNF-03 |
| DEC-05 | `String` y `text` para texto ordinario, `jsonb` para auditoría y claves `bytea` con plegado ICU4J. Captura reversible y contraseña exacta en Argon2id. | SC-02 permite conservar el texto en un tipo nativo de PostgreSQL y mantiene la búsqueda literal. Una actualización de ICU exige comprobar colisiones y regenerar claves. | §§3.3 y 8.1, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RNF-01, RNF-04 |
| DEC-06 | Flyway, JPA y JDBC selectivo con una sola fuente de datos y un gestor transaccional. | Permite evolucionar el esquema y coordinar el dominio con operaciones SQL específicas. Se valida el esquema al inicio y se renueva el contexto JPA después de cambios en bloque. | RF-06, RF-20, RNF-06, RNF-12 |
| DEC-07 | Bloqueo asesor de PostgreSQL, compartido para lecturas y exclusivo para escrituras, en `READ COMMITTED`. | Establece un orden de confirmación para sesiones, mínimos e incidencias. Serializa las escrituras y las comprobaciones Argon2id bajo el bloqueo, con coste por medir bajo carga mixta. | RF-04, RF-07, RF-08, RF-23, RNF-05, CA-12 |
| DEC-08 | Revisiones independientes de categoría y asignación y observación HMAC vinculada a actor e incidencia. | Distingue falta de permiso y asignación obsoleta. El cliente reenvía un único valor opaco y el cambio de clave de firma obliga a volver a consultar el detalle. | RF-16, RF-17, RF-19, §§8.1–8.2, CA-12 |
| DEC-09 | API `/api/v1` por ámbito, comandos explícitos y OpenAPI versionado. Consulta y decisión explícita ante resultado incierto. | Facilita comprobar permisos y resultados. Repetir un alta o comentario puede crear otro recurso si el primer intento se confirmó. | RF-04, RF-09, RF-23, §8.1, RNF-03, RNF-04 |
| DEC-10 | Enrutado declarativo, contexto React y `fetch`. Web Locks en modo exclusivo para intercambios de sesión y compartido para comprobar marca y generación antes de enviar y al aplicar toda respuesta protegida. `GET /me` coordinado por separado. | Evita mezclar identidades aunque el navegador cambie la cookie antes de publicarse la generación. La marca persistente conserva la suspensión tras un cierre o un fallo de red y puede exigir recuperación. | RF-01–RF-04, RF-10, RF-15, RF-22, RNF-02, RNF-03, RNF-09, RNF-11 |
| DEC-11 | Vite y API por loopback en desarrollo, JAR con HTTPS en evaluación y PostgreSQL nativo. | Facilita el arranque reproducible y separa las cookies de ambos entornos. El certificado local requiere comprobar la confianza en los perfiles de evaluación. | §8.3, RNF-02, RNF-12 |
| DEC-12 | Inspección manual y E2E con Playwright por el desarrollador, con apoyo del LLM y datos sintéticos. | SC-01 permite repetir los recorridos de los tres roles. La evidencia se limita a la inspección y los escenarios simulados. La aceptación conserva las pruebas de teclado y compatibilidad en navegadores estables. | RNF-09–RNF-12, CA-19–CA-22, §9.3 |

La matriz vincula los requisitos y reglas de la ERS v1.1 con los componentes responsables, los casos de uso y los criterios de aceptación. Los rangos incluyen sus extremos. Las comprobaciones transversales se recogen en §8.

| Requisitos y reglas | Componentes y mecanismos responsables | Casos y criterios |
|---|---|---|
| RF-01–RF-03, RF-05, RF-21, RNF-01, RNF-02, RN-08 | `identity`, entrada transaccional y coordinador SPA. Sesión persistente, captura reversible de credenciales, CSRF, revocación y recuperación. | CU-01, CU-09 · CA-01, CA-15, CA-16 |
| RF-04, RNF-03, RN-01, RN-02 | Spring Security, casos de uso, DTO y coordinador SPA. Rol, propiedad, responsabilidad y proyecciones limitadas y separación de datos por generación verificada. | CU-01–CU-10 · CA-02 |
| RF-06–RF-08, RN-01, RN-04, RN-05, RN-08 | `identity`, `catalog`, `tickets` y `audit`. Bootstrap, unicidad, mínimos activos y efectos atómicos de las operaciones administrativas. | CU-04, CU-05 · CA-03–CA-05, CA-12 |
| RF-09–RF-12, RN-02, RN-06, RN-07 | `tickets` y vistas USER. Registro, listado propio, detalle público y comentario inmutable. | CU-02, CU-03 · CA-06, CA-10 |
| RF-13–RF-18, RF-17.1–RF-17.3, RN-03–RN-06 | `tickets`, `catalog` y vistas AGENT. Cola, filtros, selección de categoría, observaciones y conversación. | CU-06, CU-07 · CA-07–CA-10, CA-12 |
| RF-19, RF-19.1–RF-19.4, RN-03, RN-06, RN-07 | `tickets` y PostgreSQL. Solución, autor, instante, responsable final y cierre terminal atómico. | CU-07, CU-08 · CA-11, CA-12 |
| RF-20, RNF-06, RNF-07 | PostgreSQL, `tickets`, `identity` y `audit`. Estado durable, historial funcional y retención operativa. | Transversal · CA-14, CA-15 |
| RF-22 | `dashboard` y SPA. Recuentos de la generación verificada y navegación de cada rol. | CU-10 · CA-17 |
| RF-23, RNF-04, RNF-05 | `common`, entrada transaccional, módulos de negocio, restricciones SQL y captura reversible en la SPA. Dominio Unicode, precedencia, invariantes y recuperación de conflictos. | Transversal · CA-12, CA-13 |
| RNF-08 | Proyecciones de `tickets`, índices, pool JDBC y lecturas compartidas. | CU-03, CU-06 · CA-18 |
| RNF-09–RNF-11 | SPA y navegadores. Recorridos por rol, teclado, foco, errores asociados a campos e interfaz adaptada a las resoluciones exigidas. | CU-01–CU-10 · CA-19–CA-21 |
| RNF-12 | Despliegue local, compilación con dependencias fijadas, Flyway e inicialización reproducible. | Transversal · CA-22 |

## 8. Riesgos y verificación

### Evidencia disponible

La verificación documental cotejó los requisitos y criterios de la ERS v1.1 con la arquitectura, los diagramas y las 28 operaciones del contrato REST. También se comprobaron los rangos de compatibilidad declarados por las dependencias de referencia.

Los ensayos aislados comprobaron el rechazo de U+0000 en `text` de PostgreSQL 18, el plegado de ICU4J y la conservación de la contraseña exacta en JSON y Argon2id. En Chrome se observaron Web Locks entre dos pestañas, el aislamiento de una cookie entre `127.0.0.1` y `localhost` y la conservación de U+0000 al asignarlo al valor DOM de un campo. El ensayo HTTPS usó una excepción efímera de certificado y la comprobación en Firefox quedó pendiente de repetición.

En Node.js se comprobó la ida y vuelta de los 1.112.064 escalares Unicode mediante escapes, JSON y UTF-8, y la derivación Argon2id con secuencias sintéticas. Un ensayo aislado con Web Locks reprodujo la suspensión de nuevos envíos y el descarte de respuestas obsoletas en un cambio de identidad simulado.

### Comprobaciones pendientes sobre el producto

Las pruebas unitarias cubrirán los dominios, las transiciones y las ventanas temporales con un reloj controlado. Las pruebas de integración comprobarán el contrato HTTP, los permisos, la persistencia y el orden de confirmación en una base PostgreSQL 18 aislada. Los ensayos de extremo a extremo cubrirán los recorridos y la coordinación entre pestañas.

| Riesgo | Comprobación prevista |
|---|---|
| Integración de Spring Security, CSRF y entrada transaccional | Verificar primero acceso, consulta, salida y revocación global en una integración sobre PostgreSQL 18. Comprobar la precedencia con errores simultáneos, los dos modos CSRF y que alias, métodos alternativos y reenvíos quedan fuera de los casos de uso. |
| Atomicidad, persistencia y coste del guardián | Forzar ambos órdenes de las carreras de CA-12 con conexiones independientes. Inducir fallos antes de confirmar y comprobar los efectos tras pérdida de respuesta y reinicio. Medir aparte el coste de serializar las escrituras y las verificaciones Argon2id. |
| Sesión entre pestañas y compatibilidad de Web Locks | En Chrome y Firefox estables, detener el acceso de la segunda pestaña tras instalar su cookie y antes de publicar la generación. Verificar que la primera no envía nuevas peticiones protegidas ni aplica respuestas en vuelo, incluidos 200 durante y después de la transición y un 401 de la generación anterior. Comprobar `GET /me` coordinado, separación de los datos de las dos cuentas y recuperación ante cierre o pérdida de red (CA-01, CA-02, CA-17 y CA-21). |
| Confianza TLS | Verificar la cadena, el nombre `localhost` y el acceso HTTPS sin avisos en los perfiles reales de ambos navegadores. |
| Captura de texto y contraseñas Unicode | En Chrome y Firefox estables, comprobar la captura literal y por escapes, el enmascaramiento por teclado y pegado, la confirmación decodificada y la secuencia exacta desde el control hasta JSON y Argon2id. Cubrir NUL, CR, LF, CRLF y suplementarios en alta, acceso, cambio y restablecimiento. Verificar el rechazo de variantes y que el texto ordinario conserva CR y LF donde proceda, rechaza U+0000 y respeta la precedencia HTTP (CA-01, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15, CA-16 y CA-19–CA-21). |
| Dependencias y fin del soporte abierto de Spring Boot 3.5 | Resolver las dependencias y verificar compilación, Flyway, arranque y suites sobre las versiones efectivas. Spring Boot 3.5.16 cierra las publicaciones OSS de la rama. El entorno de evaluación es local y el mantenimiento de la base se tratará en la revisión arquitectónica si cambian las restricciones. |
| Reproducibilidad | Reconstruir desde una copia limpia el entorno, el esquema y la carga sintética, y ejecutar la aplicación y las pruebas con configuración y credenciales externas (CA-22). |

El **ensayo obligatorio de RNF-08 y CA-18** utiliza 1.000 incidencias sintéticas con los tres estados, las cuatro prioridades, incidencias asignadas y libres y comentarios. Se fijan distribución y semilla. Cada una de tres ejecuciones independientes en el mismo entorno usa diez sesiones concurrentes, cuatro USER y seis AGENT, excluye 30 peticiones de calentamiento por tipo y mide al menos 200 listados y 200 detalles con reparto 50/50 y sin pausas artificiales. Se mide desde el envío hasta la recepción completa. El p95 por rango más próximo (techo de 0,95 × n) debe ser ≤ 2 s para listados, detalles y el conjunto en cada ejecución. Se registran CPU y núcleos, RAM, sistema, versiones, red, herramienta de carga, datos, muestras, percentiles y errores. Fallos de conexión, tiempos agotados y respuestas HTTP no satisfactorias constituyen incumplimientos.

El **ensayo diagnóstico de carga mixta de DEC-07** combina listados y detalles con accesos, altas, comentarios, asunciones, liberaciones y escrituras administrativas. Registra mezcla, concurrencia, latencia por familia, espera por el guardián, duración de la exclusión, conflictos y resultados inciertos. Cuantifica el coste de la serialización bajo escrituras. La aceptación del rendimiento se determina mediante el ensayo de RNF-08 y CA-18.

La **evaluación de usabilidad de SC-01, RNF-09 y CA-19** se realizará con inspección manual y pruebas funcionales E2E de Playwright. El desarrollador será el único evaluador, con apoyo del LLM, en un entorno local, aislado y reproducible con datos exclusivamente sintéticos. Simulará los siguientes recorridos.

| Rol simulado | Recorrido crítico |
|---|---|
| USER | Registrar, consultar y comentar una incidencia. Localizar una cerrada y consultar su solución. |
| AGENT | Localizar por filtros, cambiar la categoría, asumir, responder y cerrar. Liberar otra incidencia propia. |
| ADMIN | Crear una cuenta y crear y renombrar una categoría. |
| Los tres roles | Consultar el panel, cambiar la contraseña propia y acceder de nuevo. |

Se comprobará la finalización de los recorridos, la comprensión de los controles y la posibilidad de identificar y corregir los errores. La evidencia de CA-19 se limita a la inspección y los escenarios simulados. CA-20 se comprueba manualmente en Chrome y Firefox con teclado, foco visible y ordenado, etiquetas y errores asociados a los campos. CA-21 exige completar los recorridos en Chrome y Firefox estables, a 1280×720 y 1920×1080 píxeles CSS, conservando el acceso al contenido y a los controles esenciales. Para cada comprobación de aceptación se registrarán el criterio, el entorno y las versiones, el método, el resultado esperado y observado, la evidencia y el estado. En usabilidad se documentarán además el rol, el escenario, las incidencias y las correcciones.
