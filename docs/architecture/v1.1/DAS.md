# Documento de arquitectura software de HelpDesk

## 0. Control documental

| Campo | Valor |
|---|---|
| Versión | 1.1 |
| Estado | Línea base arquitectónica vigente, aprobada y congelada mediante SC-03. |
| Fecha efectiva | 02/12/2026 |
| Línea base de requisitos | ERS v1.2 |
| Contrato REST | OpenAPI 1.2.0 |

## 1. Introducción

HelpDesk es una aplicación web para gestionar las incidencias de soporte técnico de una organización. Los solicitantes registran problemas y consultan su evolución. Los técnicos trabajan sobre una cola común, se hacen cargo de las incidencias y registran la solución definitiva. La administración mantiene las cuentas y las categorías que permiten prestar el servicio.

La arquitectura distribuye estas responsabilidades entre la interfaz, el servidor y la base de datos. El sistema se ha diseñado para una demostración académica local con datos sintéticos y una única instancia de la aplicación. La implementación y la aceptación del producto corresponden a las fases posteriores.

## 2. Drivers arquitectónicos

### 2.1. Funciones que condicionan el diseño

El acceso de los tres roles depende de una sesión que el servidor pueda validar e invalidar. Cada operación utiliza el ámbito autorizado del actor. Estas necesidades determinan la separación de las vistas de solicitante, soporte y administración, así como la forma de consultar y devolver los datos (DA-01 y DA-02).

La atención conserva la conversación, el responsable y el resultado final. Asumir una incidencia y cerrarla producen cambios relacionados que deben confirmarse juntos. La desactivación de un técnico enlaza el mantenimiento de cuentas con la liberación de sus incidencias abiertas. La protección de los últimos elementos activos y las operaciones concurrentes condicionan dónde se comprueban las reglas y cómo se delimitan las transacciones (DA-03 a DA-05).

### 2.2. Atributos de calidad

La validación y las respuestas de error deben permitir corregir datos sin exponer información protegida (DA-06). Las consultas habituales de listado y detalle tienen un objetivo de percentil 95 igual o inferior a dos segundos con 1.000 incidencias sintéticas y diez usuarios concurrentes. Por ello, las consultas se definen en función del ámbito y de los campos que necesita cada vista (DA-07).

Las tareas principales deben poder completarse con controles comprensibles, accesibles con teclado y utilizables en Chrome y Firefox (DA-08). La recuperación de las incidencias, sus referencias y su historial después de un reinicio exige persistir los datos confirmados. El diagnóstico de errores y cambios administrativos se apoya en los registros técnicos (DA-10).

### 2.3. Restricciones

El alcance de una sola organización, una cola de soporte y una instancia local permite utilizar un único despliegue. La reconstrucción debe partir de una copia limpia, con datos sintéticos y credenciales externas al repositorio. La demostración y la evaluación emplean HTTPS (DA-09). Java, Spring Boot y PostgreSQL forman la base del servidor, y React y TypeScript, la de la interfaz.

## 3. Arquitectura general del sistema

El navegador actúa como cliente de la aplicación. Ejecuta una aplicación de página única (SPA) que representa las vistas y utiliza la API REST para leer o modificar los recursos autorizados. Spring Boot aloja la API y sirve la compilación de la SPA desde el mismo origen durante la demostración. PostgreSQL conserva los datos de negocio y el contenedor Tomcat mantiene las sesiones HTTP durante la ejecución de la aplicación.

El backend se organiza como un monolito modular. Las funcionalidades se distribuyen en componentes con responsabilidades diferenciadas y se despliegan juntas. Una sola base de datos facilita las transacciones que afectan a varios componentes, como desactivar una cuenta de soporte y liberar sus incidencias. El estilo se adapta a una cola común y reduce el número de procesos que deben instalarse y mantenerse.

**Figura 1. Arquitectura general del sistema**

```mermaid
flowchart LR
    U["USER · Solicitante"] --> SPA
    A["AGENT · Soporte"] --> SPA
    D["ADMIN · Administración"] --> SPA
    subgraph Navegador["Navegador de escritorio"]
        SPA["SPA React y TypeScript"]
    end
    subgraph Local["Equipo local de evaluación"]
        App["JAR Spring Boot<br/>SPA, API REST y Swagger UI<br/>Sesiones HTTP en Tomcat"]
        DB[("PostgreSQL 18<br/>Datos de negocio")]
        Log["Registro técnico"]
        App -->|"JPA y Flyway"| DB
        App -->|"SLF4J y Logback"| Log
    end
    SPA -->|"HTTPS de mismo origen<br/>Cookie JSESSIONID y CSRF en mutaciones"| App
```

