# Control de cambios de la ERS de HelpDesk

**Fecha de la revisión:** 01/12/2026  
**Origen:** encargo «Actualiza la ERS a v1.1», [sesión de Codex exportada con SpecStory](../../.specstory/history/ERS-01a231dd-ec5f-7621-8139-00760b178227.md).

**Aprobación de la ERS v1.1.** El 01/12/2026 se confirmó la aprobación en la sesión de Codex `01a231dd-ec5f-7621-8139-00760b178227` mediante el mensaje «He revisado la ERS v1.1 y la apruebo». La aprobación comprende SC-01 y SC-02.

| Producto | Estado |
|---|---|
| [ERS v1.0](ERS_v1.0.md) | Línea base histórica, aprobada y congelada el 30/11/2026. |
| [ERS v1.1](ERS_v1.1.md) | Línea base vigente, aprobada y congelada el 01/12/2026. |
| [SAD](../architecture/design/02-architecture.md) y [decisiones T3](../architecture/decisiones.md) | Propuesta de arquitectura basada en la ERS v1.1 y pendiente de aprobación arquitectónica. |

## SC-01. Estrategia de verificación de usabilidad

La evaluación formativa con cuatro o más participantes externos de la v1.0 se sustituye por la inspección manual y las pruebas funcionales E2E del desarrollador, con apoyo del LLM. La estrategia permite repetir los recorridos con cuentas y datos sintéticos en un entorno local y aislado, y obtener evidencia proporcionada al alcance académico. El resultado acredita los escenarios simulados y la inspección realizada.

Se conservan las tareas críticas de los tres roles, la usabilidad como atributo de calidad y las obligaciones de accesibilidad, compatibilidad, rendimiento y reproducibilidad. Se retiran del criterio las cuotas y representación de participantes, las condiciones de realizar las tareas sin instrucciones paso a paso y el registro de intervenciones de desbloqueo.

