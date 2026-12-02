# Modelo de dominio y persistencia

Material de diseño del DAS v1.1, aprobado y congelado mediante SC-03. El modelo realiza la [ERS v1.2, §§3, 5 y 8](../../../requisitos/ERS_v1.2.md). [Dominio](../diagramas/03-dominio.mmd) · [Entidad-relación](../diagramas/04-entidad-relacion.mmd) · [Ciclo de vida](../diagramas/08-ciclo-de-vida.mmd)

## Entidades y relaciones

| Entidad | Datos de negocio | Relaciones y restricciones |
|---|---|---|
| Cuenta | ID, identificador de acceso, nombre, rol, estado activo y derivación de la contraseña. | Identificador único en todos los estados. Rol e identificador inmutables. La cuenta conserva sus referencias al desactivarse. |
| Categoría | ID, nombre y estado activo. | Nombre único en todos los estados. La desactivación mantiene las referencias existentes. |
| Incidencia | ID, asunto, descripción, prioridad, estado, solicitante, categoría, responsable actual o final, creación, primer inicio, cierre, solución definitiva y versión. | El solicitante se fija al crear. La categoría se selecciona mientras está activa. El responsable referencia como máximo una cuenta AGENT. |
| Comentario | ID, texto, instante, incidencia y autor. | La incidencia y el autor son obligatorios. Un comentario publicado es inmutable. |

La solución se integra en la incidencia. El cierre fija su texto, la fecha y el responsable final. La API construye la autoría y la fecha de la solución a partir de esas dos referencias. La conversación se recupera en orden de fecha y, para empates, por ID. Los listados se ordenan por fecha de creación descendente y, para empates, por ID ascendente. Los ID se representan mediante UUID canónicos en el contrato.

## Invariantes y responsables

| Invariante | Aplicación y persistencia |
|---|---|
| Identidad, integridad referencial y unicidad (RN-01, RN-02, RN-04) | Claves primarias y foráneas, datos obligatorios y unicidad sobre la comparación de identificador y nombre. Los servicios preservan el rol, el propietario y las demás referencias inmutables. |
| Estados y solución (RN-03, RN-05, RN-06) | Restricciones de fila para la combinación de estado, fechas, solución y responsable. NEW carece de responsable e inicio. IN_PROGRESS requiere inicio y admite un responsable opcional. CLOSED conserva inicio, responsable final, fecha de cierre y solución. Los servicios autorizan transiciones y bloquean cambios en CLOSED. |
| Catálogo y mínimos activos (RN-04, RN-08) | Los servicios transaccionales comprueban el destino activo y el mínimo de ADMIN y categorías con la coordinación descrita en seguridad y concurrencia. |
| Desactivación y conversación (RN-05, RN-06) | Las FK conservan referencias. La desactivación y la liberación son una transacción. Cada comentario se confirma con el incremento de versión de la incidencia abierta. |
| Fechas (RN-07) | La aplicación fija los instantes y los conserva en UTC. El contrato devuelve fechas ISO 8601 en UTC con sufijo Z. |
| Historial funcional (RF-20, RNF-06, RNF-07) | Se conserva en las cuatro entidades. Los registros técnicos se emiten mediante logging fuera del modelo relacional. |

Las entidades se modifican por servicios autorizados. Se aplican restricciones de esquema para los datos obligatorios, valores enumerados, referencias y combinaciones de campos que puedan comprobarse en una fila. Los mínimos, el rol del responsable, el estado activo, la inmutabilidad y las operaciones entre entidades se comprueban con reglas de servicio. [Consistencia transaccional](04-seguridad-y-concurrencia.md#consistencia-transaccional)

## Convenciones de texto e instantes

Se utiliza PostgreSQL 18 en UTF-8. Identificador, nombre de categoría y búsqueda por asunto emplean `lower` con la colación incorporada `pg_c_utf8`. Los identificadores ASCII y los nombres se almacenan con su grafía de presentación y se protegen mediante unicidad sobre la expresión de comparación. La búsqueda comprueba si el asunto convertido contiene la consulta convertida como subcadena literal. La conversión a minúsculas conserva los acentos y aplica el mapeo simple de la colación. La SPA delega estas comparaciones en el servidor. [Colaciones de PostgreSQL 18](https://www.postgresql.org/docs/18/collation.html#COLLATION-MANAGING-STANDARD)

Los DTO y controles de formulario aplican los límites de la ERS en puntos de código. Java puede usar `String.codePointCount` y la SPA puede contar los elementos de la cadena iterada. OpenAPI expresa los límites de la cadena de entrada y salida. Para textos de negocio se validan los límites antes y después de retirar espacio U+0020, tabulación y saltos LF o CR exteriores. Se rechazan las secuencias Unicode mal formadas y U+0000 antes del recorte, búsqueda o persistencia. El identificador se valida según su dominio ASCII. Las contraseñas se pasan íntegras a Argon2id tras validar su dominio, longitud y que contengan algún carácter distinto de espacio en blanco. [ERS, diccionario lógico](../../../requisitos/ERS_v1.2.md#33-diccionario-lógico)

## JPA y migraciones

Flyway aplica las migraciones a la base de datos. JPA mapea las cuatro entidades y comprueba la versión de cada incidencia al actualizarla. El repositorio consulta y devuelve los datos requeridos por los DTO de cada rol. Se priorizan repositorios y consultas JPA. Una consulta SQL específica se justifica al implementarla si facilita una restricción o consulta que JPA no expresa con claridad. Las migraciones fijarán nombres físicos, tipos e índices según las garantías y las consultas medidas.

La base de una demostración limpia se inicializa con ADMIN y las cuatro categorías de RF-06 a partir de una credencial externa. Las cargas sintéticas se preparan aparte y pueden repetirse con el procedimiento documentado. La revisión parte de un repositorio documental. Las fases de implementación definirán el esquema inicial y su primera migración. [Reproducción](02-arquitectura.md#ejecución-configuración-y-reproducción)
