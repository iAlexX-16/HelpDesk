# Preparación de la verificación de HelpDesk

Procedimiento para verificar la ERS v1.2 y el DAS v1.1, vigentes desde el 02/12/2026 mediante SC-03. La [matriz de la ERS](../../requisitos/ERS_v1.2.md#92-matriz-de-trazabilidad-y-métodos) identifica los criterios. La ejecución y sus resultados corresponden a la fase de verificación del producto. [Matriz arquitectónica](diseno/02-arquitectura.md#matriz-de-trazabilidad)

## Niveles y evidencias

| Nivel | Preparación y cobertura |
|---|---|
| Unidad, JUnit 5 y Mockito | Dominios de entrada, pequeños cálculos y reglas de negocio, ventanas de bloqueo mediante un reloj de prueba y protección de los contadores. |
| Integración, Spring Boot Test y PostgreSQL 18 | Contrato HTTP, autenticación en contenedor, autorización y privacidad, aplicación de migraciones, persistencia, integridad y concurrencia. |
| E2E, Playwright | Recorridos críticos en la interfaz, tratamiento de conflictos, flujo de acceso y perfil, y evidencia de escenarios simulados. |
| Inspección y medición | Accesibilidad con teclado, compatibilidad de escritorio, revisión de registros, CA-18 y reconstrucción desde copia limpia. |

JaCoCo aporta datos para localizar ramas relevantes pendientes de ejercicio. El informe de cada criterio recogerá versión de la ERS y del software, entorno, datos sintéticos, pasos, resultado esperado y observado, evidencia y estado. Se conservarán también los resultados desfavorables y las correcciones.

## Seguridad, persistencia y concurrencia representativas

| Criterios | Preparación y resultado esperado |
|---|---|
| CA-01, CA-04, CA-16 | Usar dos clientes con almacenes de cookies independientes para la misma cuenta. Verificar navegación y recarga, rotación del ID al entrar, salida que invalida solo la sesión presentada y caducidad con un intervalo de prueba. En cada operación de revocación global, repetir con ambas cookies una lectura protegida y comprobar la pérdida de acceso. Reactivar la cuenta y repetir con las cookies antiguas antes de un nuevo acceso. Comprobar rechazo CSRF en una mutación y en el acceso. |
| CA-02, CA-06–CA-11, CA-13, CA-17 | Usar cuentas de los tres roles y dos propietarios. Comparar un 404 de recurso ajeno con el de uno inexistente. Comprobar proyecciones, recuentos, visibilidad de autorías, controles de propiedad y responsabilidad, terminalidad, validación representativa y códigos con un defecto aislado. |
| CA-12 | Ejecutar transacciones independientes y sincronizar el comienzo de las carreras descritas abajo. Comprobar el resultado observable de las dos operaciones y el estado final tras el commit o rollback. |
| CA-03, CA-05, CA-14 | Ejecutar las migraciones, inicializar y volver a arrancar. Reiniciar aplicación y PostgreSQL y recuperar datos de negocio, referencias, conversación, solución y fechas. Verificar conservación de categorías y responsables inactivos en referencias existentes. |
| CA-15, CA-16 | Comprobar parámetros Argon2id y sales con dos contraseñas iguales en cuentas de prueba. Probar límite y recuperación por reloj de prueba, contador independiente de cambio propio y mantenimiento de la credencial tras un rechazo. Inspeccionar que los registros corresponden a cambios confirmados y excluyen secretos y contenido privado. |
| CA-22 | Reconstruir en una copia limpia usando las instrucciones, dependencias fijadas, migraciones, carga sintética y configuración de HTTPS de la evaluación. |

Para CA-12 se seleccionarán las siguientes carreras y fallos, con el resultado esperado descrito en la última columna.

| Escenario | Comprobación |
|---|---|
| Dos agentes intentan asumir la misma incidencia NEW. | Un único responsable y un primer inicio de atención. La segunda asunción se rechaza. |
| Dos solicitudes intentan cerrar la misma incidencia propia con soluciones distintas. | Un único cierre completo con una sola solución definitiva. |
| Coinciden un comentario y un cierre. | Si se confirma el comentario primero se conserva. Si gana el cierre, el comentario posterior se revierte o se rechaza. El cierre obsoleto puede requerir refrescar. |
| Coinciden desactivación de un técnico y una actuación sobre su responsabilidad. | Si se confirma la desactivación, las abiertas quedan libres y las cerradas mantienen su responsable final. Tras la desactivación el técnico carece de acceso y de capacidad de asumir una asignación. |
| Coinciden la desactivación de una categoría y su selección. | Cada selección confirmada se hizo con categoría activa. Las referencias previas a su retirada se conservan. |
| Se intenta desactivar concurrentemente a los ADMIN restantes o las últimas categorías activas. | Dos ADMIN pueden actuar sobre la cuenta del otro con sesiones independientes. Tras los intentos hay al menos un ADMIN activo y una categoría activa. |
| Se envía una acción con versión desactualizada o se provoca un fallo antes del commit. | Se comunica el conflicto aplicable. La operación fallida conserva la consistencia de los datos. |

## Rendimiento (CA-18)

Se medirá la API con una carga local de lectura de listados y detalles de USER y AGENT. Se usará el mismo ejecutor reproducible para todas las series, por ejemplo el cliente HTTP de Playwright con un contexto por usuario. El script, el conjunto sintético y las versiones efectivas se fijarán con la implementación de la prueba.

1. Preparar una base de 1.000 incidencias con datos sintéticos. Repartir los propietarios entre cuatro cuentas USER y preparar seis AGENT para soporte. Incluir los tres estados, cuatro prioridades, las categorías iniciales, incidencias abiertas con y sin asignación, cierres y conversación. Usar una generación determinista mediante una semilla fija o una secuencia versionada. Guardar la distribución, los ID consultados y su justificación.
2. Documentar equipo, CPU y núcleos, RAM, Windows, Java/JVM, compilación de la aplicación, PostgreSQL, ejecutor, versión del navegador si interviene, arranque y transporte local HTTPS. Mantener el mismo conjunto de datos y configuración en las series.
3. Abrir diez sesiones independientes. En cada serie, calentar con al menos 30 listados y 30 detalles en total repartidos entre los clientes. Excluir estas peticiones de las muestras informadas. Iniciar la fase medida con diez clientes concurrentes y alternar listados y detalles, incluidos listados de soporte con y sin filtros y detalles con conversación. Tomar al menos 200 listados y 200 detalles por serie, distribuidos entre las diez sesiones. Realizar tres series independientes.
4. Medir con reloj monotónico desde el inicio del envío hasta recibir el cuerpo completo. Calcular el p95 de cada grupo y serie ordenando las muestras y tomando la observación de rango `ceil(0,95 × n)`. Registrar por separado errores HTTP inesperados, timeouts y fallos de conexión, sin ocultarlos mediante reintentos. Conservar datos crudos, recuentos, p95 y errores.
5. Contrastar el objetivo de p95 ≤ 2 s de cada grupo con los resultados de las series. Una serie con errores exige registrar el resultado y diagnosticar la causa antes de utilizarla como evidencia de aceptación. Un p95 agregado puede servir de diagnóstico complementario.

Las cantidades y la configuración de este procedimiento pertenecen a la evaluación. Cualquier ajuste se documentará junto a las muestras para permitir repetir e interpretar el ensayo.

## Usabilidad, accesibilidad y compatibilidad

Conforme a SC-01, el desarrollador realiza inspección manual y E2E con apoyo del LLM y datos sintéticos. Se recogen el rol simulado, tarea, resultado esperado y observado, comprensión del control, posibilidad de corregir errores y correcciones. La evidencia corresponde a los recorridos simulados y a la inspección del desarrollador.

| Rol | Recorrido de RNF-09 y CA-19 |
|---|---|
| USER | Dar de alta una incidencia, consultar y comentar, localizar una cerrada y leer su solución. |
| AGENT | Localizar con filtros, reclasificar, asumir, responder y cerrar. Liberar otra incidencia propia. |
| ADMIN | Crear una cuenta y crear o renombrar una categoría. |
| Los tres | Acceder, consultar panel y perfil, cambiar la contraseña y volver a acceder. |

Para CA-20 se revisarán en Chrome y Firefox las etiquetas accesibles, la navegación con teclado, el orden y visibilidad del foco, y la relación de mensajes de error con sus campos. Para CA-21 se completarán los recorridos principales en las versiones estables de Chrome y Firefox y en 1280×720 y 1920×1080 píxeles CSS. Se registrarán navegador, versión, resolución y resultados. Se utilizarán los navegadores instalados para esta comprobación de compatibilidad y los proyectos de Playwright para repetir las interacciones automatizadas.