El diagrama sitúa los tres roles en el navegador y muestra el intercambio por HTTPS con la aplicación, la persistencia de negocio y la salida de los registros técnicos.

## 4. Componentes del sistema y sus relaciones

### 4.1. Aplicación web

React Router organiza los recorridos de acceso, perfil, panel e incidencias o administración según el rol. React Context conserva el perfil y el estado autenticado de la pestaña. Los formularios y los filtros mantienen su estado local. Un cliente HTTP común envía las peticiones del mismo origen, añade el token CSRF a las mutaciones y presenta las respuestas de la API.

Al iniciar la SPA se consulta el perfil a través de `GET /me`. Si el servidor devuelve un 401 de sesión, se descartan el perfil y los datos de las vistas protegidas y se solicita un nuevo acceso. Cuando un rechazo CSRF deja dudas sobre la sesión, se comprueba de nuevo el perfil antes de pedir otro token. Un 409 permite actualizar el recurso antes de decidir otra acción. Si se pierde la respuesta de una mutación, la interfaz informa de la incertidumbre y ofrece consultar el estado antes de un nuevo envío explícito. Las pestañas comparten las cookies del origen y pueden mostrar estados distintos hasta volver a consultar el servidor.

### 4.2. Servidor

Spring Security comprueba la sesión, CSRF y el rol general. Los controladores de Spring MVC reciben las peticiones, convierten los datos de entrada y aplican la validación. Los servicios realizan las comprobaciones de negocio y delimitan las transacciones. Los repositorios JPA acceden a PostgreSQL y las respuestas se construyen con DTO, objetos de transferencia de datos que exponen únicamente los campos autorizados.

Identidad y cuentas se encargan del perfil, las credenciales, el acceso y la revocación. Catálogo mantiene las categorías y ofrece las activas para selección. Incidencias gestiona el alta, las consultas de USER y AGENT, la conversación, la clasificación, la responsabilidad y el cierre. Al crear o reclasificar una incidencia consulta el catálogo y, en las operaciones de responsabilidad, comprueba la cuenta activa del técnico.

Administración ofrece el mantenimiento de cuentas y categorías. Su servicio de cuentas coordina con identidad y con incidencias la desactivación de un técnico. El panel reúne recuentos del componente correspondiente a cada rol. Para USER son los de sus incidencias. Para AGENT corresponden a la cola y a las incidencias abiertas propias o libres. Para ADMIN se limitan a cuentas y categorías.

**Figura 2. Componentes del backend**

```mermaid
flowchart TB
    Spa["SPA"] --> Security["Spring Security<br/>Sesión, CSRF y roles"]
    Security --> MVC["Controladores Spring MVC<br/>DTO, validación y errores"]
    MVC --> I["Identidad y cuentas<br/>Acceso, perfil y credenciales"]
    MVC --> C["Catálogo<br/>Categorías activas"]
    MVC --> T["Incidencias<br/>Cola, atención y cierre"]
    MVC --> A["Administración<br/>Cuentas y categorías"]
    MVC --> D["Panel<br/>Recuentos por rol"]
    A --> I
    A --> C
    A -->|"Liberar abiertas al desactivar"| T
    T -->|"Cuenta técnica activa"| I
    T -->|"Categoría seleccionable"| C
    D --> I
    D --> C
    D --> T
    I --> JPA["Repositorios JPA"]
    C --> JPA
    T --> JPA
    JPA --> DB[("PostgreSQL")]
```

La entrada común aplica los controles web y delega en los servicios de cada ámbito. Las relaciones muestran qué componentes colaboran para resolver una operación y cuáles acceden a la persistencia.

## 5. Interfaz del sistema mediante API REST

La API comunica la interfaz web con el backend. Utiliza la base `/api/v1` y cuerpos JSON en UTF-8. Las referencias a recursos se representan mediante UUID y las fechas se intercambian en UTC con sufijo Z. Los listados sin resultados devuelven un array vacío. El contrato comprende 22 rutas y 27 operaciones.

