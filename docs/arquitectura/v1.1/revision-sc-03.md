# SC-03. Revisión de requisitos y arquitectura de HelpDesk

**Fecha de elaboración y aprobación** 02/12/2026 · **Estado** SC-03 aprobada y líneas base congeladas.

**Trazabilidad** Sesión de Codex `01a23435-b2cc-72c3-9e6e-3f555f7af9e9` y [registro de cambios](../../requisitos/control-de-cambios.md#sc-03-simplificación-de-requisitos-y-arquitectura-para-su-adecuación-al-alcance-académico-del-tfg).

## Motivo y efecto sobre el alcance

La línea base cubre una organización, una cola de soporte y una demostración académica de una sola instancia con datos sintéticos. Obligaba además a desarrollar y comprobar protocolos propios para sesiones duraderas, peticiones, concurrencia, Unicode y sincronización de pestañas. Estas obligaciones afectaban a casi todos los accesos del servidor y multiplicaban los casos de aceptación. El TFG dispone de 297 horas. La planificación consultada reserva 40 horas a implementación y distingue el trabajo de arquitectura, diseño y pruebas. Esa disponibilidad orienta la selección de mecanismos estándar y la reducción de escenarios excepcionales.

Se propuso simplificar solo la documentación de la implementación, conservar el diseño anterior con menos pruebas o retirar las garantías accesorias desde la ERS. Se adoptó la última alternativa. Cada garantía eliminada se refleja en la ERS, el diseño, el contrato y el procedimiento de verificación. El alcance funcional conserva USER, AGENT y ADMIN, sus paneles y la separación de visibilidad. Incluye la gestión de cuentas y categorías, el alta y seguimiento, la conversación, la asunción y liberación, y el cierre con solución definitiva. Se retiran el filtro por responsable concreto y su selector. La administración propia de credenciales se concentra en el perfil y se prohíbe la autodesactivación.

## Inventario documental

| Acción | Archivos y efecto |
|---|---|
| Incorporar | [ERS v1.2](../../requisitos/ERS_v1.2.md), con requisitos, reglas, CU, criterios y matrices revisados. La ERS v1.1 se conserva como línea base histórica. |
| Versionar la arquitectura | [DAS](DAS.md), [decisiones](decisiones.md), [OpenAPI](openapi.yaml), [drivers](diseno/01-drivers-arquitectonicos.md), [arquitectura y matriz](diseno/02-arquitectura.md), [dominio y datos](diseno/03-dominio-y-datos.md), [seguridad y concurrencia](diseno/04-seguridad-y-concurrencia.md) y [contrato REST](diseno/05-api.md). Se conservan los equivalentes del [DAS v1.0](../v1.0/DAS.md). |
| Incorporar o sustituir en la nueva línea base | [Sistema](diagramas/01-sistema.mmd), [backend](diagramas/02-backend.mmd), [dominio](diagramas/03-dominio.mmd), [entidad-relación](diagramas/04-entidad-relacion.mmd), [asunción concurrente](diagramas/05-asuncion-concurrente.mmd), [desactivación](diagramas/06-desactivacion.mmd), [cambio propio de contraseña](diagramas/07-cambio-credencial.mmd) y [ciclo de vida](diagramas/08-ciclo-de-vida.mmd). La asignación observada y la coordinación entre pestañas se conservan como antecedentes. |
| Incorporar | [Procedimiento de verificación y medición](verificacion.md) y el presente inventario y justificación. |
| Actualizar | [README](../../../README.md), [AGENTS.md](../../../AGENTS.md) y [control de cambios](../../requisitos/control-de-cambios.md), con el estado y las referencias a las nuevas líneas base. |
| Conservar | ERS v1.0 y v1.1, DAS v1.0, diseño, OpenAPI y diagramas históricos, decisiones y evidencias previas. |

## Requisitos modificados por SC-03

Los 82 identificadores RF, RNF, RN, CU y CA se conservan. Se retiraron obligaciones dentro de los requisitos afectados. El perfil integra la consulta y el cambio de contraseña con RF-05 y RF-21 diferenciados.

| Ámbito e identificadores | Simplificación incorporada | Garantías y aceptación |
|---|---|---|
| Sesiones y credenciales · RF-01–RF-05, RF-07, RF-21, RN-08, RNF-01 y RNF-02 | Sesión de contenedor con caducidad por inactividad, cookie de sesión y revocación tras la confirmación del cambio. Se retiran la restauración de sesiones tras reiniciar o reabrir el navegador, su conservación histórica y el orden global de revocaciones. | Continuidad al navegar y recargar, salida, invalidación de todas las sesiones por desactivación o credenciales, protección frente a fijación, CSRF, HTTPS y autorización en servidor. CU-01, CU-04, CU-09 y CA-01, CA-04, CA-15, CA-16. |
| Administración y concurrencia · RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-23, RN-03–RN-06, RN-08 y RNF-05 | Se retiran intención firmada, precedencia entre confirmaciones, valores observados en administración y combinaciones exhaustivas. La versión detecta acciones obsoletas. Se prohíben autodesactivación y restablecimiento administrativo propio. | Asunción y cierre atómicos, terminalidad, un responsable, liberación del técnico desactivado, categorías activas en nuevas selecciones y mínimos activos. CU-02–CU-08 y CA-03–CA-05, CA-08–CA-13. |
| Dominios y errores · ERS §§3.3 y 8.1, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23 y RNF-04 | Se retiran 422, precedencia exhaustiva, plegado Unicode y claves binarias. Identificador ASCII y rechazo explícito de U+0000 en todo texto. | Campos obligatorios, longitudes, enumeraciones, unicidad, acentos, 404 equivalente y errores uniformes. CA-02, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15, CA-16. |
| Limitación · RF-01, RF-21, RNF-01 | Cinco fallos consecutivos, quince minutos y contadores independientes en memoria por cuenta. Se retiran ventana móvil y persistencia de bloqueos. | Rechazo genérico y limitación de la comprobación de la contraseña actual. Se conserva la política de longitud y Argon2id con sal individual. CA-15 y CA-16. |
| Historial y registro · RF-20, RF-23, RN-07, RNF-06, RNF-07 y §8.2 | Historial funcional en PostgreSQL y registro técnico convencional. Se retiran la tabla operativa, sus correlaciones, los valores antes y después, la retención de 90 días y la precisión fija de milisegundos. | Persistencia de negocio y referencias, conservación de UTC y registros de éxito posteriores al commit con exclusión de secretos y contenido privado. CA-14 y CA-15. |
| Cola y atención · RF-12, RF-13–RF-15, RF-19.2 y RN-06 | Se retiran el filtro por responsable concreto y su selector. La respuesta del solicitante se recoge en la conversación y el responsable decide el cierre. | Búsqueda por asunto o ID, filtros AND, modos todos, propios y sin asignar, conversación y cierre con solución. CU-03, CU-06–CU-08, CA-07, CA-10 y CA-11. |
| Rendimiento y calidad de uso · RNF-08–RNF-12 | Se trasladan protocolo de carga y detalle de configuración a la verificación. Se comprueban recorridos principales de Chrome y Firefox. | p95 ≤ 2 s por tipo de consulta, 1.000 incidencias, diez usuarios concurrentes, SC-01, accesibilidad básica y arranque reproducible. CA-18–CA-22. |

RF-10, RF-11, RF-14, RF-18 y RF-22 conservan las funciones de consulta, comunicación y panel. Sus criterios y referencias se ajustan cuando intervienen validación, privacidad o concurrencia. Se conservaron también ACT-01–ACT-03 y N-01–N-07.

## Decisiones arquitectónicas

Cada DEC aprobado documenta problema, restricciones, alternativas, decisión, consecuencias y enlaces de diseño. Se conserva el estado de las decisiones anteriores en el registro histórico. [Registro completo de decisiones](decisiones.md)

| Decisión | Tratamiento e impacto |
|---|---|
| DEC-01 | Se conserva el monolito modular con SPA, PostgreSQL y despliegue único. |
| DEC-02 | Controladores REST convencionales y colaboración explícita del servicio administrativo con identidad e incidencias. |
| DEC-03 | Sesiones HTTP del contenedor con registro y filtro de expiración de Spring Security. La revocación bloquea las nuevas peticiones. |
| DEC-04 | Cadena de seguridad, endpoint de token CSRF de sesión y validación de Spring MVC. |
| DEC-05 | Comparación con `lower` y una colación incorporada de PostgreSQL, dominios simples y codificación íntegra de las contraseñas. |
| DEC-06 | Se mantienen JPA, Flyway y PostgreSQL. Se reserva SQL específico para necesidades justificadas de persistencia. |
| DEC-07 | Se retira el bloqueo asesor global. Se combinan transacciones, bloqueos de fila y serialización local de escrituras de identidad y catálogo. |
| DEC-08 | Una versión JPA por incidencia sustituye las revisiones separadas y las observaciones firmadas. |
| DEC-09 | Se conservan REST y DTO por rol. Se simplifican errores y se comprueba el estado antes de repetir una mutación incierta. |
| DEC-10 | Context, Router y cliente HTTP por pestaña. Se retiran Web Locks y la coordinación persistente. |
| DEC-11 | Una instancia local con HTTPS para la evaluación. Se mantienen los mecanismos de construcción reproducible. |
| DEC-12 | Pruebas representativas y evidencia trazable. Se conserva SC-01 y se traslada la metodología de carga al procedimiento. |

## Modelo, contrato y diagramas

- **Modelo de datos.** El diseño pasa de siete a cuatro entidades persistentes. Se retiran `server_session`, `access_throttle` y `operational_event`, las revisiones de asignación y categoría, las claves binarias de comparación y los campos de huellas o pruebas propias. Se conserva la solución como parte de Incidencia y se incorpora su versión JPA. Se mantienen claves primarias, foráneas, unicidad y restricciones de coherencia de estado. [Dominio y persistencia](diseno/03-dominio-y-datos.md)
- **API.** Pasa de 23 rutas y 28 operaciones a 22 rutas y 27 operaciones al retirar `GET /support/responsibles`. Se mantiene `/api/v1`. Se sustituyen `HDSESSION` y `HDCSRF` por la gestión servlet con `JSESSIONID` y el token CSRF estándar. Se retiran `X-Ticket-Observation`, `observation`, `observedName`, `observedActive` y la exigencia de correlación HTTP. La versión es un entero del detalle técnico y un parámetro de las cuatro acciones que la necesitan. Los DTO públicos mantienen seudónimos de autoría y limitan datos y permisos por rol. [OpenAPI 1.2.0](openapi.yaml)
- **Diagramas.** Las vistas de sistema, backend, dominio como modelo conceptual y entidad-relación se actualizaron al nuevo alcance. La asunción concurrente emplea versión JPA. Desactivación y cambio propio muestran la frontera entre transacción y efectos de sesión. El ciclo de vida se enlaza desde el DAS y coincide con la figura de la ERS. Se conserva la secuencia de cambio de credencial porque ilustra revocación global y cierre propio tras commit. El escenario de comentario frente a cierre se describe en la verificación. [Diagramas Mermaid](diagramas/)
- **Pruebas.** Se conservan pruebas de unidad, integración en PostgreSQL, Playwright, cobertura como diagnóstico y evaluación manual. Se concentran la concurrencia y los errores en casos representativos. El procedimiento de CA-18 especifica muestra, calentamiento, reparto, percentiles, errores y datos repetibles. SC-01 recoge resultados de inspección y recorridos simulados por el desarrollador con apoyo del LLM. [Verificación prevista](verificacion.md)

## Complejidad, elecciones y riesgos

| Aspecto | Coste en la línea base anterior | Resultado y riesgo residual |
|---|---|---|
| Acceso | Protocolos propios de sesión y CSRF, almacenamiento durable y coordinación avanzada de navegador. | Se reutiliza el ciclo de vida de Spring Security. Queda por probar la configuración conjunta de registro, filtro, cambio de ID y CSRF. Una sesión puede caducar y las pestañas pueden mostrar estados distintos hasta volver a consultar. |
| Concurrencia | Orden global, precondiciones firmadas y pruebas de múltiples órdenes de confirmación. | Compiten versiones de una incidencia o filas de las que depende una escritura. Las operaciones obsoletas pueden rechazarse aunque el usuario vuelva a poder ejecutarlas tras actualizar el detalle. El diseño de mínimos y de revocación presupone una instancia. |
| Texto y almacenamiento | Dependencia especializada y claves binarias para equivalencias Unicode. | Comparación con minúsculas de PostgreSQL y validación común. Algunas grafías antes equivalentes se tratarán como nombres distintos. La longitud se mantiene en puntos de código. |
| Evidencia | Auditoría relacional y combinaciones exactas de validación, errores y carreras. | Logging de diagnóstico e integración centrada en invariantes. Se observarán los casos que realmente se ejecuten, incluida la facilidad de uso de los recorridos simulados. |
| Rendimiento y despliegue | Bloqueos generalizados y protocolo experimental dentro de la ERS. | Las lecturas quedan fuera de la serialización local. La latencia, la compatibilidad de dependencias y el certificado deben comprobarse en el entorno de evaluación. |

Se eligió una caducidad inicial de 30 minutos, `SameSite=Lax`, el token CSRF de sesión con `GET /csrf`, limitación por ID de cuenta conocida también para el cambio propio y una comparación de texto con `pg_c_utf8`. Se adoptó la validación de longitud antes y después del recorte de texto de negocio, el 400 para datos inválidos y el 409 para conflictos o un destino de categoría que no está disponible. La versión se transmite como parámetro de consulta para conservar las rutas y el DELETE de liberación sin cuerpo. Los comentarios coordinan la versión en servidor y el DTO de USER queda limitado a datos funcionales públicos. Los monitores locales acotan la carrera de registro o retirada de sesiones y los mínimos activos. Se conservaron las dos resoluciones de escritorio de la ERS v1.1 limitando la comprobación a los recorridos principales.

## Impacto pendiente de implementación

El inventario inicial localizó productos de especificación y diseño. Las futuras tareas de código deberán establecer migraciones, repositorios, restricciones, servicios, sesión y seguridad, DTO, interfaz y suites tomando la línea base que se apruebe. La primera integración deberá comprobar revocación efectiva, limpieza y renovación de CSRF con dos clientes reales, así como la protección de los recursos tras reactivar o cambiar una credencial. La integración con PostgreSQL deberá comprobar el incremento de versión al comentar, las carreras de CA-12 y los mínimos activos con transacciones independientes. Deberán resolverse las dependencias, reconstrucción, HTTPS, recorridos y mediciones.

## Comprobaciones documentales de la propuesta

### OpenAPI y DTO

Se validó OpenAPI 3.1.1 con el esquema oficial `schema-base/2026-11-05` mediante jsonschema 4.26.0, con cero errores. Con YAML 2.9.0 y Ajv 8.18.0 se comprobaron claves duplicadas, 22 rutas, 27 `operationId` únicos, 326 referencias internas, 45 esquemas y 57 casos sintéticos de datos. Se verificaron parámetros de ruta, roles, seguridad, respuestas y las cuatro operaciones que reciben `version`. Los casos de datos comprobaron, entre otros, límites Unicode, U+0000, formas de error y que los DTO conservan la visibilidad por rol. La revisión corrigió una mención a un campo independiente de solicitante en el detalle técnico. Se conserva la identidad de los autores en la conversación de soporte. [Esquema oficial de OpenAPI](https://spec.openapis.org/oas/3.1/schema-base/2026-11-05)

### Diagramas Mermaid

Mermaid 11.15.0 interpretó y renderizó en SVG las ocho fuentes del DAS y el contexto de la ERS con Edge 158. La figura del ciclo de vida de la ERS coincide con la fuente que enlaza el DAS. Se cotejaron las relaciones de cuenta, categoría, incidencia y comentario con el modelo y las secuencias con el contrato y las transacciones descritas.

### Trazabilidad, enlaces y líneas base

Se compararon los 82 identificadores RF, RNF, RN, CU y CA con la ERS v1.1. Se comprobó su cobertura en las matrices de necesidades, aceptación y arquitectura según el ámbito de cada matriz, así como las referencias de las 27 operaciones de OpenAPI. Se conservaron los 10 drivers DA y las 12 decisiones DEC. La comprobación de rutas y anclas locales examinó 297 enlaces en 22 archivos Markdown y encontró cero roturas.

La búsqueda global de mecanismos retirados localizó referencias en las líneas base, su control de cambios y las explicaciones de SC-03. Las menciones en el diseño propuesto corresponden a alternativas descartadas o al rechazo vigente de U+0000. Se compararon 29 sumas SHA-256 de los productos congelados, su PDF existente y los historiales previos. Coincidieron con las copias al iniciar la revisión. El commit local `4209128` coincidía con `main` en GitHub. Las líneas base congeladas incluían cambios previos en el árbol de trabajo. Se comprobó que `docs/referencias/` carece de archivos seguidos por Git.

## Comprobaciones aisladas de tecnologías

Con Java 21 y Spring Boot 3.5.16 se ensayó la configuración de sesión en un servidor temporal sobre loopback con un principal sintético. Se comprobó que el acceso renueva el ID de sesión y el token CSRF, que una petición con el token anterior se rechaza, que dos clientes registrados pierden acceso después de marcar las sesiones como expiradas y que los manejadores invalidan esas sesiones HTTP y retiran sus entradas del registro. Un nuevo acceso recuperó el perfil tras obtener un token vigente. En el primer ensayo HTTP, el manejo por defecto de la denegación devolvió 401 en un acceso que carecía de CSRF. La repetición con respuesta directa del manejador devolvió el 403 previsto. [Sesiones en Spring Security 6.5](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/session-management.html) · [CSRF en Spring Security 6.5](https://docs.spring.io/spring-security/reference/6.5/servlet/exploits/csrf.html)

Con PostgreSQL 18.7 en un clúster UTF-8 temporal se comprobó que `lower` con `pg_c_utf8` iguala «ÁRBOL» y «árbol», los distingue de «arbol» y permite buscar una subcadena literal con guion bajo y porcentaje. Un índice con unicidad sobre esa expresión admitió las dos grafías que se distinguen por el acento y rechazó la duplicación por mayúsculas. [Colaciones de PostgreSQL 18](https://www.postgresql.org/docs/18/collation.html#COLLATION-MANAGING-STANDARD)

Estas pruebas corresponden a componentes aislados. La aceptación de HelpDesk requiere implementar la aplicación y ejecutar los criterios de la ERS. [Verificación de producto prevista](verificacion.md)

## Análisis de la interacción

La petición delimitó de forma explícita los mecanismos que debían retirarse y las garantías que debían conservarse. La inspección detectó una línea base arquitectónica congelada en el árbol de trabajo con cambios previos al encargo. Se eligieron archivos versionados para proponer los cambios y permitir cotejar ambos diseños sin sustituir el material de partida.

Al concretar la propuesta aparecieron dos casos que una sustitución mecánica habría dejado incompletos. Marcar sesiones expiradas requiere instalar el filtro que las rechaza. Versionar la entidad Incidencia requiere incrementar su versión dentro de la transacción que añade un comentario. El análisis del DTO público restringió la versión a soporte para preservar la privacidad. El contraste con el contrato y con una configuración aislada de Spring permitió corregir la referencia a solicitante y fijar la respuesta directa de los manejadores de seguridad. Las pruebas de integración permitirán observar ese comportamiento en la aplicación. La propuesta pasó después a la aprobación del usuario. La sesión carece de una medida empírica del esfuerzo ahorrado.

Se comprobó la identidad de la sesión en Codex y se consultaron los historiales sincronizados y los chats locales activos y archivados accesibles. Se conserva el título del chat mientras quede pendiente comprobar las sesiones del otro equipo para asignar el número correlativo.

SpecStory exportó la sesión por UUID sin sincronización en la nube y se verificó que el Markdown contiene el resultado de la revisión. El primer intento falló porque el entorno denegó una operación del caché del redactor automático. Se recuperó la exportación local y se preparó la copia privada `SC-03-01a23435-b2cc-72c3-9e6e-3f555f7af9e9-revisada.md` con comprobación de patrones de credenciales y retirada de referencias locales privadas. Se conservó intacta la exportación original. Ambas copias están excluidas de Git.

## Cierre editorial y congelación

El 02/12/2026 el usuario aprobó expresamente SC-03 y precisó el alcance editorial antes de congelar la ERS v1.2, el DAS v1.1 y OpenAPI 1.2.0. La intervención humana validó las simplificaciones e indicó que el DAS debía explicar la arquitectura completa sin depender de las notas de diseño. La aprobación corresponde a requisitos y decisiones. Quedan pendientes la implementación y la aceptación del producto. [Registro de aprobación](../../requisitos/control-de-cambios.md#sc-03-simplificación-de-requisitos-y-arquitectura-para-su-adecuación-al-alcance-académico-del-tfg)

Se consultaron los apartados de Laura Castellano Ibarrola sobre la visión del sistema, los requisitos, los casos de uso y la arquitectura. Se tomó como referencia su orden expositivo y el uso de enunciados directos. En la ERS, los actores y casos de uso se presentan mediante párrafos y las tablas se reservan para permisos, datos, transiciones, errores y trazabilidad. En el DAS se integran el funcionamiento de los componentes, la API, el modelo de datos, la seguridad, la concurrencia, el despliegue y la verificación. Sus ocho diagramas se incorporaron con título y explicación y se conservaron sus fuentes independientes.

Los cambios de cierre en los cinco documentos de diseño, las decisiones, el procedimiento de verificación y OpenAPI afectan al control documental y a las referencias vigentes. Las rutas, los esquemas, las decisiones y las condiciones técnicas de SC-03 se mantienen. La planificación consultada es material local de referencia y conserva el reparto de horas del TFG. En el repositorio no se localizó un plan versionado con referencias que migrar.

### Archivos consolidados

| Ámbito | Archivos actualizados en el cierre |
|---|---|
| Control e índice | `README.md`, `AGENTS.md` y `docs/requisitos/control-de-cambios.md`. |
| Líneas base vigentes | `docs/requisitos/ERS_v1.2.md`, `docs/arquitectura/v1.1/DAS.md` y `docs/arquitectura/v1.1/openapi.yaml`. |
| Documentación de apoyo | `decisiones.md`, `verificacion.md` y `diseno/01-drivers-arquitectonicos.md`, `diseno/02-arquitectura.md`, `diseno/03-dominio-y-datos.md`, `diseno/04-seguridad-y-concurrencia.md` y `diseno/05-api.md`, bajo `docs/arquitectura/v1.1/`. |
| Evidencia de la revisión | El presente registro de SC-03. Las exportaciones de SpecStory se conservan en local. |

### Comprobaciones de los archivos definitivos

**Requisitos y trazabilidad.** El cotejo editorial se realizó contra la propuesta aprobada. Se comprobó el conjunto de 82 identificadores RF, RNF, RN, CU y CA y se compararon las 22 filas de aceptación, las asociaciones de las siete necesidades con sus requisitos y los vínculos de los diez CU. Se conservaron los diez drivers y las doce decisiones. Se comprobó la cobertura de las condiciones de roles, sesiones, privacidad, ciclo de vida, concurrencia, datos, rendimiento y aceptación.

**Autonomía y referencias.** El DAS contiene los apartados de control, alcance, drivers, diseño, API, persistencia, seguridad, concurrencia, despliegue, decisiones, riesgos y trazabilidad. Su exposición carece de enlaces y dependencias de lectura a archivos auxiliares. La comprobación de 272 enlaces y anclas locales de 22 documentos encontró cero roturas. Las menciones a mecanismos retirados que permanecen en el material vigente pertenecen a la exposición de alternativas descartadas.

**OpenAPI.** Se repitió la validación del esquema oficial OpenAPI 3.1.1 y se obtuvieron cero errores. Se comprobaron 22 rutas, 27 identificadores de operación únicos, 326 referencias internas, 45 esquemas y 57 casos sintéticos. La comparación estructural con el contrato sometido a aprobación confirmó que los cambios se limitan al comentario inicial y la descripción de estado.

**Diagramas.** Los ocho bloques Mermaid del DAS coinciden con sus fuentes independientes. El ciclo de vida también coincide con el de la ERS. Mermaid 11.15.0 interpretó y renderizó esas ocho figuras y el contexto de la ERS.

**Integridad histórica.** Las 31 sumas SHA-256 de los productos y evidencias anteriores comprobados coinciden con las copias al iniciar el cierre. Los archivos definitivos de la ERS, el DAS y OpenAPI tienen sus huellas en el control de cambios. El cierre se realizó en la copia de trabajo local.

Estas comprobaciones corresponden a los documentos definitivos. Los ensayos aislados de Spring y PostgreSQL se conservan como evidencia de la revisión anterior. Quedan pendientes el desarrollo de HelpDesk, la integración, los recorridos de aceptación y la medición de rendimiento.

### Evidencia de la aprobación

Se exportó de nuevo la sesión `01a23435-b2cc-72c3-9e6e-3f555f7af9e9` con SpecStory en una carpeta local de cierre y se comprobó que contiene la aprobación expresa y el resultado. Volvió a fallar el caché del redactor automático. Se preparó la copia privada `SC-03-01a23435-b2cc-72c3-9e6e-3f555f7af9e9-aprobacion-revisada.md` mediante la comprobación de patrones de credenciales y la retirada de referencias locales privadas. Se conservaron las dos exportaciones y sus copias revisadas fuera de Git. La numeración del chat sigue pendiente de consultar los historiales del otro equipo.