**Trazabilidad.** RNF-09, CA-19, CU-01–CU-10, DA-08 y DEC-12. La matriz de la ERS y la del SAD enlazan con los recorridos y la evidencia prevista para cada rol. [Estrategia de verificación de usabilidad](../architecture/design/02-architecture.md#verificación-de-usabilidad-ca-19)

## SC-02. Restricción de U+0000

La v1.0 definía el dominio de los textos ordinarios en puntos de código Unicode, lo que incluía U+0000. PostgreSQL 18 lo excluye de `text`, por lo que conservar ese valor en textos de negocio exigiría almacenar y transformar sus originales como binarios. Excluirlo del dominio ordinario permite almacenar los valores en `text` y simplifica el mapeo, las consultas y la inspección. [Tipos de caracteres de PostgreSQL 18](https://www.postgresql.org/docs/18/datatype-character.html)

El servidor rechaza el valor antes de compararlo, buscarlo o persistirlo. Se conserva el carácter durante la recepción para validarlo. El 422 se aplica al alcanzar el control semántico ordinario. La respuesta genérica de acceso RF-01 sigue siendo 401 para un identificador fuera de dominio, y los controles anteriores mantienen el orden de §8.1. Las contraseñas retienen su dominio y su secuencia exacta para Argon2id. Continúan el recorte establecido para cada campo, las longitudes en puntos de código, el plegado ICU4J y las claves de comparación `bytea`. La comparación se realiza sin normalización canónica.

**Trazabilidad.** ERS §§3.3, 8.1 y 9.2, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RNF-01 y RNF-04. Se amplían CA-01, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15 y CA-16 sin cambiar sus identificadores. DA-06 y DEC-05 concretan la validación y la persistencia. [Modelo y diccionario de datos](../architecture/design/03-domain-and-data.md) · [Contrato REST](../architecture/design/05-api.md) · [OpenAPI](../architecture/openapi.yaml) · [Estrategia de verificación de datos y credenciales](../architecture/design/02-architecture.md#verificación-del-dominio-textual-y-de-las-credenciales)

## Verificación de la revisión

### Integridad y trazabilidad

- La ERS v1.0 conserva el SHA-256 `8D15B670222B060CDABD0164EDDE685A5EE7552339E4D930B1ECBF20341AC389` de la copia de trabajo y coincide con su contenido en Git. La v1.1 conserva los 82 identificadores de requisitos, subrequisitos, reglas, casos de uso y criterios, así como los cuatro grupos de tareas de RNF-09. El SAD cubre esos 82 identificadores. Se conservaron los 12 identificadores DEC y solo se revisaron las filas de DEC-05 y DEC-12.
- Se verificaron 133 enlaces y anclas locales en los 12 Markdown de producto e instrucciones. Se revisó la correspondencia de los controles de §8.1 con la estrategia de pruebas, los esquemas y las respuestas del contrato.

### OpenAPI y diagramas

- OpenAPI 3.1.1 pasó la validación contra el esquema oficial, con detección de claves YAML duplicadas. Se comprobaron 23 rutas, 28 operaciones y 469 referencias internas. Los 66 casos sobre esquemas JSON incluyeron las entradas ordinarias con U+0000, ejemplos válidos de las cuatro operaciones de credenciales y los campos afectados de salida. Los resultados corresponden al contrato estático. [Esquema de OpenAPI](https://spec.openapis.org/oas/3.1/schema-base/2025-11-23)
- Mermaid 11.15.0 interpretó y renderizó los siete diagramas a SVG en Edge 158. La comparación del diagrama entidad-relación con el modelo relacional coincidió en las siete tablas y los nombres y tipos de las 50 columnas.

### PostgreSQL y derivación de contraseñas

- En PostgreSQL 18.7, en un clúster nuevo UTF-8 usado en modo monousuario, `convert_from(decode('610062','hex'),'UTF8')` devolvió SQLSTATE `22021` por el octeto `00`. El mismo valor binario conservó tres octetos. `char_length` contó dos puntos de código para una cadena con un carácter acentuado y otro suplementario. La prueba se hizo con valores sintéticos.
- Con Temurin 21.0.13.1, Jackson 2.21.4, Spring Security Crypto 6.5.11 y Bouncy Castle 1.87 se codificaron contraseñas sintéticas con U+0000 al inicio, en medio y al final. El recorrido JSON produjo el escape `\u0000` y recuperó exactamente la cadena. `Argon2PasswordEncoder(16, 32, 1, 19456, 2)` produjo la misma derivación que Bouncy Castle aplicado a los bytes UTF-8 exactos con la misma sal. Se verificaron la coincidencia exacta, el rechazo de variantes con omisión, sustitución, truncamiento, cambio de sufijo, recorte o normalización, y los parámetros y sales del PHC. [Implementación de Spring Security](https://github.com/spring-projects/spring-security/blob/6.5.11/crypto/src/main/java/org/springframework/security/crypto/argon2/Argon2PasswordEncoder.java) · [Conversión UTF-8 de Bouncy Castle](https://github.com/bcgit/bc-java/blob/r1rv87/core/src/main/java/org/bouncycastle/crypto/PasswordConverter.java)
- Con ICU4J 78.3 se verificó que el plegado produce la misma clave para `Straße` y `STRASSE` y preserva la diferencia entre `Café` y `Cafe` seguido de U+0301. También se comprobó que la propiedad `White_Space` excluye U+0000.

## Cuestiones pendientes

- El repositorio contiene el contrato, modelos y estrategia. La implementación, las migraciones versionadas, la integración del contrato HTTP y los recorridos de aceptación quedan para las fases correspondientes. La guía de una eventual conversión de datos binarios figura en el modelo relacional.
- DIS-01 registra la indicación inicial de usar JWT. Las instrucciones remiten al modelo de sesión de la ERS aprobada y la propuesta arquitectónica sigue pendiente de revisión. [Discrepancias del SAD](../architecture/design/02-architecture.md#discrepancias-documentadas)
- El bootstrap de demostración usa la variable de entorno de credencial inicial. Ese canal de Windows no puede transportar U+0000. En las operaciones de credenciales de la API se aplica el dominio completo, incluido el cambio de contraseña de la cuenta inicial. [Bloque de entorno de Windows](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw#parameters)
