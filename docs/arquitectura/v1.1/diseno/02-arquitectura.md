# Arquitectura, despliegue y verificación de HelpDesk

Material de diseño y verificación del DAS v1.1, aprobado y congelado mediante SC-03. [DAS](../DAS.md) · [ERS v1.2](../../../requisitos/ERS_v1.2.md) · [Decisiones](../decisiones.md)

## Estilo y componentes

La SPA y la API se desarrollan como dos partes de un mismo producto y se sirven desde un JAR Spring Boot en la demostración. La aplicación se organiza por funcionalidades. Los controladores REST llaman a servicios, que gestionan autorización de negocio, transacciones y consultas mediante repositorios JPA. Los DTO de entrada definen los cambios permitidos y los de salida definen los datos visibles.

| Funcionalidad | Responsabilidad y colaboración |
|---|---|
| Identidad y cuentas | Gestiona el modelo de cuenta, las credenciales, el acceso, la revocación y el perfil. Los casos que necesitan una cuenta usan consultas o servicios de identidad. |
| Catálogo | Mantiene categorías y ofrece las activas para selección. Incidencias consulta y valida la categoría dentro de las escrituras que la necesitan. |
| Incidencias | Gestiona las operaciones y consultas de USER y AGENT. Usa identidad y catálogo para las comprobaciones y referencias necesarias. |
| Administración | Expone el mantenimiento de cuentas y categorías. El servicio administrativo de cuentas coordina identidad e incidencias al desactivar un técnico. |
| Panel | Consulta los recuentos de identidad, catálogo o incidencias según el rol. |

Spring Security, la traducción de errores de MVC y la configuración de persistencia son compartidos. El registro técnico es transversal a los componentes. [Diagrama general](../diagramas/01-sistema.mmd) · [Diagrama de componentes](../diagramas/02-backend.mmd)

## Frontend y recorridos

React Router organiza las rutas de acceso, perfil, panel y los recorridos por rol. React Context mantiene el perfil y el estado autenticado de la pestaña. Los formularios y filtros conservan su propio estado. El cliente HTTP común usa el mismo origen, añade el token CSRF cuando procede y traduce las respuestas del contrato.

La inicialización consulta `GET /me`. Ante un 401 de sesión se retiran los datos autenticados y se solicita iniciar sesión. Ante un rechazo CSRF con estado de sesión dudoso, la SPA puede comprobar el perfil y renovar el token después de reconciliar el estado local. Si cambia el perfil, se desmontan las vistas anteriores y se vuelven a consultar los datos del nuevo ámbito. Un conflicto 409 permite renovar el detalle y decidir otra acción. Si una respuesta de mutación se pierde, se muestra un error de comunicación y se ofrece consultar el estado antes de un nuevo envío explícito. Un fallo de comunicación en un dato de perfil se presenta como fallo de comunicación y puede volver a consultarse.