`GET` se emplea para las consultas. `POST` registra incidencias, comentarios y otros recursos o ejecuta acciones como asumir, cerrar y cambiar una contraseña. `PUT` actualiza atributos como la categoría de una incidencia o el nombre y estado de una cuenta. `DELETE` cierra la sesión o retira la asignación propia de un técnico. Las altas y los comentarios devuelven el recurso creado. La salida, el cambio de contraseña propia y el restablecimiento administrativo confirmados devuelven 204. Las respuestas API se sirven sin caché.

**Acceso, perfil y panel.** `GET /csrf` proporciona el token que acompaña a las peticiones que cambian estado. `/session` permite iniciar o cerrar sesión. `/me` devuelve el perfil propio y `/me/password` permite cambiar la contraseña. `/dashboard` devuelve los recuentos del rol y `/categories` ofrece a USER y AGENT las categorías activas para selección.

**Incidencias propias y soporte.** `/me/tickets` comprende el alta, el listado propio, el detalle y los comentarios. `/support/tickets` ofrece a AGENT la cola, el detalle técnico y las acciones de atención. La cola combina estado, prioridad y asignación mediante AND. La asignación distingue todos, propios y sin asignar. La búsqueda utiliza un ID exacto o una subcadena literal del asunto. Reclasificar, asumir, liberar y cerrar reciben la versión del detalle técnico mediante el parámetro `version`.

**Administración.** Las operaciones bajo `/admin/accounts` permiten consultar y crear cuentas, cambiar su nombre o estado y restablecer la contraseña de otra cuenta. La autodesactivación está prohibida. Bajo `/admin/categories` se consultan y crean categorías y se cambian su nombre o estado. La autorización se comprueba en el servidor, con independencia de los controles que presente el navegador.

Los errores devuelven un código, un mensaje y, cuando se puede corregir la entrada, los campos afectados. Los mensajes excluyen secretos, datos no autorizados y trazas internas. Si una petición presenta varios defectos, el rechazo depende del control que la detenga. Para USER, el control de visibilidad devuelve el mismo 404 ante una incidencia ajena o inexistente.

| HTTP | Significado |
|---|---|
| 400 | Petición o datos inválidos. |
| 401 | Sesión autenticada ausente o inválida, o credenciales de acceso rechazadas. |
| 403 | Permiso o control de seguridad rechazado. |
| 404 | Recurso principal inexistente o fuera del ámbito visible. |
| 409 | Conflicto con el estado, la versión o una regla de negocio. Incluye duplicados, mínimos activos y categorías nuevas no disponibles. |
| 500 | Error interno genérico. |

## 6. Modelo de dominio y persistencia

### 6.1. Entidades y ciclo de vida

El modelo reúne cuatro entidades. **Cuenta** identifica al actor y conserva su nombre, rol, estado activo y derivación de la contraseña. **Categoría** clasifica las incidencias y puede desactivarse para futuras selecciones. **Incidencia** conserva un solicitante, una categoría y como máximo un responsable, además del asunto, descripción, prioridad, estado y fechas. **Comentario** enlaza una incidencia con su autor y conserva el texto y el instante de publicación.

El identificador de acceso y el rol de una cuenta se fijan en el alta. La incidencia conserva al solicitante y la prioridad elegida al crearla. Cuentas y categorías pueden desactivarse y siguen disponibles como referencias de los registros de negocio. La aplicación conserva las entidades sin ofrecer su borrado físico.

**Figura 3. Entidades del dominio**

```mermaid
classDiagram
    direction LR
    class Cuenta {
        identificador
        nombre
        rol
        activa
    }
    class Categoria {
        nombre
        activa
    }
    class Incidencia {
        asunto
        descripcion
        prioridad
        estado
        creacion
        primerInicio
        cierre
        solucionDefinitiva
    }
    class Comentario {
        texto
        instante
    }
    Incidencia "*" --> "1" Cuenta : solicitante
    Incidencia "*" --> "0..1" Cuenta : responsable actual o final
    Incidencia "*" --> "1" Categoria : clasificacion
    Incidencia "1" *-- "0..*" Comentario : conversacion
    Comentario "*" --> "1" Cuenta : autor
```

El modelo muestra la diferencia entre el solicitante y el responsable de una incidencia, así como la relación de los comentarios con sus autores.

Una incidencia se crea en NEW sin responsable. En su primera asunción se registran el responsable y el inicio de la atención y se pasa a IN_PROGRESS. En este estado puede quedar libre y volver a asignarse sin perder la fecha inicial. El responsable cierra la incidencia cuando concluye la atención. La solución queda integrada en CLOSED y su autor y fecha se obtienen del responsable final y del cierre. Los comentarios y la solución son inmutables. Una categoría o una cuenta desactivada conserva sus referencias y puede mostrarse con su nombre vigente.

