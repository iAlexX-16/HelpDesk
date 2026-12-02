# Drivers arquitectónicos de HelpDesk

Material de diseño del DAS v1.1, aprobado y congelado mediante SC-03. Los identificadores DA enlazan la [ERS v1.2](../../../requisitos/ERS_v1.2.md) con las decisiones. [DAS](../DAS.md) · [Decisiones](../decisiones.md)

## Interesados

| Interesado | Necesidad que condiciona el diseño |
|---|---|
| USER | Dar de alta y seguir incidencias propias, consultar las respuestas y la solución con autorías públicas. |
| AGENT | Localizar incidencias en la cola, asumir responsabilidad y atender o cerrar casos sin comprometer su consistencia. |
| ADMIN | Mantener cuentas y categorías, proteger los mínimos activos y aplicar los efectos de la desactivación. |
| Estudiante y tutor | Reconstruir la demostración, verificar los recorridos y evaluar las decisiones con evidencias proporcionadas al TFG. |

## Drivers y decisiones

| ID | Driver y respuesta esperada | Trazabilidad | Decisiones |
|---|---|---|---|
| DA-01 | Acceso, sesiones y credenciales. Mantener el acceso durante la navegación, limitar intentos e invalidar una sesión o todas las de una cuenta según la operación. | RF-01–RF-03, RF-05, RF-07, RF-21, RN-08, RNF-01, RNF-02, CU-01, CU-09, CA-01, CA-04, CA-15, CA-16 | DEC-03, DEC-04, DEC-10 |
| DA-02 | Privacidad y permisos. Limitar en servidor las consultas, cambios, errores y recuentos a los ámbitos del actor. | RF-04, RF-10–RF-19, RF-22, RN-01, RN-02, RNF-03, CU-03, CU-06–CU-08, CU-10, CA-02, CA-17 | DEC-02, DEC-04, DEC-09 |
| DA-03 | Ciclo de vida y referencias. Persistir la conversación inmutable y cerrar con solución, responsable y fechas en una operación. | RF-09, RF-12, RF-16–RF-20, RN-02–RN-07, RNF-05, RNF-06, CU-02, CU-03, CU-06–CU-08, CA-06, CA-08–CA-14 | DEC-01, DEC-06, DEC-08 |
| DA-04 | Administración. Preservar un ADMIN y una categoría activos, y liberar solo las incidencias abiertas al desactivar un AGENT. | RF-06–RF-08, RF-23, RN-04, RN-05, RN-08, RNF-05, CU-04, CU-05, CA-03–CA-05, CA-12 | DEC-02, DEC-03, DEC-06, DEC-07 |
| DA-05 | Concurrencia. Mantener estado, propiedad y responsabilidad, confirmar cambios atómicos y rechazar conflictos con el recurso. | RF-04, RF-07–RF-09, RF-12, RF-16–RF-19, RF-23, RN-03–RN-05, RNF-05, CA-12 | DEC-06, DEC-07, DEC-08 |
| DA-06 | Validación y comunicación. Aplicar dominios simples y errores uniformes. Informar al usuario si debe corregir datos o comprobar el resultado. | ERS §§3.3 y 8.1, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RNF-01, RNF-04, CA-13, CA-15, CA-16 | DEC-04, DEC-05, DEC-09, DEC-10 |
| DA-07 | Rendimiento de consulta. Cumplir p95 ≤ 2 s para listados y detalle con 1.000 incidencias sintéticas y diez usuarios concurrentes. | RF-10, RF-11, RF-13–RF-15, RNF-08, CU-03, CU-06, CA-18 | DEC-06, DEC-12 |
| DA-08 | Calidad de uso. Completar recorridos críticos por rol con controles accesibles y verificarlos en Chrome y Firefox. | RNF-09–RNF-11, CU-01–CU-10, CA-19–CA-21, SC-01 | DEC-10, DEC-12 |
| DA-09 | Demostración local de una instancia, una organización y una cola. Reconstruir desde una copia limpia con datos sintéticos y HTTPS. | ERS §§1.1, 2.3, 2.4 y 8.3, RF-06, RNF-02, RNF-12, CA-22 | DEC-01, DEC-06, DEC-11, DEC-12 |
| DA-10 | Durabilidad y diagnóstico. Recuperar el historial funcional y disponer de registro técnico de eventos relevantes sin datos privados. | RF-20, RF-23, RNF-06, RNF-07, CA-14, CA-15 | DEC-02, DEC-06, DEC-12 |

## Escenarios determinantes

| Estímulo | Respuesta esperada | Driver |
|---|---|---|
| Dos agentes asumen el mismo ticket libre. | Se confirma un responsable y el primer inicio de atención. El segundo actor puede recargar antes de decidir. | DA-03, DA-05 |
| Un comentario y un cierre coinciden. | Se conserva el comentario confirmado antes del cierre o se rechaza el comentario incompatible. Cerrada la incidencia, la solución y la conversación quedan inmutables. | DA-03, DA-05 |
| ADMIN desactiva un técnico con sesiones abiertas. | Se liberan sus asignaciones abiertas y las sesiones dejan de dar acceso a nuevas peticiones. Se conservan las referencias finales. | DA-01, DA-04 |
| USER consulta una incidencia ajena o inexistente. | La comprobación de visibilidad devuelve el mismo 404 y la proyección pública oculta la identidad de cada técnico. | DA-02 |
| Se pierde la respuesta de un alta. | La interfaz comunica la incertidumbre y facilita consultar el listado. | DA-06, DA-08 |
| Se reinician la aplicación y PostgreSQL. | Después de autenticarse según sea necesario se recupera el historial confirmado. | DA-09, DA-10 |
| Se evalúan recorridos principales y tiempos de respuesta. | Se conserva la evidencia de escenarios, navegadores, condiciones, muestras y rechazos observados. | DA-07–DA-09 |