Los secretos de sesión se gestionan mediante la cookie HttpOnly. El token CSRF se mantiene en memoria de la pestaña. Cada pestaña recupera su estado al inicializarse o al detectar pérdida de acceso. El navegador comparte las cookies de su origen, por lo que diferentes pestañas pueden mostrar estados distintos hasta volver a consultar. La interfaz mantiene el alcance y la inmutabilidad que aplica el servidor. [Contrato y recuperación](05-api.md#estado-de-la-spa-y-reintentos)

## Ejecución, configuración y reproducción

| Entorno | Configuración prevista |
|---|---|
| Desarrollo | Vite puede usar un proxy de mismo origen hacia Spring Boot por loopback. PostgreSQL 18 local usa UTF-8. |
| Demostración y evaluación | Una instancia Spring Boot sirve la SPA y la API bajo HTTPS con un certificado local confiable. PostgreSQL se instala localmente. |
| Reconstrucción | Maven Wrapper, catálogo de dependencias de Spring Boot, archivo de bloqueo de npm y migraciones de Flyway. La guía de implementación documentará el arranque, las versiones resueltas y los pasos de verificación. |

Java 21 es compatible con Spring Boot 3.5 y el Tomcat 10.1 incorporado. El catálogo de la rama utiliza Spring Security 6.5 e Hibernate 6.6. Se seleccionará springdoc 2.x compatible con Spring Boot 3.5. Se incluirá el módulo PostgreSQL de Flyway en una versión compatible con PostgreSQL 18 y con el arranque de Spring Boot, verificada aplicando la primera migración sobre una base vacía. Se usará el proveedor Bouncy Castle requerido por `Argon2PasswordEncoder`. La revisión documenta las familias de dependencias elegidas y reserva a la implementación la resolución y prueba de las versiones concretas. [Requisitos de Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/system-requirements.html) · [Versiones gestionadas](https://docs.spring.io/spring-boot/3.5/appendix/dependency-versions/coordinates.html) · [Compatibilidad de springdoc](https://springdoc.org/v2/faq.html) · [Módulo PostgreSQL de Flyway](https://documentation.red-gate.com/flyway/reference/database-driver-reference/postgresql-database)

Se documentarán las credenciales externas al repositorio, la base de datos de evaluación, la configuración de HTTPS, las cuentas sintéticas y los comandos de construcción, arranque y pruebas. Los entornos de prueba y de demostración se prepararán con datos sintéticos reconstruibles. La configuración exacta se fijará junto al software.

## Preparación de la verificación

Se utilizarán JUnit 5 y Mockito para pruebas unitarias, Spring Boot Test para integración y JaCoCo para observar la cobertura y localizar reglas sin ejercitar. Las pruebas relacionales y concurrentes se ejecutarán con PostgreSQL 18. Las pruebas E2E usarán Playwright. [Procedimiento de verificación y medición](../verificacion.md)

| Obligación | Evidencia prevista |
|---|---|
| Seguridad, perfil y credenciales | Acceso de los tres roles, caducidad, rotación del ID, protección CSRF, invalidación efectiva en dos clientes y límite de intentos separado. |
| Consistencia de negocio | Resultados de carreras representativas, rollback sin datos parciales, conservación al reiniciar y recuperación de referencias. |
| Facilidad de uso y accesibilidad | Ejecución de recorridos simulados conforme a SC-01 e inspección en los navegadores y resoluciones de la ERS. |
| Rendimiento y reproducibilidad | Muestras de listados y detalle según CA-18 y reconstrucción documentada de aplicación y pruebas desde una copia limpia según CA-22. |

## Discrepancias documentadas

El antecedente DIS-01 registra la indicación inicial de usar JWT. Se mantiene la decisión de autenticar con sesión de servidor, que en SC-03 se gestiona mediante el contenedor. DIS-02 y DIS-03 conservan la trazabilidad del ajuste de alcance y de la guía de entorno histórica. [Discrepancias de la línea base](../../v1.0/diseno/02-arquitectura.md#discrepancias-documentadas) · [Registro de SC-03](../revision-sc-03.md)

## Matriz de trazabilidad

La ERS identifica los métodos y los criterios correspondientes a cada requisito. Esta matriz enlaza los identificadores con el diseño, los recorridos y la evidencia previstos. [Matriz de la ERS](../../../requisitos/ERS_v1.2.md#92-matriz-de-trazabilidad-y-métodos)

| Requisitos | Diseño que los realiza | Casos y criterios |
|---|---|---|
| RF-01, RF-02, RF-03, RF-05, RF-21, RNF-01, RNF-02 | Identidad, sesión del contenedor, controles de credenciales, CSRF, perfil y revocación. DA-01, DEC-03 y DEC-04. [Seguridad](04-seguridad-y-concurrencia.md#sesiones-autenticación-y-csrf) | CU-01, CU-09 · CA-01, CA-04, CA-15, CA-16 |
| RF-04, RNF-03 | Rol general en la cadena y ámbito, propiedad, responsabilidad y DTO en servicios. DA-02, DEC-02, DEC-04 y DEC-09. [Autorización](04-seguridad-y-concurrencia.md#autorización-y-registro-técnico) | CU-01–CU-10 · CA-02, CA-09, CA-13, CA-17 |
| RF-06, RF-07 | Identidad y administración, inicialización, roles inmutables, mínimo activo y liberación de incidencias. DA-04, DEC-02, DEC-03, DEC-06 y DEC-07. [Consistencia](04-seguridad-y-concurrencia.md#consistencia-transaccional) | CU-04 · CA-03, CA-04, CA-12, CA-15, CA-22 |
| RF-08 | Catálogo, unicidad, mínimo activo y selección válida. DA-04, DEC-05 a DEC-07. [Modelo](03-dominio-y-datos.md#invariantes-y-responsables) | CU-02, CU-05, CU-06 · CA-05, CA-08, CA-12, CA-13 |
| RF-09, RF-10, RF-11, RF-12 | Alta, listado y detalle propios, comentario y visibilidad USER. DA-02, DA-03, DEC-06, DEC-08 y DEC-09. [Contrato](05-api.md#recursos-y-visibilidad) | CU-02, CU-03 · CA-02, CA-06, CA-10, CA-13 |
| RF-13, RF-14, RF-15 | Cola, detalle y filtros autorizados de soporte. DA-02, DA-07, DEC-05, DEC-06 y DEC-09. [Contrato](05-api.md#recursos-y-visibilidad) | CU-06, CU-07 · CA-02, CA-06, CA-07, CA-18 |
| RF-16, RF-17, RF-17.1, RF-17.2, RF-17.3 | Categoría, asunción, liberación y primera fecha de atención. DA-03–DA-05, DEC-06 a DEC-08. [Consistencia](04-seguridad-y-concurrencia.md#consistencia-transaccional) | CU-04, CU-06 · CA-08, CA-09, CA-12 |
| RF-18, RF-19, RF-19.1, RF-19.2, RF-19.3, RF-19.4 | Comentario en abierto, solución y cierre en la misma escritura, estado terminal. DA-03, DA-05, DEC-06 a DEC-08. [Ciclo de vida](../diagramas/08-ciclo-de-vida.mmd) | CU-03, CU-07, CU-08 · CA-10–CA-14 |
| RF-20, RNF-06, RNF-07 | Cuatro entidades persistentes e información técnica por logging. DA-10, DEC-02, DEC-06 y DEC-12. [Datos](03-dominio-y-datos.md) | Transversal · CA-14, CA-15 |
| RF-22 | Consulta de recuentos por rol y panel de entrada. DA-02, DEC-02, DEC-09 y DEC-10. [Frontend](#frontend-y-recorridos) | CU-10 · CA-17 |
| RF-23, RNF-04, RNF-05 | DTO y Bean Validation, manejo de excepciones, servicios transaccionales y conflictos. DA-05, DA-06, DEC-04 a DEC-09. [Errores](05-api.md#errores) | Transversal · CA-06, CA-12, CA-13, CA-15 |
| RNF-08 | Consultas del ámbito y procedimiento de carga local. DA-07, DEC-06 y DEC-12. [Evaluación](../verificacion.md#rendimiento-ca-18) | CU-03, CU-06 · CA-18 |
| RNF-09, RNF-10, RNF-11 | SPA, accesibilidad básica e inspección de recorridos en escritorio. DA-08, DEC-10 y DEC-12. [Evaluación](../verificacion.md#usabilidad-accesibilidad-y-compatibilidad) | CU-01–CU-10 · CA-19, CA-20, CA-21 |
| RNF-12 | JAR reproducible, migraciones, datos y preparación de un entorno limpio. DA-09, DEC-06, DEC-11 y DEC-12. [Ejecución](#ejecución-configuración-y-reproducción) | Transversal · CA-22 |

| Regla | Proyección en el diseño | Criterios |
|---|---|---|
| RN-01 | Rol fijo en la cuenta y acceso limitado a perfiles y ámbitos. | CA-02–CA-04 |
| RN-02 | Propietario y autores establecidos en servidor y protegidos por referencias y ámbito. | CA-02, CA-06, CA-10, CA-14 |
| RN-03 | Invariantes de transición, fechas y solución de la incidencia. | CA-06, CA-09, CA-11, CA-12 |
| RN-04 | Destino activo, mínimo del catálogo y prioridad inmutable. | CA-05, CA-06, CA-08, CA-12 |
| RN-05 | Asunción propia, liberación transaccional y conservación de referencias finales. | CA-04, CA-09, CA-11, CA-12 |
| RN-06 | Comentarios en abiertos y solución inmutable, nombres de presentación vigentes. | CA-05, CA-10, CA-11, CA-14 |
| RN-07 | Instantes UTC y orden determinista de la conversación. | CA-06, CA-10, CA-11, CA-14 |
| RN-08 | Revocación de sesiones y mínimo de ADMIN activos. | CA-01, CA-03, CA-04, CA-12, CA-16 |