**Figura 4. Ciclo de vida de una incidencia**

```mermaid
stateDiagram-v2
    [*] --> NEW: Crear
    NEW --> NEW: Comentar o clasificar
    NEW --> IN_PROGRESS: Asumir
    IN_PROGRESS --> IN_PROGRESS: Comentar, clasificar, liberar, asumir si libre o desactivar responsable
    IN_PROGRESS --> CLOSED: Resolver y cerrar
```

La figura separa los cambios de estado de las acciones que mantienen el estado. CLOSED es terminal y la liberación mantiene IN_PROGRESS.

### 6.2. Organización de los datos

Cada entidad se identifica mediante una clave primaria y las relaciones se conservan mediante claves foráneas. Las restricciones del esquema garantizan los campos obligatorios, la unicidad de identificadores y nombres de categoría y las combinaciones válidas de estado, responsable, fechas y solución. Los servicios comprueban las reglas entre entidades, entre ellas el rol del responsable, el estado activo de una categoría y los mínimos de cuentas y categorías activas.

**Figura 5. Modelo entidad-relación**

```mermaid
erDiagram
    CUENTA ||--o{ INCIDENCIA : solicita
    CUENTA o|--o{ INCIDENCIA : atiende
    CATEGORIA ||--o{ INCIDENCIA : clasifica
    INCIDENCIA ||--o{ COMENTARIO : contiene
    CUENTA ||--o{ COMENTARIO : escribe

    CUENTA {
        uuid id PK
        text identificador "único según la comparación"
        text nombre
        text rol
        boolean activa
        text derivacion
    }
    CATEGORIA {
        uuid id PK
        text nombre "único según la comparación"
        boolean activa
    }
    INCIDENCIA {
        uuid id PK
        uuid solicitante_id FK
        uuid categoria_id FK
        uuid responsable_id FK "opcional, final en CLOSED"
        text asunto
        text descripcion
        text prioridad
        text estado
        instant creacion
        instant primer_inicio
        instant cierre
        text solucion_definitiva
        int version "gestionada por JPA"
    }
    COMENTARIO {
        uuid id PK
        uuid incidencia_id FK
        uuid autor_id FK
        text texto
        instant instante
    }
```

El esquema muestra los datos que persisten en PostgreSQL. La versión de la incidencia permite coordinar sus escrituras, incluida la incorporación de comentarios.

PostgreSQL 18 utiliza UTF-8. El identificador de acceso admite de 3 a 64 caracteres ASCII entre letras, dígitos, punto, guion y guion bajo. Para la comparación de identificadores y nombres de categoría se convierte el texto a minúsculas mediante `lower` y la colación `pg_c_utf8`. La búsqueda por asunto aplica la misma convención a una subcadena literal. Se conservan los acentos y la grafía de presentación.

Los límites de texto se cuentan en puntos de código. En los textos de negocio se comprueban antes y después de retirar espacios, tabulaciones y saltos de línea exteriores. Se rechazan las secuencias Unicode mal formadas y U+0000 antes de usar el valor. La contraseña se conserva íntegra para su comprobación. El servidor fija y almacena los instantes en UTC. El listado de incidencias se ordena de la más reciente a la más antigua y la conversación, de la más antigua a la más reciente. Los empates se ordenan por ID ascendente.

JPA mapea las cuatro entidades y Flyway aplica las migraciones. Las consultas y las proyecciones seleccionan los datos necesarios para el rol. Puede utilizarse SQL específico cuando una restricción o consulta no se exprese con claridad mediante JPA. Una base vacía se inicializa con un ADMIN activo y con Software, Hardware, Accesos y Otros como categorías activas. La carga sintética de evaluación se prepara aparte.

## 7. Seguridad del sistema

### 7.1. Autenticación y sesiones

La autenticación utiliza los mecanismos de Spring Security sobre las sesiones HTTP del contenedor. Al aceptarse las credenciales se renueva el identificador de la sesión, se retira el token CSRF anterior y se registra la sesión autenticada. El controlador de acceso utiliza el gestor de autenticación de Spring Security e invoca la estrategia de sesión. El contexto autenticado se guarda en el repositorio de seguridad de la cadena.

