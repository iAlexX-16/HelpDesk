# Drivers arquitectónicos de HelpDesk

Parte de la línea base arquitectónica aprobada y congelada. La [ERS v1.1, §§1–9](../../../requisitos/ERS_v1.1.md) es la línea base vigente. Los DA identifican factores de diseño y conservan la trazabilidad con los identificadores de la ERS. [DAS v1.0](../DAS.md)

## Alcance e interesados

| Interesado | Preocupación que condiciona el diseño |
|---|---|
| USER solicitante | Registrar incidencias, consultar solo las propias y comunicarse con Soporte preservando la identidad de los técnicos. |
| AGENT de soporte | Operar sobre una cola común y conservar el significado de sus acciones cuando otros actores intervienen entre la lectura y la escritura. |
| ADMIN | Mantener cuentas y categorías dentro de su ámbito y conseguir que los efectos de la desactivación y la revocación se apliquen juntos. |
| Estudiante y tutor | El estudiante implementa y evalúa los escenarios en local, con apoyo del LLM para la evaluación de usabilidad. El tutor revisa el diseño y la evidencia del TFG. |

Las vistas de estructura, ejecución, datos y contrato responden a estas preocupaciones. Se toma de ISO/IEC/IEEE 42010:2022 el uso de interesados, preocupaciones y vistas, y de arc42 la organización de bloques, escenarios, despliegue y decisiones. [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html) · [Visión general de arc42](https://docs.arc42.org/overview/)

## Requisitos funcionales que condicionan el diseño

| ID | Driver | ERS y verificación prevista | Decisiones derivadas |
|---|---|---|---|
| DA-01 | Identidad, contraseña y sesión duradera. El acceso y el cambio propio comparten limitación. La sesión debe restaurarse tras un reinicio y admite revocación individual y global. | RF-01–RF-03, RF-05, RF-21, RN-08, RNF-01, RNF-02, RNF-06, CU-01 y CU-09, CA-01, CA-14–CA-16 | Spring Security y repositorio JDBC de sesiones, prueba CSRF vinculada al modo y clave de comparación común. DEC-03–DEC-05. |
| DA-02 | Autorización por rol, propiedad y responsabilidad. Listados, detalle, mutaciones, errores y paneles tienen ámbitos de visibilidad distintos. | RF-04, RF-10, RF-11, RF-13–RF-15, RF-17–RF-19, RF-22, RN-01, RN-02, RNF-03, CU-03, CU-06–CU-08 y CU-10, CA-02 y CA-17 | Comprobación en la entrada y en el caso de uso, consultas de alcance limitado y DTO por rol. La SPA aplica resultados a la generación del perfil verificado. DEC-02, DEC-04, DEC-09 y DEC-10. |
| DA-03 | Ciclo de vida y conservación. El cierre reúne solución, estado y datos finales. La conversación es inmutable y las referencias muestran sus nombres vigentes. | RF-09, RF-12, RF-16–RF-20, RN-02–RN-07, RNF-06, RNF-07, CU-02, CU-03 y CU-06–CU-08, CA-06 y CA-08–CA-14 | Incidencia como unidad de cambio, solución integrada y almacenamiento relacional. DEC-01, DEC-06 y DEC-08. |
| DA-04 | Administración y mínimos activos. Una desactivación puede afectar cuenta, sesiones e incidencias. Se preservan al menos una cuenta ADMIN activa y una categoría activa. | RF-06–RF-08, RF-20, RF-23, RN-04, RN-05, RN-08, RNF-05–RNF-07, CU-04 y CU-05, CA-03–CA-05, CA-12 y CA-14 | Colaboración de módulos y confirmación de los efectos y el registro en una transacción. DEC-02, DEC-06 y DEC-07. |

## Atributos de calidad y reglas transversales

| ID | Driver | ERS y verificación prevista | Decisiones derivadas |
|---|---|---|---|
| DA-05 | Integridad ante carreras. Sesión, recurso y precondición se comprueban en el orden de confirmación. Liberar y cerrar dependen de la asunción observada. | RF-02–RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-21, RF-23, RN-03–RN-08, RNF-05, §§8.1–8.2, CA-12 | Bloqueo asesor global y revisiones independientes con observación firmada. DEC-07 y DEC-08. |
| DA-06 | Validación, errores y resultados inciertos. SC-02 excluye U+0000 del texto ordinario y conserva la secuencia de la contraseña. El error depende del orden de §8.1. | §§3.3 y 8.1–8.2, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RN-07, RNF-01, RNF-04, CU-01–CU-09, CA-01, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15 y CA-16 | Captura reversible y validación tras decodificar, `text` con claves plegadas binarias, adaptador de errores común y recuperación explícita en la SPA. DEC-04, DEC-05, DEC-09 y DEC-10. |
| DA-07 | Rendimiento de consulta. La ERS fija 1.000 incidencias, diez sesiones y p95 ≤ 2 s por tipo y para el conjunto. | RF-10, RF-11, RF-13–RF-15, RF-22, RN-07, RNF-08, CU-03, CU-06 y CU-10, CA-07, CA-17 y CA-18 | Proyecciones acotadas, índices para cola y conversación y lecturas compartidas. DEC-06 y DEC-07. |
| DA-08 | Calidad de uso. SC-01 conserva los recorridos de los tres roles y fija inspección manual y E2E por el desarrollador con apoyo del LLM. El teclado y las resoluciones siguen sujetos a comprobación en Chrome y Firefox estables. | §8.1, RF-09, RF-19, RF-21, RF-22, RNF-09–RNF-11, §9.3, CU-01–CU-10, CA-19–CA-21 | Estado y controles por rol, errores corregibles y verificación reproducible por escenario. DEC-10 y DEC-12. |
| DA-10 | Trazabilidad y durabilidad operativas. Se conservan las referencias y los hechos de seguridad y administración permitidos, con correlación y retención operativa de 90 días. | RF-20, RF-23, RNF-04, RNF-06, RNF-07, §8.2, CA-12–CA-15 | Auditoría relacional con campos permitidos, separada de la conversación y coordinada con las escrituras. DEC-06 y DEC-07. |

## Restricciones de plataforma y condicionantes del proyecto

La ERS fija Java 21, Spring Boot 3, Spring Security, JPA, RBAC y REST con OpenAPI/Swagger. PostgreSQL 18 conserva negocio y sesiones. El frontend usa React, TypeScript, Vite, Tailwind CSS y shadcn/ui. JUnit 5, Mockito, JaCoCo y Spring Boot Test son herramientas de verificación establecidas. El diseño elige sus versiones y completa la estrategia E2E. [ERS, §§2.3–2.4](../../../requisitos/ERS_v1.1.md#23-restricciones-tecnológicas)

**DA-09.** Una organización, una cola y una demostración académica local con datos sintéticos. El TFG es individual y se desarrolla en Windows con Codex y Git. Se exige reconstruir el entorno desde una copia limpia y usar HTTPS durante la demostración y evaluación. El diseño deriva un monolito modular, un JAR con SPA integrada y PostgreSQL nativo. Las versiones fijadas y el procedimiento de arranque y evaluación se documentan en DEC-01, DEC-11 y DEC-12. Trazabilidad a §§1.1, 8.3 y 9.3, RF-06, RF-20, RNF-02, RNF-06, RNF-12, CA-14 y CA-22. [Despliegue](02-arquitectura.md#ejecución-configuración-y-reproducción) · [Instrucciones permanentes](../../../../AGENTS.md)

## Escenarios que guían las decisiones

| Situación y estímulo | Respuesta esperada que condiciona el diseño | Drivers |
|---|---|---|
| Una cuenta tiene dos sesiones y cambia su contraseña mientras llega una escritura protegida. | Se establece un orden de confirmación. Si la revocación confirma primero, la escritura recibe 401. Si confirma después, se conserva la escritura y se invalidan las dos sesiones. | DA-01, DA-05 |
| El mismo técnico libera y vuelve a asumir. Llega un cierre preparado con la asignación anterior. | Se rechaza con 409. Una solicitud de un tercero sobre una asignación ajena carece de permiso y recibe 403. | DA-02, DA-03, DA-05, DA-06 |
| Se desactiva un técnico mientras intenta cerrar un ticket. | Si la desactivación confirma primero, se rechaza el cierre. En el orden inverso se conserva el cierre y solo se liberan las incidencias abiertas del técnico. | DA-03, DA-04, DA-05 |
| Una reclasificación y la retirada de su categoría destino llegan a la vez. | Si la retirada confirma primero, la selección recibe 422. En el otro orden, el ticket conserva la referencia incluso después de la retirada. | DA-03–DA-06 |
| Se pierde la respuesta de un alta o una salida. | La interfaz comunica la incertidumbre. Facilita consultar el listado para el alta y permite reintentar la salida con la actividad protegida suspendida. | DA-01, DA-06, DA-08 |
| Otra pestaña intenta iniciar sesión durante una salida pendiente. | El cliente coordina las operaciones que pueden cambiar cookies y preserva la suspensión hasta resolver la salida. El servidor conserva la decisión sobre la vigencia. | DA-01, DA-06, DA-08 |
| Una pestaña cambia de cuenta mientras otra mantiene la vista anterior. | Se suspenden los envíos protegidos ordinarios y la aplicación de cualquier respuesta. La vista de cada generación muestra solo los datos de su perfil verificado. | DA-01, DA-02, DA-08 |
| Se recibe un escape JSON de U+0000. | El resultado es 422 para texto ordinario en la etapa semántica y 401 genérico para identificador de acceso ya interpretado y con CSRF válido. La contraseña conserva el carácter. | DA-01, DA-06 |
| Un USER abre un detalle cerrado tras reiniciar la aplicación y PostgreSQL. | Con cookie válida y cuenta activa, recupera conversación y solución con autorías públicas, instantes UTC y nombres vigentes de las referencias visibles. | DA-01–DA-03, DA-09 |
| Se miden listados y detalles con 1.000 incidencias y diez sesiones, en tres ejecuciones. | En cada ejecución, el p95 de listados, detalles y conjunto es ≤ 2 s. Se conservan muestras, condiciones y errores con el método de RNF-08. | DA-07, DA-09 |
| Se simulan las tareas críticas de los tres roles y se verifican teclado y resoluciones de 1280×720 y 1920×1080 en Chrome y Firefox estables. | Los controles esenciales están disponibles, etiquetados y con foco visible. Cada error de entrada se puede localizar y corregir. | DA-08 |

## Aspectos asignados al diseño

La ERS delega la estructura de componentes y capas, la persistencia física, las versiones menores y dependencias, el mecanismo de sesión y CSRF, la confirmación concurrente, la representación de la observación, las rutas y formatos JSON, la valoración de idempotencia, la configuración, el despliegue y la asignación de requisitos a componentes. La navegación y la configuración de los instrumentos de verificación se concretan a partir de los recorridos y criterios establecidos. Véanse [§§2.1, 2.3–2.4, 3.3, 7 y 8 de la ERS](../../../requisitos/ERS_v1.1.md) y el [registro de decisiones](../decisiones.md).
