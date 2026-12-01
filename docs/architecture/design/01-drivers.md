# Drivers arquitectónicos de HelpDesk

Propuesta T3 para revisión humana. Fuente de la revisión [ERS v1.1, §§1–9](../../requisitos/ERS_v1.1.md), pendiente de aprobación formal. Los DA identifican factores de diseño y conservan la trazabilidad con los identificadores de la ERS.

## Alcance e interesados

| Interesado | Preocupación que condiciona el diseño |
|---|---|
| USER solicitante | Registrar incidencias, consultar solo las propias y comunicarse con Soporte preservando la identidad de los técnicos. |
| AGENT de soporte | Operar sobre una cola común y conservar el significado de sus acciones cuando otros actores intervienen entre la lectura y la escritura. |
| ADMIN | Mantener cuentas y categorías dentro de su ámbito y conseguir que los efectos de la desactivación y la revocación se apliquen juntos. |
| Estudiante, tutor y evaluador | Poder implementar, reproducir e inspeccionar el sistema en un equipo local, relacionar las decisiones con la ERS y obtener evidencias de aceptación. |

Las vistas de estructura, ejecución, datos y contrato responden a estas preocupaciones. Se toma de ISO/IEC/IEEE 42010:2022 el uso de interesados, preocupaciones y vistas, y de arc42 la organización de bloques, escenarios, despliegue y decisiones. [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html) · [Visión general de arc42](https://docs.arc42.org/overview/)

## Drivers y efecto sobre la arquitectura

| ID | Driver | Influencia en el diseño | ERS y verificación prevista |
|---|---|---|---|
| DA-01 | Identidad, contraseña y sesión duradera | La autenticación necesita credenciales derivadas, limitación compartida entre acceso y cambio propio, cookie opaca y un registro de sesión que sobreviva al reinicio y permita revocar de inmediato. | RF-01–RF-03, RF-05, RF-21, RN-08, RNF-01, RNF-02, RNF-06, CU-01 y CU-09, CA-01, CA-14–CA-16 |
| DA-02 | Autorización y confidencialidad | El servidor combina rol, visibilidad, propiedad, responsabilidad y estado. Los listados, el detalle, las mutaciones, los errores y los paneles requieren proyecciones y controles específicos. | RF-04, RF-10, RF-11, RF-13–RF-15, RF-17–RF-19, RF-22, RN-01, RN-02, RNF-03, CU-03, CU-06–CU-08 y CU-10, CA-02 y CA-17 |
| DA-03 | Atención de incidencias y conservación | La incidencia es la unidad del ciclo de vida. La categoría se puede reclasificar, el historial funcional se conserva y el cierre reúne solución y datos finales en una sola escritura. | RF-09, RF-12, RF-16–RF-20, RN-02–RN-07, RNF-06, RNF-07, CU-02, CU-03 y CU-06–CU-08, CA-06 y CA-08–CA-14 |
| DA-04 | Administración y mínimos activos | Las cuentas y las categorías tienen referencias duraderas. Desactivar un técnico coordina identidad, incidencias y registro operativo. Los mínimos de ADMIN y categoría activa son restricciones entre filas. | RF-06–RF-08, RF-20, RF-23, RN-04, RN-05, RN-08, RNF-05–RNF-07, CU-04 y CU-05, CA-03–CA-05, CA-12 y CA-14 |
| DA-05 | Atomicidad, carreras e intención observada | La sesión, las precondiciones y los cambios deben pertenecer al mismo orden de confirmación. Liberar y cerrar necesitan identificar una asunción concreta. La reclasificación necesita reconocer el origen observado. | RF-02–RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-21, RF-23, RN-03–RN-08, RNF-05, §§8.1–8.2, CA-12 |
| DA-06 | Contrato de validación y errores | Los controles siguen la precedencia de la ERS. Se rechaza U+0000 en texto ordinario y se conserva la secuencia exacta de la contraseña. Unicode, plegado, identificadores y serialización UTC tienen una convención común. La interfaz gestiona resultados inciertos. | §3.3, §§8.1–8.2, RF-01, RF-09, RF-15, RF-21, RF-23, RN-07, RNF-01, RNF-04, CU-01, CU-02, CU-06, CA-06, CA-13, CA-15 y CA-16 |
| DA-07 | Consulta, búsqueda y rendimiento | Las consultas deben seleccionar campos autorizados, favorecer el orden de la cola y del historial y evitar una consulta por cada fila. El ensayo fija 1.000 incidencias, diez sesiones y p95 ≤ 2 s. | RF-10, RF-11, RF-13–RF-15, RF-22, RN-07, RNF-08, CU-03, CU-06 y CU-10, CA-07, CA-17 y CA-18 |
| DA-08 | Calidad de uso de la aplicación web | Se verifican los recorridos críticos de los tres roles con datos sintéticos, inspección manual de la interfaz y E2E en un entorno local, aislado y reproducible. Los controles de teclado y las resoluciones se comprueban según RNF-10 y RNF-11 en Firefox y Chrome estables. | §8.1, RF-09, RF-19, RF-21, RF-22, RNF-09–RNF-11, CA-19–CA-21 |
| DA-09 | Restricciones de producto, plataforma y reproducción | Una organización, una cola, ejecución local con datos sintéticos, Java 21 y Spring Boot 3, PostgreSQL 18, React y REST. Se favorecen dos procesos de ejecución y un procedimiento de inicialización versionable. | §§1.1, 2.3–2.4 y 8.3, RF-06, RF-20, RNF-02, RNF-06, RNF-12, CA-14 y CA-22 |
| DA-10 | Evidencia operativa de alcance restringido | Los hechos de seguridad y administración necesitan correlación, exclusión de secretos y contenido de negocio, conservación de 90 días e inspección técnica fuera de la aplicación. | RF-20, RF-23, RNF-04, RNF-07, §8.2, CA-12–CA-15 |

## Escenarios que guían las decisiones

| Situación y estímulo | Respuesta esperada que condiciona el diseño | Drivers |
|---|---|---|
| Una cuenta tiene dos sesiones y cambia su contraseña mientras llega una escritura protegida. | Se establece un orden de confirmación. Si la revocación confirma primero, la escritura recibe 401. Si confirma después, se conserva la escritura y se invalidan las dos sesiones. | DA-01, DA-05 |
| El mismo técnico libera y vuelve a asumir; llega un cierre preparado con la asignación anterior. | Se rechaza con 409. Una solicitud de un tercero sobre una asignación ajena carece de permiso y recibe 403. | DA-02, DA-03, DA-05, DA-06 |
| Se desactiva un técnico mientras intenta cerrar un ticket. | Si la desactivación confirma primero, se rechaza el cierre. En el orden inverso se conserva el cierre y solo se liberan las incidencias abiertas del técnico. | DA-03, DA-04, DA-05 |
| Una reclasificación y la retirada de su categoría destino llegan a la vez. | Si la retirada confirma primero, la selección recibe 422. En el otro orden, el ticket conserva la referencia incluso después de la retirada. | DA-03–DA-06 |
| Se pierde la respuesta de un alta o una salida. | La interfaz comunica la incertidumbre. Facilita consultar el listado para el alta y permite reintentar la salida con la actividad protegida suspendida. | DA-01, DA-06, DA-08 |
| Un USER abre un detalle cerrado tras reiniciar la aplicación y PostgreSQL. | Con cookie válida y cuenta activa, recupera conversación y solución con autorías públicas, instantes UTC y nombres vigentes de las referencias visibles. | DA-01–DA-03, DA-09 |
| Se miden listados y detalles con 1.000 incidencias y diez sesiones, en tres ejecuciones. | En cada ejecución, el p95 de listados, detalles y conjunto es ≤ 2 s. Se conservan muestras, condiciones y errores con el método de RNF-08. | DA-07, DA-09 |
| Se simulan las tareas críticas de los tres roles y se verifican teclado y resoluciones de 1280×720 y 1920×1080 en Chrome y Firefox estables. | Los controles esenciales están disponibles, etiquetados y con foco visible. Cada error de entrada se puede localizar y corregir. | DA-08 |

## Aspectos asignados al diseño

La ERS delega la estructura de componentes y capas, la persistencia física, las versiones menores y dependencias, el mecanismo de sesión y CSRF, la confirmación concurrente, la representación de la observación, las rutas y formatos JSON, la valoración de idempotencia, la configuración, el despliegue y la asignación de requisitos a componentes. La navegación y la configuración de los instrumentos de verificación se concretan a partir de los recorridos y criterios establecidos. Véanse [§§2.1, 2.3–2.4, 3.3, 7 y 8 de la ERS](../../requisitos/ERS_v1.1.md) y el [registro de decisiones](../decisiones.md).
