# Dominio y persistencia de HelpDesk

Parte de la línea base arquitectónica aprobada y congelada. Se ajusta a la [ERS v1.1, §§3.3, 5 y 8.2](../../../requisitos/ERS_v1.1.md) y a los drivers DA-01 a DA-07 y DA-10. Convenciones de concurrencia y proyecciones en [04](04-seguridad-y-concurrencia.md) y [05](05-api.md). [DAS v1.0](../DAS.md)

## Modelo de dominio

[Diagrama UML de clases](../diagramas/03-dominio.mmd) · [Diagrama entidad-relación](../diagramas/04-entidad-relacion.mmd) · [Transiciones de la ERS, §5.2](../../../requisitos/ERS_v1.1.md#52-operaciones-y-transiciones)

Cuenta, categoría, incidencia y comentario son entidades funcionales. La solución es un valor de una incidencia cerrada. La sesión, la limitación y el registro operativo mantienen garantías técnicas con sus propias tablas. El UML distingue ambos grupos con estereotipos.

| Concepto | Atributos, relaciones y responsabilidad |
|---|---|
| Cuenta | UUID, identificador, nombre, rol `USER`, `AGENT` o `ADMIN`, activo y derivación de credencial. Identificador y rol son permanentes. La cuenta origina 0..n sesiones. Puede ser propietaria, autora o responsable según su rol. |
| Categoría | UUID, nombre y activo. Cada ticket conserva una categoría exactamente. Una categoría puede estar referenciada por 0..n tickets. |
| Incidencia | UUID, solicitante USER obligatorio, asunto, descripción, categoría, prioridad `BAJA`, `NORMAL`, `ALTA` o `CRÍTICA`, estado `NEW`, `IN_PROGRESS` o `CLOSED`, 0..1 responsable AGENT y los instantes de creación, primer inicio y cierre. Es la unidad de control para comentarios, clasificación, responsabilidad y cierre. |
| Solución definitiva | Valor integrado en la incidencia cerrada. Texto, autor igual al responsable final e instante igual al cierre. Cardinalidad 0..1, obligatoria en CLOSED. |
| Comentario | UUID, ticket y autor obligatorios, texto e instante. El autor corresponde a USER propietario o AGENT. Una incidencia tiene 0..n comentarios. |
| Sesión | Huella única, una cuenta, creación, revocación opcional y prueba CSRF propia mientras esté vigente. Las sesiones de la cuenta son independientes hasta una operación de revocación global. |
| Limitación de acceso | Clave de comparación de identificador, hasta cuatro fallos recientes o fin de bloqueo. Se puede aplicar a un identificador antes del alta de su cuenta. |
| Registro operativo | UUID del evento, instante, tipo, resultado, actor opcional, correlación y contexto administrativo permitido. La correlación puede identificar varios efectos de una misma operación, por ejemplo una desactivación y la revocación conjunta. |

### Ciclo de vida y observaciones persistidas

| Estado | Responsable | Fechas y solución | Escrituras permitidas |
|---|---|---|---|
| NEW | Ausente | Creación fijada. Inicio, cierre y solución ausentes. | Comentar, reclasificar y asumir. Primera asunción fija inicio y cambia a IN_PROGRESS. |
| IN_PROGRESS | Opcional | Creación e inicio fijados. Cierre y solución ausentes. | Comentar, reclasificar, asumir cuando esté libre, liberar la asignación propia y cerrar por el responsable. La desactivación del responsable libera. |
| CLOSED | Responsable final obligatorio | Creación, inicio, cierre y solución fijados. Autor e instante de la solución se proyectan desde responsable y cierre. | Terminal. Las consultas resuelven los nombres vigentes de las referencias. |

Cada ticket nace con `assignment_revision = 0` y `category_revision = 0`. La revisión de asignación aumenta en cada asunción y liberación, incluida la administrativa. Al cerrar se conserva la revisión de la asignación que se cierra. Mientras haya responsable, la pareja `(ticket_id, assignment_revision)` identifica exactamente esa asignación. Cada cambio real de categoría aumenta `category_revision`, incluso si vuelve a una categoría anterior. La actualización a la categoría ya vigente con origen compatible es una operación sin efecto. Ambos contadores se usan para atestiguar la observación del agente y tienen alcance por ticket. [Precondiciones de soporte](04-seguridad-y-concurrencia.md#observaciones-y-responsabilidad)

## Convenciones de texto, identificadores e instantes

- Una utilidad compartida de `common` valida la secuencia de escalares tras la decodificación y rechaza sustitutos UTF-16 aislados. Para texto ordinario recorta en ambos extremos `White_Space` de ICU4J 78.3, detecta y rechaza U+0000 y cuenta puntos con `String.codePointCount`. El recorte deja intacto U+0000 para su control, que precede a la comparación, la búsqueda y la persistencia. Para contraseñas conserva la secuencia exacta, incluido U+0000, y verifica 15–128 puntos con al menos uno ajeno a `White_Space`. Los casos de uso aplican estas reglas conforme a §8.1. [Formas de rechazo y ejemplos](05-api.md#ejemplos-del-dominio-textual)
- La clave de comparación es la codificación UTF-8 del resultado de `UCharacter.foldCase(text, true)` sobre el valor recortado, con mapeo completo predeterminado independiente de la configuración regional. Se aplica a unicidad de identificadores y categorías, acceso, limitación y subcadena del asunto. La transformación carece de una fase NFC/NFD y conserva las diferencias de acento y los pares compuestos/descompuestos que el plegado mantiene distintos. Por ejemplo, `Usuario` y `USUARIO` coinciden, `Straße` y `STRASSE` coinciden por la expansión de `ß`, y `Café` y `Cafe` seguido de U+0301 quedan distintos. El nombre observable retiene la grafía introducida tras recortar.
- Los valores ordinarios validados se conservan en `text` con la grafía que resulta del recorte. Las claves de comparación UTF-8 se conservan en `bytea`. La búsqueda usa `position(clave_consulta in subject_key) > 0`, con parámetros binarios y coincidencia literal en UTF-8. Una actualización de ICU exige comprobar cambios de equivalencia y colisiones y regenerar claves de negocio, asunto y limitación mediante una migración coordinada. [ICU4J UCharacter](https://unicode-org.github.io/icu-docs/apidoc/released/icu4j/com/ibm/icu/lang/UCharacter.html) · [Tipos de caracteres de PostgreSQL](https://www.postgresql.org/docs/18/datatype-character.html) · [Funciones de cadenas binarias](https://www.postgresql.org/docs/18/functions-binarystring.html)
- El servidor genera UUID con `UUID.randomUUID()` y las PK impiden reutilizar identificadores conservados. PostgreSQL almacena `uuid`; la API serializa 36 caracteres hexadecimales con guiones y en minúsculas. El orden ascendente de `uuid` por bytes equivale al de ese texto canónico. [Comparador UUID de PostgreSQL 18](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/utils/adt/uuid.c)
- Java usa `Instant` y un `Clock` inyectable. El caso de uso toma un solo instante UTC truncado a milisegundos tras validar las precondiciones, antes de escribir. Para asegurar orden causal, el instante de un efecto se acota inferiormente por los instantes que ese efecto sucede. La primera asunción usa como mínimo la creación, el cierre usa como mínimo el primer inicio y la revocación como mínimo la creación de las sesiones afectadas. Los efectos de una operación usan el mismo instante. JDBC y la sesión SQL usan UTC y `timestamptz(3)`. La API emite `YYYY-MM-DDTHH:mm:ss.SSSZ` y la interfaz indica UTC. Conversación por `(posted_at ASC, id ASC)`. Listados de tickets por `(created_at DESC, id ASC)`. [Fecha y hora en PostgreSQL](https://www.postgresql.org/docs/18/datatype-datetime.html)

## Modelo relacional propuesto

Las columnas son `NOT NULL` salvo las marcadas `NULL`. Las FK usan `ON DELETE RESTRICT` y `ON UPDATE RESTRICT`. UUID, booleanos, instantes, contadores y enumeraciones se almacenan en tipos nativos o con `CHECK` explícito. Para `text` de *m* a *n* puntos, la comprobación auxiliar en la base UTF-8 es `CHECK (char_length(columna) BETWEEN m AND n)`. Java aplica el dominio y responde con el error de API antes de llegar al almacenamiento. `CHECK` de estado explicita la nulabilidad de cada rama. Los límites de claves plegadas se verifican con la versión Unicode fijada.

| Tabla | Columnas y tipos | Claves y restricciones adicionales |
|---|---|---|
| `account` | `id uuid`, `identifier text` (3–64 puntos), `identifier_key bytea`, `name text` (1–120), `role varchar(5)`, `active boolean`, `password_hash text`. | PK `id`. `UNIQUE(identifier_key)` para todos los estados. Rol limitado a USER, AGENT y ADMIN. `password_hash` guarda exclusivamente la derivación PHC Argon2id con sal y parámetros. |
| `category` | `id uuid`, `name text` (1–120), `name_key bytea`, `active boolean`. | PK `id`. `UNIQUE(name_key)` incluye categorías inactivas. Nombre y clave se modifican juntos. |
| `ticket` | `id uuid`, `owner_id uuid`, `subject text` (10–120), `subject_key bytea`, `description text` (20–5.000), `category_id uuid`, `category_revision bigint DEFAULT 0`, `priority varchar(7)`, `status varchar(11)`, `responsible_id uuid NULL`, `assignment_revision bigint DEFAULT 0`, `created_at timestamptz(3)`, `started_at timestamptz(3) NULL`, `closed_at timestamptz(3) NULL`, `solution_text text NULL` (10–2.000). | PK `id`. `owner_id` y `responsible_id` → `account.id`, `category_id` → `category.id`. Prioridad y estado dentro de sus enumeraciones. Revisiones ≥ 0. `CHECK` disyuntivo de RN-03. NEW exige revisión de asignación cero. IN_PROGRESS y CLOSED exigen revisión ≥ 1. `started_at ≥ created_at` y `closed_at ≥ started_at` cuando estén fijados. |
| `ticket_comment` | `id uuid`, `ticket_id uuid`, `author_id uuid`, `body text` (1–2.000), `posted_at timestamptz(3)`. | PK `id`. `ticket_id` → `ticket.id`; `author_id` → `account.id`. Solo inserción y lectura para el rol de ejecución. |
| `server_session` | `token_hash bytea`, `account_id uuid`, `created_at timestamptz(3)`, `revoked_at timestamptz(3) NULL`, `csrf_token bytea NULL`. | PK `token_hash` de 32 octetos. `account_id` → `account.id`. `CHECK` disyuntivo. Rama vigente con `revoked_at IS NULL`, `csrf_token IS NOT NULL` y prueba de 32 octetos. Rama revocada con `revoked_at IS NOT NULL`, `revoked_at ≥ created_at` y `csrf_token IS NULL`. El registro revocado evita que una colisión futura rehabilite su identificador. |
| `access_throttle` | `identifier_key bytea`, `failure_times timestamptz(3)[] DEFAULT '{}'`, `blocked_until timestamptz(3) NULL`. | PK `identifier_key` independiente de `account`. Hasta cuatro instantes y sin elementos nulos. En modo bloqueado el array está vacío. El servicio ordena y depura la ventana. |
| `operational_event` | `id uuid`, `occurred_at timestamptz(3)`, `event_type varchar(32)`, `outcome varchar(16)`, `operation varchar(64)`, `actor_id uuid NULL`, `correlation_id uuid`, `target_account_id uuid NULL`, `target_category_id uuid NULL`, `old_value jsonb NULL`, `new_value jsonb NULL`. | PK `id`. Actor y cuenta afectada → `account.id`, categoría afectada → `category.id`. Hasta un objetivo administrativo. Tipos controlados `LOGIN`, `LOGOUT`, `REVOCATION`, `PASSWORD_CHANGE`, `ADMIN_CHANGE`, `DENIED`, `INTERNAL_FAILURE`. Resultados controlados `SUCCESS`, `REJECTED`, `ERROR`. Los objetos `jsonb` contienen atributos administrativos validados y permitidos. Las denegaciones registran códigos sin valores inválidos. En datos administrativos válidos no se necesita preservar U+0000. [Tipos JSON de PostgreSQL](https://www.postgresql.org/docs/18/datatype-json.html) |

La solución se reconstruye a partir de `solution_text`, `responsible_id` y `closed_at`. Así las igualdades autor–responsable e instante–cierre se definen en la representación física. `category.active` se comprueba al seleccionar; el nombre de la categoría referenciada se obtiene mediante JOIN también en CLOSED. La cuenta referenciada puede quedar inactiva y su nombre seguir consultándose desde la proyección autorizada.

### Índices y consultas

| Tabla | Índice adicional a PK y UNIQUE | Uso |
|---|---|---|
| `ticket` | `(owner_id, created_at DESC, id ASC)` | Listado propio y recuentos por propietario. |
| `ticket` | `(created_at DESC, id ASC)` | Cola general y orden con filtros. |
| `ticket` | `(responsible_id, status) WHERE responsible_id IS NOT NULL` | Filtros, lista de responsables visibles y liberación por desactivación. |
| `ticket_comment` | `(ticket_id, posted_at ASC, id ASC)` | Conversación de un ticket. |
| `server_session` | `(account_id) WHERE revoked_at IS NULL` | Revocación global de sesiones vigentes. |
| `operational_event` | `(occurred_at)` | Purga acotada por retención. |

La consulta de detalle compone una proyección de ticket y una de comentarios ya ordenados dentro de la lectura protegida. Los listados seleccionan columnas de cada rol y unen por clave primaria donde necesitan nombres. Los paneles agregan en SQL y completan con ceros. Los filtros de estado, prioridad y subcadena se evalúan sobre la cola local. La decisión inicial es medir el conjunto de 1.000 incidencias antes de ajustar índices con el plan real.

## Invariantes y responsables

| Regla | Aplicación | PostgreSQL |
|---|---|---|
| RN-01 | Alta fija un solo rol y rechaza el intento de editar rol o identificador. Políticas de acceso restringen las cuentas ADMIN a su ámbito. | Conjunto de roles por `CHECK`, clave única y permisos de columna para los atributos permanentes. |
| RN-02 | El actor USER autenticado se convierte en propietario. Los autores salen del contexto autenticado. | FK y campos obligatorios. Columnas del alta inmutables para el rol de ejecución. |
| RN-03 | Entidad aplica las transiciones de §5.2 y construye la solución desde el cierre. | `CHECK` de forma según estado, FK y desigualdades temporales. |
| RN-04 | Bajo bloqueo exclusivo se comprueba destino activo, último activo y origen compatible. El editor solo modifica categoría y revisión. | Categoría obligatoria por FK y prioridad por `CHECK`. Permisos de columna excluyen cambios de prioridad. |
| RN-05 | La asunción es propia. Sesión activa y observación válida se comprueban dentro de la escritura. La desactivación libera en la misma transacción los IN_PROGRESS de ese AGENT. | Una FK opcional en ticket y revisión `bigint`. La coherencia entre filas se mantiene con el guardián transaccional. |
| RN-06 | La aplicación comprueba estado abierto antes de comentar, rechaza cambios de CLOSED y proyecta las referencias externas. | Comentario con PK y FK, acceso de solo inserción y lectura. El `CHECK` de ticket fija la forma de cierre. |
| RN-07 | Instante del servidor, milisegundos, orden causal y representación UTC común. | `timestamptz(3)`, restricciones sobre fechas de ticket y orden estable mediante índice. |
| RN-08 | El guardián comprueba sesión y cuenta, protege el último ADMIN y coordina las revocaciones. | Sesiones persistentes con FK, revocación durable y clave única. |

Los roles de cuentas referenciadas, la terminalidad de una fila previamente CLOSED, las fechas que ya se fijaron y los mínimos sobre varias filas se aplican mediante casos de uso bajo el mismo guardián transaccional. El rol de aplicación carece de `DELETE` en cuenta, categoría, ticket, comentario y sesión. Las columnas permanentes se mapean `updatable = false`; las escrituras de negocio actualizan solo las columnas del caso de uso. La inspección técnica emplea lectura y cualquier modificación externa de datos de demostración se realiza con el sistema detenido o mediante el procedimiento que respeta el mismo bloqueo.

## JPA y JDBC

JPA/Hibernate mapea `Account`, `Category`, `Ticket` y `TicketComment` a sus tablas. Se usan UUID, `Instant`, enumeraciones por nombre y referencias con carga diferida donde proceda. Los textos ordinarios son `String` en entidades, aplicación y DTO, y se mapean convencionalmente sobre `text` definido por Flyway. Las claves binarias usan `byte[]` sobre `VARBINARY/bytea` y se generan y actualizan en el mismo caso de uso. Se desactiva Open Session in View y las proyecciones se construyen dentro de la transacción.

SQL parametrizado con `JdbcTemplate` se reserva para sesiones, arrays de limitación, bloqueo asesor, auditoría y consultas puntuales con `position` binario o agregaciones especializadas. JPA y JDBC comparten `DataSource`, conexión transaccional y `JpaTransactionManager`. La liberación masiva del AGENT cambia responsable y revisión bajo el mismo guardián, con JPA como primera opción. Antes de un cambio en bloque que omita el contexto gestionado, sea JPQL o JDBC, se ejecuta `flush`. Después se limpia o renueva el contexto con `clear` y se recargan las proyecciones o entidades necesarias. Los valores ya capturados para auditoría son valores inmutables. Así la confirmación combina cuenta, revocación, liberación y auditoría sin reusar tickets obsoletos.

## Evolución, inicialización y mantenimiento

1. Flyway aplica migraciones SQL numeradas y versionadas a un esquema UTF-8 y valida sus sumas en los siguientes arranques. Hibernate valida el esquema. Las migraciones ya aplicadas se evolucionan mediante una nueva versión. El esquema y los permisos técnicos se reconstruyen con el entorno versionado.
2. Con las tablas del dominio vacías, el bootstrap toma el bloqueo exclusivo, confirma la ausencia de datos y crea en una transacción el ADMIN activo y las categorías activas Software, Hardware, Accesos y Otros. Valida los valores externos conforme al dominio. Windows delimita las entradas del bloque de entorno con NUL, así que `HELPDESK_INITIAL_ADMIN_PASSWORD` usa una contraseña inicial válida transportable por ese canal. La cuenta inicial puede establecer después una contraseña con U+0000 mediante la API. Si se necesitara introducir ese valor durante el bootstrap, se revisaría un canal externo que mantuviera la secuencia exacta. Con datos previos, el arranque comprueba los mínimos y conserva los datos existentes. Una base incoherente detiene la inicialización con diagnóstico sin secretos. [Bloque de entorno en Windows](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw#parameters)
3. La carga sintética se ejecuta en una base designada para demostración o pruebas, con semilla y distribución reproducibles. Los ensayos de aceptación parten de un esquema migrado y un conjunto de datos identificado. Se conserva la separación entre bootstrap obligatorio y datos voluntarios de la demostración.
4. El arranque y un comando de mantenimiento documentado eliminan registros que ya cumplieron 90 días desde `occurred_at` en UTC. El mantenimiento puede descartar entradas de limitación sin fallos en ventana ni bloqueo vigente. Su transacción conserva las sesiones vigentes y revocadas y los datos del dominio. La inspección de la evidencia se realiza fuera de la API con las credenciales técnicas del entorno. [Registro operativo y transacciones](04-seguridad-y-concurrencia.md#registro-operativo)

El esquema de partida de la futura implementación usa los tipos de este modelo. Si existiera una base experimental con el diseño v1.0, su conversión se evaluaría en una copia aislada, con inventario de UTF-8 inválido y U+0000 y comprobación de referencias y claves antes de migrar. DEC-05 conserva el antecedente binario.