La sesión caduca tras 30 minutos de inactividad. Su identificador opaco se transporta exclusivamente mediante la cookie `JSESSIONID`, limitada al host que la emite y a `/api/v1`. Se aplican HttpOnly y SameSite=Lax y, bajo HTTPS, Secure. El cierre de sesión invalida la sesión actual, limpia el contexto y retira su cookie. Las demás sesiones de la cuenta conservan su vigencia.

Spring Security registra las sesiones por identidad de cuenta mediante `SessionRegistryImpl`. `HttpSessionEventPublisher` permite retirar las entradas cuando una sesión se destruye o caduca. Al confirmar una desactivación, un cambio de contraseña o un restablecimiento se marcan como expiradas las sesiones de la cuenta antes de comunicar el éxito. Cuando `ConcurrentSessionFilter` detecta una sesión marcada, interrumpe la petición, invalida la sesión en el contenedor, retira la cookie y devuelve 401. El cambio propio invalida también en esa respuesta la sesión utilizada. La reactivación exige autenticarse de nuevo. Las peticiones que ya superaron el control de sesión siguen las reglas transaccionales de su operación.

### 7.2. Credenciales y CSRF

La contraseña se deriva con Argon2id y sal aleatoria individual de al menos 16 bytes, con al menos 19 MiB de memoria, dos iteraciones y paralelismo 1. Las contraseñas de 15 a 128 puntos de código se comprueban con su secuencia exacta, incluidos los espacios exteriores. Una contraseña formada solo por espacios en blanco se rechaza.

La limitación de intentos se mantiene en memoria con claves de cuentas conocidas. El quinto fallo consecutivo bloquea durante quince minutos. Se utilizan contadores independientes para el acceso y la verificación de la contraseña actual. Una comprobación correcta o el uso del contador una vez expirado permite limpiarlo. Los rechazos de acceso tienen el mismo mensaje para credenciales incorrectas y cuentas inexistentes, inactivas o bloqueadas.

La protección frente a CSRF utiliza el repositorio de token de sesión de Spring Security. `GET /csrf` puede preparar el token antes de la autenticación. La SPA lo conserva en memoria y lo envía en `X-CSRF-TOKEN` con las mutaciones, incluido el acceso y la salida. Después de autenticar o cerrar sesión se solicita un nuevo token. Los manejadores de seguridad escriben directamente el estado y la respuesta JSON de error, incluido el 403 de CSRF.

### 7.3. Autorización, privacidad y registro

Los permisos generales se comprueban en la cadena de seguridad. Las comprobaciones de propiedad, responsabilidad y estado se aplican en los servicios. Las consultas de USER se limitan a la cuenta propietaria. Los comentarios públicos muestran la autoría como «Solicitante» o «Soporte» y la solución se atribuye a «Soporte». La proyección pública excluye la identidad de los técnicos, la asignación y los metadatos de versión. AGENT puede consultar el responsable y las autorías identificadas de la conversación. ADMIN accede a cuentas y categorías y a sus recuentos.

SLF4J y Logback registran accesos fallidos, eventos relevantes de seguridad, errores internos y cambios administrativos confirmados. El éxito se registra después del commit y de aplicar los efectos sobre las sesiones cuando correspondan. Los registros excluyen contraseñas, derivaciones, cookies, tokens, cuerpos de petición y contenido privado de las incidencias.

## 8. Integridad y concurrencia

### 8.1. Escrituras sobre una incidencia

Una transacción reúne los cambios de cada operación de negocio. Asumir desde NEW guarda la asignación, el estado y el primer inicio de atención. Cerrar guarda la solución, el responsable final y la fecha con el estado CLOSED. Si la escritura falla, se revierten los cambios de la operación.

JPA mantiene una versión de la incidencia mediante `@Version`. Las acciones de soporte que dependen del detalle contrastan la versión recibida con la vigente después de considerar los permisos y las reglas de negocio. La versión sirve para detectar acciones obsoletas. JPA comprueba también que la entidad no haya cambiado entre la lectura y la escritura. Un conflicto se comunica con 409 para que el usuario pueda renovar el detalle.

**Figura 6. Asunción concurrente de una incidencia**

