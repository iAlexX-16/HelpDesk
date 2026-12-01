# Arquitectura del sistema HelpDesk

Propuesta T3 para revisión humana. Las vistas de estructura, ejecución y despliegue asignan los [drivers](01-drivers.md) a componentes y se completan con el [modelo de datos](03-domain-and-data.md), el [diseño de seguridad y concurrencia](04-security-and-concurrency.md), el [contrato REST](05-api.md) y el [registro de decisiones](../decisiones.md). La línea base es la [ERS v1.0](../../requisitos/ERS_v1.0.md).

## Estilo y componentes

Se adopta un sistema cliente-servidor con una SPA, un monolito modular Spring Boot y una base PostgreSQL. La aplicación empaquetada sirve el frontend y la API desde el mismo origen. Las escrituras que cruzan identidad, incidencias y auditoría se confirman en una sola transacción relacional. Un servidor organizado solo por capas globales tendría un arranque parecido, pero dispersaría las reglas de cada ámbito entre paquetes genéricos. La partición en varios servicios añadiría coordinación y despliegues para una única cola y un equipo de desarrollo individual.

[Diagrama de arquitectura general](../diagrams/01-sistema.mmd) · [Contexto funcional en la ERS, §2.1](../../requisitos/ERS_v1.0.md#21-perspectiva-del-producto)

| Componente | Responsabilidad | Comunicación |
|---|---|---|
| Navegador de escritorio | Ejecutar SPA React, gestionar la cookie a nivel del navegador y presentar formularios, listados y navegación por rol. | HTTP de desarrollo en loopback o HTTPS. API JSON por `fetch` de mismo origen con cookie y cabecera CSRF en mutaciones. |
| Backend HelpDesk | Servir estáticos de la SPA, presentar Swagger UI en desarrollo, autenticar, autorizar, ejecutar los casos de uso y emitir DTO. | Spring MVC sobre Tomcat embebido. JPA/JDBC parametrizado sobre una sola fuente de datos. |
| PostgreSQL 18 | Conservar el dominio, las sesiones, los bloqueos de acceso y los registros operativos. Aplicar claves, restricciones, índices y bloqueo transaccional. | Protocolo PostgreSQL mediante pgJDBC y HikariCP. El servicio local escucha en la interfaz de loopback. |
| Operación técnica local | Preparar el esquema y los datos sintéticos, ejecutar mantenimiento y consultar trazas autorizadas para la evaluación. | PowerShell y `psql` o modo de mantenimiento de la aplicación con credenciales externas. |

## Backend

[Diagrama de componentes](../diagrams/02-backend.mmd)

| Módulo | Responsabilidades y colaboraciones permitidas |
|---|---|
| `identity` | Acceso, sesión, autorización general, perfil, cambio propio y mantenimiento de cuentas. Expone comprobación de sesión y rol y proyecciones de cuentas permitidas. En una desactivación de AGENT llama a la operación interna de liberar sus tickets abiertos. |
| `catalog` | Crear, consultar y mantener categorías. Expone selección de categoría activa, proyección de referencia vigente y recuentos del catálogo. |
| `tickets` | Alta, propiedad, cola y filtros, conversación, categoría, asignación, cierre y proyecciones de incidencias. Consulta el catálogo y lee las referencias vigentes de las cuentas por proyección de repositorio, mediante una asociación JPA de solo lectura o un JOIN explícito. Recibe el actor ya autenticado como valor de entrada para aplicar permisos sobre el ticket. |
| `dashboard` | Compone las consultas de recuento específicas de cada rol. USER y AGENT usan `tickets`. ADMIN usa `identity` y `catalog`. |
| `audit` | Añade eventos operativos mediante un esquema de campos permitido, conserva la correlación y ejecuta la limpieza de su tabla. |
| `common` | Configuración transversal, `Clock`, formato de errores, normalización, contexto del actor y entrada transaccional. Dependencias de código orientadas hacia estos tipos comunes. |

Interfaz web → aplicación → dominio y contratos de persistencia. Los adaptadores de persistencia implementan esos contratos y el ensamblado de Spring conecta adaptadores y casos de uso. La interfaz web traduce entradas y salidas y la aplicación decide permisos de recurso, límites transaccionales y coordinación. Las entidades gobiernan sus transiciones e invariantes locales y mantienen sus métodos de persistencia fuera del contrato público. Los módulos intercambian operaciones, valores o proyecciones explícitos. Las búsquedas pueden unir tablas sin compartir entidades de escritura entre módulos. `identity` llama a `tickets` para la liberación y `tickets` usa el contexto común del actor, lo que evita un ciclo de servicios. El guardián transaccional, los proveedores de autenticación y el mapeo de DTO se detallan en [04](04-security-and-concurrency.md).

Un proyecto Maven, con paquetes por módulo y capas internas `web`, `application`, `domain` y `persistence` cuando existan responsabilidades en ellas. Se usan interfaces donde expresen un contrato de módulo o de persistencia, y constructores de Spring para inyección.

```text
backend/
  pom.xml · mvnw.cmd · .mvn/wrapper/
  src/main/java/es/upm/etsii/helpdesk/
    common/ · identity/ · catalog/ · tickets/ · dashboard/ · audit/
  src/main/resources/
    application.yml · application-loopback.yml · db/migration/
  src/test/java/es/upm/etsii/helpdesk/
frontend/
  package.json · package-lock.json · components.json · vite.config.ts
  src/
    app/ · api/ · components/ui/ · features/
    features/session/ · features/dashboard/ · features/tickets/ · features/admin/
  e2e/
```

## Frontend y recorridos

- React Router en modo declarativo. El acceso es público en `/login`. El perfil y el panel se sirven en `/profile` y `/dashboard`. USER dispone de `/tickets`, `/tickets/new` y `/tickets/:id`. AGENT dispone de `/support/tickets` y `/support/tickets/:id`. ADMIN dispone de `/admin/accounts` y `/admin/categories`. Las guardas de navegación esperan la restauración del perfil y limitan las vistas al rol. El servidor aplica todos los permisos.
- Un contexto de sesión conserva en memoria el perfil y la prueba CSRF. Al arrancar, la SPA comprueba la marca de salida pendiente. Si está libre, `GET /me` restablece el perfil con la cookie del navegador. `GET /csrf` prepara la prueba antes de mutar. El cliente API centraliza JSON, códigos de error, cabeceras, cancelación de peticiones y cambios de sesión. Cada pantalla conserva su borrador local y obtiene sus consultas al entrar, al volver o después de una mutación confirmada. La cola refleja los filtros en la URL y admite retroceso y marcadores. Las acciones de soporte llevan la observación mostrada en el detalle.
- Al salir, se suspende la actividad protegida y se usan respuestas de la generación actual de la vista. Una marca local de salida pendiente permite reintentar tras recargar o reabrir el navegador. La marca y el aviso entre pestañas contienen solo estados de interfaz. Los cambios de generación descartan respuestas tardías y limpian datos y formularios. [Tratamiento de respuestas perdidas](05-api.md#respuestas-perdidas-y-cambio-de-sesión)
- El formulario de alta exige una prioridad explícita y guía a consultar el listado si se pierde la respuesta. El detalle limita los controles al estado y permisos observados. El cierre solicita la solución definitiva y advierte que CLOSED es terminal. El perfil exige confirmar la contraseña nueva en el formulario. Los paneles muestran ceros y enlazan a los listados y filtros autorizados.
- Se priorizan controles HTML semánticos sobre utilidades de Tailwind y componentes shadcn/ui seleccionados. Campos con etiqueta programática, `aria-describedby` para errores, foco visible, retorno de foco desde diálogos y navegación con teclado. Se prevé contenido utilizable al ancho de 1280 píxeles CSS, tablas con adaptación de columna o desplazamiento accesible y confirmaciones con texto. CA-19 a CA-21 requieren comprobación con participantes y navegadores reales.

## Tecnologías y compatibilidad

Versiones de referencia para iniciar la implementación. Los artefactos Maven aplicarán el BOM salvo los casos indicados. El frontend fijará sus dependencias directas y `package-lock.json`. El CLI de shadcn se fija para generar los componentes seleccionados y el código resultante se versiona.

| Uso | Selección y justificación |
|---|---|
| Plataforma backend | Temurin 21, referencia local 21.0.13.1+2. Maven 3.9.16 con wrapper. Spring Boot 3.5.16 con starters Web MVC, Security, Data JPA y Validation. El BOM gestiona Spring Security 6.5.11, Hibernate 6.6.53.Final, pgJDBC 42.7.11 y Tomcat 10.1.55. [Requisitos de Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/system-requirements.html) · [Versiones gestionadas](https://docs.spring.io/spring-boot/3.5/appendix/dependency-versions/coordinates.html) |
| PostgreSQL y esquema | PostgreSQL 18, referencia local 18.7. `flyway-core` y `flyway-database-postgresql` de `org.flywaydb` 11.20.3, ambos mediante `flyway.version`, para elevar la 11.7.2 del BOM a una versión de la misma línea con PostgreSQL 18 reconocido en el módulo. [Flyway 11.20.3](https://github.com/flyway/flyway/releases/tag/flyway-11.20.3) · [Comprobación de PostgreSQL en el módulo](https://github.com/flyway/flyway/blob/flyway-11.20.3/flyway-database/flyway-database-postgresql/src/main/java/org/flywaydb/database/postgresql/PostgreSQLDatabase.java) |
| Seguridad y Unicode | `org.bouncycastle:bcprov-jdk18on:1.87` para el motor Argon2id de Spring Security. `com.ibm.icu:icu4j:78.3` para comparación y espacios Unicode con datos fijados. [Spring Security y Argon2](https://docs.spring.io/spring-security/reference/6.5/features/authentication/password-storage.html) · [Bouncy Castle](https://www.bouncycastle.org/download/bouncy-castle-java/) · [ICU 78](https://unicode-org.github.io/icu/download/78.html) |
| Contrato | OpenAPI 3.1.1. `org.springdoc:springdoc-openapi-starter-webmvc-ui:2.10.1` muestra el YAML versionado en Swagger UI. En el perfil de desarrollo se empaqueta el YAML en `/docs/openapi.yaml`, se fija como `springdoc.swagger-ui.url` y se deshabilitan la URL de ejemplo y los métodos de ejecución. La política web permite las rutas de Swagger UI, su configuración y el YAML solo en loopback. Las rutas de especificación inferida quedan fuera del conjunto permitido. [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · [springdoc 2.10.1](https://github.com/springdoc/springdoc-openapi/releases/tag/v2.10.1) |
| Compilación y UI | Node.js 24.19.0 y npm 11.17.0, Vite 8.4.0, `@vitejs/plugin-react` 6.3.0, TypeScript 6.0.3 mediante `tsc --noEmit`, React y React DOM 19.3.0, tipos `@types/react` 19.3.3 y `@types/react-dom` 19.3.0, React Router 8.5.3, Tailwind y `@tailwindcss/vite` 4.3.5, shadcn CLI 4.23.1. Tailwind v4 se ajusta al objetivo de Chrome y Firefox estables. [Node 24.19.0](https://nodejs.org/download/release/v24.19.0/) · [Vite 8](https://vite.dev/blog/announcing-vite8) · [TypeScript 6](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) · [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) · [React Router declarativo](https://api.reactrouter.com/v8/functions/react-router.BrowserRouter.html) · [Compatibilidad de Tailwind](https://tailwindcss.com/docs/compatibility) · [shadcn con Tailwind v4 y React 19](https://ui.shadcn.com/docs/tailwind-v4) |
| Verificación | JUnit Jupiter 5.12.2, Mockito 5.17.0 y Spring Boot Test 3.5.16 por el BOM, JaCoCo 0.8.16. Integración con PostgreSQL 18 en una base de pruebas separada. Playwright Test 1.65.1 para recorridos E2E en Chrome y el Firefox de Playwright. Firefox estable instalado se usa en los ensayos de aceptación, al igual que Chrome estable, y se revisa el teclado manualmente en ambos. [Versiones del BOM](https://docs.spring.io/spring-boot/3.5/appendix/dependency-versions/coordinates.html) · [JaCoCo](https://www.jacoco.org/jacoco/trunk/doc/changes.html) · [Navegadores de Playwright](https://playwright.dev/docs/browsers) |

Se consultaron requisitos oficiales, metadatos de Maven Central y del registro npm y restricciones `engines` y `peerDependencies` de los paquetes principales. Node 24.19.0 satisface Vite, el plugin React, el CLI, el router y Playwright. React DOM y el router admiten React 19.3 y el plugin Tailwind admite Vite 8. El arranque, la resolución completa del árbol de dependencias y las pruebas de integración quedan para implementación. Spring Boot 3.5.16 es la última publicación OSS de esa rama y la restricción de Boot 3 condiciona su actualización. Se mantiene la exposición local del entorno académico y se deja el riesgo de mantenimiento para revisión humana. [Anuncio de Spring Boot 3.5.16](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/)

## Ejecución, configuración y reproducción

1. Preparar Windows, JDK, PostgreSQL, Node y navegadores según la [guía del entorno](../../entorno.md). Crear una base UTF-8 de demostración y otra de pruebas. Credenciales del propietario de esquema para Flyway, rol de aplicación con permisos DML acotados y credenciales del evaluador con lectura operativa si procede.
2. Usar `HELPDESK_DB_URL`, `HELPDESK_DB_USER`, `HELPDESK_DB_PASSWORD`, `HELPDESK_MIGRATION_USER`, `HELPDESK_MIGRATION_PASSWORD`, `HELPDESK_ORIGIN` y `HELPDESK_SIGNING_KEY` desde el entorno del proceso. La clave codifica 32 bytes aleatorios en Base64url sin relleno y permanece estable tras un reinicio ordinario. La preparación de base vacía recibe también `HELPDESK_INITIAL_ADMIN_IDENTIFIER`, `HELPDESK_INITIAL_ADMIN_NAME` y `HELPDESK_INITIAL_ADMIN_PASSWORD`. Las muestras versionables incluyen nombres de variables y posiciones de configuración, con secretos suministrados en cada equipo.
3. En desarrollo, Vite escucha en `127.0.0.1:5173` y actúa como proxy de `/api/v1` hacia Spring Boot en `127.0.0.1:8080`, preservando el `Origin` del navegador. Se fija un origen para cada perfil y CORS permanece deshabilitado. En la demostración, se copia la salida compilada de Vite a los estáticos del JAR de Spring Boot y el navegador accede a un único servidor. Se aplica fallback a `index.html` solo para navegación SPA conocida, con exclusión de APIs y estáticos.
4. El perfil con HTTP exige enlace y origen de loopback. Si se usa otra topología dentro de la evaluación, el mismo Tomcat sirve HTTPS mediante un PKCS#12 externo y contraseña de almacén por entorno. Se usa una sola autoridad host/puerto canónica, sin confiar en cabeceras de proxy no configurado. [Configuración SSL de Spring Boot](https://docs.spring.io/spring-boot/3.5/how-to/webserver.html)
5. Flyway valida y aplica cambios antes del bootstrap. Después se inicializa de forma atómica si el dominio está vacío. El procedimiento sintético versionado fijará reparto y semilla para RNF-08 y usará una base de prueba dedicada. La limpieza de registros se ejecuta al arrancar y bajo demanda técnica. [Migraciones, inicialización y mantenimiento](03-domain-and-data.md#evolución-inicialización-y-mantenimiento)

## Preparación de la verificación

Las unitarias usarán reloj controlado para ventanas de acceso, reglas Unicode y transiciones. Las pruebas de integración usarán PostgreSQL 18, transacciones y conexiones independientes con barreras para forzar ambos órdenes de CA-12 y provocar fallos antes de `COMMIT`. Las pruebas web comprobarán ausencia de campos sensibles, precedencia, revocación y reinicio. La configuración, los pasos reproducibles y las evidencias se elaborarán en la fase de verificación.

El ensayo RNF-08 puede usar un cliente de carga Node fijado con el proyecto y diez sesiones ya establecidas, cuatro USER y seis AGENT. Se mide envío a recepción completa con reloj monotónico y se registra el p95 por rango más próximo para listados, detalles y conjunto, en cada una de las tres ejecuciones. La muestra mantiene 50/50 y mide al menos 200 peticiones de cada tipo, sin pausas artificiales, tras excluir 30 calentamientos por tipo y ejecución. Se documentan distribución, semilla, versiones, equipo, red, muestras y errores según la ERS. Los índices, consultas acotadas y lecturas compartidas son mecanismos previstos para ese objetivo.

## Revisión de la propuesta

### Cobertura de requisitos, reglas y restricciones

Se contrastaron los identificadores de la matriz con los enunciados de la ERS mediante extracción y expansión de rangos. La matriz cubre los 23 RF, sus 7 subrequisitos, 12 RNF, 8 RN, 10 CU y 22 CA. La revisión de RN-01 a RN-08 contrastó las invariantes del modelo con las transiciones, las reglas de escritura y el control transaccional. Se examinó cada carrera de §8.2 y CA-12 con ambos órdenes relevantes y con la precedencia de §8.1. La ERS de la copia local conserva la misma suma SHA-256 antes y después de la elaboración.

### Coherencia de vistas y diagramas

Se contrastaron los siete archivos Mermaid con las responsabilidades de los módulos, el inventario de entidades y FK y las secuencias de confirmación. Mermaid 11.15.0 interpretó y renderizó los siete a SVG localmente en Chrome. La comparación automática del diagrama entidad-relación con el modelo físico coincidió en 7 tablas y 50 columnas. Los modelos reutilizan el contexto y el ciclo de vida publicados en la ERS. Se comprobaron los destinos y anclas de los 92 enlaces relativos en los documentos nuevos.

### Coherencia de la API

OpenAPI 3.1.1 se leyó con PyYAML 6.0.3, con detección de claves duplicadas, y se validó con `jsonschema` 4.26.0 frente al esquema base oficial. Se contrastaron 23 rutas, 28 operaciones y 47 esquemas, con 450 referencias resolubles. Se compararon métodos y rutas, códigos de éxito, esquemas de entrada y salida, roles y cabeceras requeridas con `05-api.md`. Se revisaron las formas de error genéricas y los modos CSRF. Catorce ejemplos de validación JSON comprobaron, entre otros, un ticket cerrado, la exclusión de datos técnicos del DTO USER, el panel ADMIN sin recuentos de tickets y la prioridad exigida en el alta. [Esquema de OpenAPI 3.1](https://spec.openapis.org/oas/3.1/schema-base/2025-11-23)

### Compatibilidad y viabilidad

Se comprobaron los rangos de Java y Node, la matriz Spring Boot–springdoc, el código del módulo Flyway que reconoce PostgreSQL 18 y las dependencias pares de Vite, Tailwind, React DOM y el router. La propuesta usa una organización y una cola en dos procesos locales. La persistencia compartida permite coordinar efectos sin infraestructura distribuida. La revisión de fuentes acredita compatibilidad documental. Quedan por ejecutar resolución de dependencias, arranque, aceptación funcional, reinicio, validación de carreras, ensayo de rendimiento y recorridos en los navegadores objetivo.

El bloqueo global y Argon2id dentro de la escritura limitan el paralelismo bajo carga mixta. Las sesiones revocadas conservan su huella durante la demostración. La falta de nuevas publicaciones OSS en Spring Boot 3.5 y las restricciones del navegador sobre cookies persistentes se trasladan a la revisión humana. Si una futura revisión modifica esa base tecnológica o el alcance de ejecución, deberá quedar documentada y aprobada.

### Discrepancias documentadas

| ID | Referencia y efecto | Tratamiento en la propuesta y cambio para revisión |
|---|---|---|
| DIS-01 | `AGENTS.md` prescribe JWT, mientras que la ERS §§2.3 y 3.3, RF-03 y RNF-02 especifica vigencia persistente, identificación opaca y revocación en servidor. La indicación puede inducir dos implementaciones de autenticación. | La propuesta toma la línea base aprobada y usa sesiones opacas en PostgreSQL. Se propone alinear la instrucción permanente con esa línea base al validar la revisión. [Instrucciones](../../../AGENTS.md) · [Diseño de identidad](04-security-and-concurrency.md#persistencia-y-mecanismos-evaluados) |
| DIS-02 | El README menciona escalado y SLA. La ERS §1.1 define una cola y prioridad sin compromisos temporales. Algunos enlaces de preparación apuntan a otra ubicación de la ERS y a una revisión ausente en la copia. | La propuesta aplica §1.1 y enlaza la línea base que figura en `docs/requisitos/`. Se propone alinear la descripción y los enlaces del README, las instrucciones y la guía de entorno en la revisión documental. [README](../../../README.md) · [Guía del entorno](../../entorno.md) |
| DIS-03 | La guía del entorno cita RF-05.a y CA-24 al hablar de PostgreSQL y datos sintéticos. Los identificadores vigentes en la ERS son RF-06, RNF-12 y CA-22 en ese punto, junto con RNF-08 para datos de rendimiento. | Los mecanismos y la matriz usan los identificadores vigentes. Se propone corregir las referencias de preparación cuando se revise la guía. [Guía del entorno](../../entorno.md#postgresql-y-datos-sintéticos) |

Se usa la ruta `docs/architecture/` solicitada para T3. Los productos de partida y las discrepancias documentadas quedan sujetos a su proceso de revisión.

## Análisis de la interacción

La conversación «Diseñar arquitectura de HelpDesk» vincula la tarea T3 con la sesión `01a22e5a-d1aa-7990-bd69-39a5d2a4e138` de SpecStory y los productos DEC-01–DEC-12. El estudiante aportó la ERS, las instrucciones permanentes y un encargo con límites de entrega. Codex concretó las decisiones técnicas y registró los conflictos entre referencias. Se contrastaron los mecanismos de sesión, concurrencia, datos y contrato con documentación primaria y con los escenarios de aceptación antes de redactar la solución.

La comprobación cruzada entre tabla de operaciones y esquemas permitió evaluar la coherencia de los contratos sin una aplicación. La primera llamada de validación falló al construir el script de comprobación de diagramas. Se corrigió la entrada y se ejecutaron los dos validadores. La comprobación de las formas genéricas detectó un mensaje de 401 situado fuera de `properties` en OpenAPI. Se corrigió la estructura, se restringieron las respuestas de permiso y CSRF al tipo de operación aplicable y se repitió la validación. Los costes de implementación, el impacto sobre el tiempo de desarrollo y la calidad en ejecución requieren evidencia posterior.

Se consultaron el remoto, los historiales locales y el listado de chats activos y archivados accesibles. El remoto estaba vacío y la preparación menciona ARQ como ejemplo. El prefijo formal, el correlativo y el inventario pendiente del segundo equipo quedan por confirmar. Se usa el título observado y el UUID para la trazabilidad de este borrador.

## Matriz de trazabilidad

Cobertura prevista por diseño. Las celdas CA remiten a la ERS para la comprobación de producto. Las referencias a requisitos compuestos incluyen los subrequisitos indicados expresamente.

| Requisitos ERS | Componentes y mecanismo responsable | CU y evidencia prevista |
|---|---|---|
| RF-01, RF-02, RF-03, RF-05, RF-21, RNF-01, RNF-02 | `identity`, cliente API y contexto de sesión. Cookie, hashes Argon2id, limitación compartida, perfil, revocación transaccional y CSRF. [04](04-security-and-concurrency.md) · [05](05-api.md) | CU-01 y CU-09 · CA-01, CA-02, CA-04, CA-14–CA-16 |
| RF-04, RNF-03 | Spring Security, entrada transaccional y servicios de recursos. Roles, propiedad, responsabilidad, DTO y recuentos por rol. [04](04-security-and-concurrency.md) · [05](05-api.md) | CU-01–CU-10 · CA-02, CA-09, CA-12 y CA-17 |
| RF-06, RF-07 | `identity`, `tickets`, `audit` y bootstrap. Catálogo inicial, último ADMIN, revocación más liberación y registro de éxito en la misma transacción. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) | CU-04 · CA-03, CA-04, CA-12, CA-13 y CA-22 |
| RF-08 | `catalog`, PostgreSQL y vistas de catálogo. Unicidad, última categoría activa, selección y conservación de referencias. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) · [05](05-api.md) | CU-02, CU-05 y CU-06 · CA-03, CA-05, CA-12 y CA-13 |
| RF-09, RF-10, RF-11, RF-12 | `tickets` y vistas USER. Alta, consultas propias ordenadas y proyecciones públicas, comentario inmutable. [03](03-domain-and-data.md) · [05](05-api.md) | CU-02 y CU-03 · CA-02, CA-06, CA-10, CA-12 y CA-13 |
| RF-13, RF-14, RF-15 | `tickets` y vistas AGENT. Cola, filtros AND, búsqueda exacta o por asunto, detalle técnico y selector de responsables visibles. [03](03-domain-and-data.md) · [05](05-api.md) | CU-06 y CU-07 · CA-02, CA-06 y CA-07 |
| RF-16, RF-17, RF-17.1, RF-17.2, RF-17.3 | `tickets`, `catalog` y guardián transaccional. Categoría, asunción, liberación y revisión de asignación. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) · [05](05-api.md) | CU-04 y CU-06 · CA-08, CA-09, CA-12 y CA-13 |
| RF-18, RF-19, RF-19.1, RF-19.2, RF-19.3, RF-19.4 | `tickets` y detalle AGENT. Comentario abierto, solución y cierre atómicos, terminalidad y proyección de referencias vigentes. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) · [05](05-api.md) | CU-03, CU-07 y CU-08 · CA-10–CA-14 |
| RF-20, RNF-06, RNF-07 | PostgreSQL, `tickets`, `identity`, `audit`. Durabilidad, conversación y solución, sesiones y bloqueos, retención operativa. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) | Transversal · CA-14 y CA-15 |
| RF-22 | `dashboard`, consultas agregadas del ámbito y paneles por rol. [05](05-api.md) | CU-10 · CA-17 |
| RF-23, RNF-04, RNF-05 | Entrada transaccional, errores API, módulos de negocio y restricciones SQL. Validación, precedencia, conflictos y auditoría. [03](03-domain-and-data.md) · [04](04-security-and-concurrency.md) · [05](05-api.md) | Transversal · CA-12 y CA-13 |
| RNF-08 | Proyecciones de `tickets`, pool JDBC, lecturas compartidas e índices. [03](03-domain-and-data.md) | CU-03 y CU-06 · CA-18 |
| RNF-09, RNF-10, RNF-11 | SPA, enrutador, componentes y formularios. Recorridos, foco, teclado, errores textuales y adaptación. | CU-01–CU-10 · CA-19–CA-21 |
| RNF-12 | Despliegue local, Maven Wrapper, npm lockfile, Flyway e inicialización sintética documentada. [03](03-domain-and-data.md) · [Guía del entorno](../../entorno.md) | Transversal · CA-22 |
| RN-01, RN-02, RN-03, RN-04, RN-05, RN-06, RN-07, RN-08 | Inventario de invariantes y asignación a aplicación y base. [03](03-domain-and-data.md#invariantes-y-responsables) · [Escenarios concurrentes](04-security-and-concurrency.md#escenarios-de-la-ers) | CA-02, CA-03, CA-05, CA-08–CA-16 |