```mermaid
sequenceDiagram
    actor A as Agente A
    actor B as Agente B
    participant API as Servicio de incidencias
    participant DB as PostgreSQL

    A->>API: Consultar detalle
    API-->>A: NEW libre, versión 0
    B->>API: Consultar detalle
    API-->>B: NEW libre, versión 0
    par Asunción de A
        A->>API: Asumir con version=0
        API->>DB: Actualizar si sigue en versión 0
    and Asunción de B
        B->>API: Asumir con version=0
        API->>DB: Actualizar si sigue en versión 0
    end
    Note over API,DB: Ejemplo con A como ganador
    DB-->>API: Commit con A, IN_PROGRESS e inicio
    API-->>A: 200 con nueva versión
    DB-->>API: Versión no vigente para B, rollback
    API-->>B: 409, actualizar el detalle
```

Dos técnicos intentan asumir la misma incidencia libre. Solo una escritura confirma la asignación y el inicio de atención. La otra recibe un conflicto.

Un comentario se almacena como una entidad dependiente. Para coordinarlo con el cierre, su transacción incrementa también la versión de la incidencia mediante `OPTIMISTIC_FORCE_INCREMENT`. Si se confirma antes que el cierre, el cierre que partía de la versión anterior debe actualizar el detalle. Si la incidencia ya ha cambiado o está cerrada, el comentario incompatible se revierte o se rechaza. Solo el responsable autorizado puede registrar la solución definitiva.

### 8.2. Coordinación con cuentas y categorías

Al asumir, liberar o cerrar se bloquea primero la fila de la cuenta técnica y se comprueba que sigue activa. La desactivación del mismo técnico adquiere ese bloqueo y libera sus incidencias abiertas en la transacción que cambia el estado de la cuenta. Las incidencias cerradas mantienen sus referencias finales. Para seleccionar una categoría nueva se bloquea su fila y se comprueba que está activa. Cambiar su estado adquiere el mismo bloqueo. Si se mantiene la categoría de la incidencia, se conserva su referencia sin efectuar una nueva selección.

**Figura 7. Desactivación de un técnico responsable**

```mermaid
sequenceDiagram
    actor Admin as ADMIN
    participant S as Servicio de administración
    participant DB as PostgreSQL
    participant Ses as Sesiones Spring Security
    Admin->>S: Desactivar cuenta AGENT
    S->>DB: Bloquear la cuenta y comprobar el estado
    S->>DB: Desactivar y liberar incidencias abiertas
    Note over S,DB: Una transacción, referencias CLOSED intactas
    alt Cambios confirmados
        DB-->>S: Commit
        S->>Ses: Marcar las sesiones del AGENT como expiradas
        S-->>Admin: 200 con estado inactivo
        Note right of Ses: El filtro invalida el siguiente acceso con esos ID
    else Conflicto de negocio o versión
        DB-->>S: Rollback
        S-->>Admin: 409 para consultar y decidir de nuevo
    end
```

El cambio de estado y las liberaciones se confirman juntos. Las sesiones se marcan como expiradas después del commit. Si la transacción se revierte, se conserva el estado anterior.

Se utiliza el aislamiento ordinario READ COMMITTED. Un monitor local de identidad serializa la publicación final de una autenticación con las escrituras de estado o credenciales y el marcado de sesiones posterior al commit. Antes de registrar una sesión se comprueba que la cuenta sigue activa, conserva la derivación verificada y puede acceder según la limitación vigente. Las comprobaciones costosas de Argon2id se preparan fuera del monitor. Un monitor propio del catálogo serializa los cambios de estado de categorías. Dentro de cada transacción de estado se comprueba el mínimo activo correspondiente. Las lecturas quedan fuera de estos tramos de serialización.

**Figura 8. Cambio de contraseña propia**

```mermaid
sequenceDiagram
    actor Usuario as Cuenta autenticada
    participant S as Identidad
    participant DB as PostgreSQL
    participant Ses as Sesiones Spring Security
    Usuario->>S: Cambiar contraseña con CSRF
    S->>S: Comprobar límite y contraseña actual
    S->>DB: Verificar credencial vigente y guardar nueva derivación
    alt Cambio confirmado
        DB-->>S: Commit
        S->>Ses: Expirar todas las sesiones e invalidar la actual
        S-->>Usuario: 204 y retirada de la cookie
        Note over Usuario,Ses: El acceso posterior requiere la nueva contraseña
    else Conflicto al aplicar el cambio
        DB-->>S: Rollback
        S-->>Usuario: 409 de conflicto
    end
```

La escritura confirma la nueva derivación tras comprobar que la credencial verificada sigue vigente. La revocación y la retirada de la cookie se aplican una vez confirmado el cambio.

## 9. Tecnologías y despliegue

El backend utiliza Java 21 y Spring Boot 3.5. Spring MVC recibe las peticiones, Spring Security 6.5 aplica los controles de acceso y Hibernate 6.6 proporciona el mapeo JPA. Tomcat sirve la aplicación y gestiona las sesiones HTTP. Maven Wrapper reproduce la construcción y el catálogo de Spring Boot permite fijar las dependencias compatibles. El codificador Argon2id utiliza el proveedor Bouncy Castle.

React y TypeScript se emplean para construir las vistas por rol. Vite compila la SPA, y Tailwind CSS y shadcn/ui facilitan el uso de controles coherentes. PostgreSQL 18 conserva los datos y Flyway versiona el esquema. OpenAPI documenta el contrato y Swagger UI permite consultarlo.

En desarrollo, Vite puede usar un proxy de mismo origen hacia Spring Boot por loopback. En la demostración, un JAR sirve la SPA y la API bajo HTTPS con un certificado local confiable. PostgreSQL se instala localmente. La reconstrucción documentará las dependencias resueltas, el archivo de bloqueo de npm, las migraciones, la credencial inicial externa, el certificado y la carga sintética.

## 10. Decisiones arquitectónicas

| Decisión | Alternativas consideradas | Selección y consecuencia |
|---|---|---|
| DEC-01 · Estilo | Capas globales, monolito modular y servicios separados. | Un monolito modular con SPA y PostgreSQL facilita el despliegue único y las transacciones entre funcionalidades. |
| DEC-02 · Componentes | Despacho común propio o controladores MVC por funcionalidad. | Los controladores delegan en servicios. Administración coordina las operaciones que afectan a identidad e incidencias. |
| DEC-03 · Sesiones | Almacén JDBC propio, Spring Session JDBC o sesiones del contenedor. | Tomcat y el registro de Spring Security cubren el ciclo de vida y la revocación. La vigencia depende de la instancia. |
| DEC-04 · Entrada y CSRF | Validador propio, token en cookie o token de sesión. | Se reutilizan Spring MVC y Spring Security con un token de sesión que la SPA obtiene del mismo origen. |
| DEC-05 · Comparación textual | Plegado con claves binarias, claves textuales generadas por Java o comparación en PostgreSQL. | `lower` con `pg_c_utf8` aporta una comparación uniforme y mantiene acentos y grafía. |
| DEC-06 · Persistencia | Esquema generado por JPA, SQL sin versiones o migraciones con repositorios JPA. | Flyway y JPA permiten evolucionar el esquema y preservar la integridad relacional. |
| DEC-07 · Concurrencia | Bloqueo global, aislamiento serializable para todas las operaciones o coordinación selectiva. | Se combinan transacciones, versiones, bloqueos de fila y monitores de ámbito local. Las lecturas quedan fuera de la serialización. |
| DEC-08 · Obsolescencia | Observación firmada, `If-Match` o parámetro de versión. | Un entero devuelto en el detalle técnico se envía en las cuatro acciones que dependen de él. El comentario se coordina en servidor. |
| DEC-09 · Contrato REST | Precedencia de errores con despacho propio o controles convencionales y errores uniformes. | Se usan rutas por ámbito, 400 para datos inválidos y 409 para conflictos. Una respuesta incierta se comprueba consultando el recurso. |
| DEC-10 · Interfaz | Coordinación global entre pestañas, almacén global o Context por pestaña. | Router, Context y un cliente HTTP común mantienen los recorridos. La pestaña comprueba y renueva su estado cuando procede. |
| DEC-11 · Despliegue | Servicios de desarrollo separados, contenedores adicionales o JAR local de mismo origen. | Se evalúa un JAR con HTTPS y PostgreSQL local. El proxy de desarrollo permite trabajar con Vite. |
| DEC-12 · Verificación | Combinaciones exhaustivas, demostración manual aislada o pruebas representativas por nivel. | Se combinan pruebas, inspección y medición reproducible. La cobertura se utiliza para detectar reglas sin ejercitar. |

## 11. Riesgos y verificación de la arquitectura

### 11.1. Riesgos

La revocación depende de que el acceso registre la sesión y de que el filtro controle las peticiones posteriores. La concurrencia se concentra en las filas de cuenta o categoría de las que depende una escritura y en la versión de la incidencia. Una escritura obsoleta puede exigir actualizar el detalle y volver a decidir. Los monitores y la memoria de sesión se ajustan a una única instancia.

La compatibilidad de las dependencias se comprobará al construir la aplicación e inicializar una base vacía. La rama 3.5 de Spring Boot ha completado su ciclo de publicaciones con soporte abierto. La restricción tecnológica y el uso local aislado se mantienen en esta línea base. El certificado local y el entorno de evaluación deben poder reconstruirse y utilizarse en los navegadores previstos.

### 11.2. Evidencia y pruebas pendientes

La revisión documental abarcó los requisitos, el contrato REST, la trazabilidad y los diagramas. En ensayos aislados se comprobó el rechazo de dos sesiones HTTP marcadas como expiradas mediante el filtro de Spring Security. También se ensayó la comparación de texto con `pg_c_utf8` en PostgreSQL 18. Estos resultados corresponden a los mecanismos ensayados en sus entornos de prueba.

La verificación del producto requiere la aplicación implementada. Las pruebas unitarias con JUnit 5 y Mockito cubrirán dominios y reglas. Spring Boot Test y PostgreSQL se utilizarán para comprobar la autorización, la revocación, las migraciones, la persistencia y las escrituras concurrentes. Las carreras representativas incluyen la doble asunción, el doble cierre, el comentario frente al cierre y la desactivación de un técnico o de una categoría. JaCoCo permitirá localizar partes relevantes sin ejercitar.

Con Playwright se recorrerán las tareas de los tres roles. La usabilidad se evaluará mediante inspección del desarrollador con apoyo del LLM y datos sintéticos. Se comprobarán el teclado, el foco, las etiquetas y los errores, y se completarán los recorridos principales en Chrome y Firefox a 1280×720 y 1920×1080 píxeles CSS. La medición de rendimiento separará listados y detalles, conservará las condiciones, las muestras y los errores, y contrastará el p95 de cada grupo con el objetivo. La reproducción se comprobará desde una copia limpia.

## 12. Trazabilidad arquitectónica

Los criterios relacionan el comportamiento esperado con el componente que debe realizarlo. Los rangos de requisitos incluyen los subrequisitos correspondientes cuando proceda.

| Requisitos | Drivers | Componentes | Decisiones | Criterios |
|---|---|---|---|---|
| RF-01–RF-03, RF-05, RF-21, RN-08, RNF-01, RNF-02 | DA-01 | Identidad, sesión HTTP y SPA | DEC-03, DEC-04, DEC-10 | CA-01, CA-04, CA-15, CA-16 |
| RF-04, RN-01, RN-02, RNF-03 | DA-02 | Cadena de seguridad, servicios y DTO por rol | DEC-02, DEC-04, DEC-09 | CA-02, CA-10, CA-13, CA-17 |
| RF-06, RF-07 | DA-04, DA-09 | Identidad, administración e incidencias | DEC-02, DEC-03, DEC-06, DEC-07 | CA-03, CA-04, CA-12, CA-15, CA-22 |
| RF-08, RN-04 | DA-04, DA-05 | Catálogo, incidencias y PostgreSQL | DEC-05–DEC-07 | CA-05, CA-06, CA-08, CA-12 |
| RF-09–RF-12 | DA-02, DA-03 | Incidencias y vista USER | DEC-06, DEC-08, DEC-09 | CA-02, CA-06, CA-10, CA-13 |
| RF-13–RF-15 | DA-02, DA-07 | Incidencias y vista AGENT | DEC-05, DEC-06, DEC-09 | CA-07, CA-18 |
| RF-16–RF-19, RN-03, RN-05, RN-06 | DA-03–DA-05 | Incidencias, identidad y catálogo | DEC-06–DEC-08 | CA-08–CA-12 |
| RF-20, RN-07, RNF-06, RNF-07 | DA-03, DA-10 | PostgreSQL, servicios y registro técnico | DEC-01, DEC-02, DEC-06 | CA-14, CA-15 |
| RF-22 | DA-02, DA-08 | Panel y SPA | DEC-02, DEC-09, DEC-10 | CA-17 |
| RF-23, RNF-04, RNF-05 | DA-05, DA-06 | MVC, servicios transaccionales y persistencia | DEC-04–DEC-09 | CA-12, CA-13 |
| RNF-08 | DA-07 | Consultas de incidencias | DEC-06, DEC-12 | CA-18 |
| RNF-09–RNF-11 | DA-08 | SPA y recorridos de escritorio | DEC-10, DEC-12 | CA-19–CA-21 |
| RNF-12 | DA-09 | Construcción, despliegue e inicialización | DEC-01, DEC-06, DEC-11, DEC-12 | CA-22 |
