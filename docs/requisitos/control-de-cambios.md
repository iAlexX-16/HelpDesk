# Control de cambios de HelpDesk

**Última actualización.** 02/12/2026, cierre de SC-03.

| Producto | Estado |
|---|---|
| [ERS v1.0](ERS_v1.0.md) | Línea base histórica, aprobada y congelada el 30/11/2026. |
| [ERS v1.1](ERS_v1.1.md) | Línea base histórica, aprobada y congelada el 01/12/2026 y sustituida por la ERS v1.2 el 02/12/2026. |
| [DAS v1.0](../arquitectura/v1.0/DAS.md), [diseño del sistema](../arquitectura/v1.0/diseno/02-arquitectura.md) y [decisiones T3](../arquitectura/v1.0/decisiones.md) | Línea base arquitectónica histórica, aprobada y congelada el 01/12/2026 y sustituida por el DAS v1.1 el 02/12/2026. |
| [ERS v1.2](ERS_v1.2.md) | Línea base de requisitos vigente, aprobada y congelada el 02/12/2026 mediante SC-03. |
| [DAS v1.1](../arquitectura/v1.1/DAS.md) y [OpenAPI 1.2.0](../arquitectura/v1.1/openapi.yaml) | Línea base arquitectónica y contrato REST vigentes, aprobados y congelados el 02/12/2026 mediante SC-03. |

**Aprobación histórica de la ERS v1.1.** El 01/12/2026 se confirmó la aprobación en la sesión de Codex `01a231dd-ec5f-7621-8139-00760b178227` mediante el mensaje «He revisado la ERS v1.1 y la apruebo». La aprobación comprende SC-01 y SC-02. Las secciones y comprobaciones de esa revisión registran los resultados de la línea base anterior. [Sesión histórica exportada con SpecStory](../../.specstory/history/2026-12-01_13-49-20Z_aprobacion-ers-v1-1_01a231dd-ec5f-7621-8139-00760b178227.md)

## SC-01. Estrategia de verificación de usabilidad

La evaluación formativa con cuatro o más participantes externos de la v1.0 se sustituye por la inspección manual y las pruebas funcionales E2E del desarrollador, con apoyo del LLM. La estrategia permite repetir los recorridos con cuentas y datos sintéticos en un entorno local y aislado, y obtener evidencia proporcionada al alcance académico. El resultado acredita los escenarios simulados y la inspección realizada.

Se conservan las tareas críticas de los tres roles, la usabilidad como atributo de calidad y las obligaciones de accesibilidad, compatibilidad, rendimiento y reproducibilidad. Se retiran del criterio las cuotas y representación de participantes, las condiciones de realizar las tareas sin instrucciones paso a paso y el registro de intervenciones de desbloqueo.

**Trazabilidad.** RNF-09, CA-19, CU-01–CU-10, DA-08 y DEC-12. La matriz de la ERS y la del SAD enlazan con los recorridos y la evidencia prevista para cada rol. [Estrategia de verificación de usabilidad](../arquitectura/v1.0/diseno/02-arquitectura.md#verificación-de-usabilidad-ca-19)

## SC-02. Restricción de U+0000

La v1.0 definía el dominio de los textos ordinarios en puntos de código Unicode, lo que incluía U+0000. PostgreSQL 18 lo excluye de `text`, por lo que conservar ese valor en textos de negocio exigiría almacenar y transformar sus originales como binarios. Excluirlo del dominio ordinario permite almacenar los valores en `text` y simplifica el mapeo, las consultas y la inspección. [Tipos de caracteres de PostgreSQL 18](https://www.postgresql.org/docs/18/datatype-character.html)

El servidor rechaza el valor antes de compararlo, buscarlo o persistirlo. Se conserva el carácter durante la recepción para validarlo. El 422 se aplica al alcanzar el control semántico ordinario. La respuesta genérica de acceso RF-01 sigue siendo 401 para un identificador fuera de dominio, y los controles anteriores mantienen el orden de §8.1. Las contraseñas retienen su dominio y su secuencia exacta para Argon2id. Continúan el recorte establecido para cada campo, las longitudes en puntos de código, el plegado ICU4J y las claves de comparación `bytea`. La comparación se realiza sin normalización canónica.

**Trazabilidad.** ERS §§3.3, 8.1 y 9.2, RF-01, RF-06–RF-09, RF-12, RF-15, RF-18, RF-19.1, RF-21, RF-23, RNF-01 y RNF-04. Se amplían CA-01, CA-03–CA-07, CA-10, CA-11, CA-13, CA-15 y CA-16 sin cambiar sus identificadores. DA-06 y DEC-05 concretan la validación y la persistencia. [Modelo y diccionario de datos](../arquitectura/v1.0/diseno/03-dominio-y-datos.md) · [Contrato REST](../arquitectura/v1.0/diseno/05-api.md) · [OpenAPI](../arquitectura/v1.0/openapi.yaml) · [Estrategia de verificación de datos y credenciales](../arquitectura/v1.0/diseno/02-arquitectura.md#verificación-del-dominio-textual-y-de-las-credenciales)

## Verificación de la revisión

### Integridad y trazabilidad

- La copia de trabajo de la ERS v1.0 posterior a la retirada de la bibliografía y las citas quedó registrada con el SHA-256 `55C6F84C18169FFB3F523CE0ECE54781FD864EAA4057177E65CAF8D2B3A10EFE`. La v1.1 conserva los 82 identificadores de requisitos, subrequisitos, reglas, casos de uso y criterios, así como los cuatro grupos de tareas de RNF-09. El SAD cubre esos 82 identificadores. Se conservaron los 12 identificadores DEC y solo se revisaron las filas de DEC-05 y DEC-12.
- Se verificaron 133 enlaces y anclas locales en los 12 Markdown de producto e instrucciones. Se revisó la correspondencia de los controles de §8.1 con la estrategia de pruebas, los esquemas y las respuestas del contrato.

Las sumas SHA-256 de las copias locales tras la consolidación documental se calculan sobre los archivos tal como se almacenan, incluidos sus finales de línea. El ajuste documental autorizado del 01/12/2026 se limita a AUD-001 y AUD-002. La copia del DAS anterior a este ajuste tenía el SHA-256 `2A0C93FF486C02D04539DE4EEB23613C8F3305749F5CAD8AABF57664387B5C64`.

| Copia de la línea base anterior | SHA-256 |
|---|---|
| `ERS_v1.0.md` | `5D01EB879EE4C4CF7E0EBF0FC8DFD8FBDE8225AF3F08685FBA88E26CCB9EDECF` |
| `ERS_v1.1.md` | `8B98EAFFAF3CD3618E3E2279D1CEBF5B827B71DD45BBF548581568FE384245C0` |
| `DAS.md` | `9232F7B1FD115FDBF1AA21112838D13929BB65B2FEAA98EC01349D9B7A012DB9` |

### OpenAPI y diagramas

- OpenAPI 3.1.1 pasó la validación contra el esquema oficial, con detección de claves YAML duplicadas. Se comprobaron 23 rutas, 28 operaciones y 469 referencias internas. Los 66 casos sobre esquemas JSON incluyeron las entradas ordinarias con U+0000, ejemplos válidos de las cuatro operaciones de credenciales y los campos afectados de salida. Los resultados corresponden al contrato estático. [Esquema de OpenAPI](https://spec.openapis.org/oas/3.1/schema-base/2025-11-23)
- Mermaid 11.15.0 interpretó y renderizó los siete diagramas a SVG en Edge 158. La comparación del diagrama entidad-relación con el modelo relacional coincidió en las siete tablas y los nombres y tipos de las 50 columnas.

### PostgreSQL y derivación de contraseñas

- En PostgreSQL 18.7, en un clúster nuevo UTF-8 usado en modo monousuario, `convert_from(decode('610062','hex'),'UTF8')` devolvió SQLSTATE `22021` por el octeto `00`. El mismo valor binario conservó tres octetos. `char_length` contó dos puntos de código para una cadena con un carácter acentuado y otro suplementario. La prueba se hizo con valores sintéticos.
- Con Temurin 21.0.13.1, Jackson 2.21.4, Spring Security Crypto 6.5.11 y Bouncy Castle 1.87 se codificaron contraseñas sintéticas con U+0000 al inicio, en medio y al final. El recorrido JSON produjo el escape `\u0000` y recuperó exactamente la cadena. `Argon2PasswordEncoder(16, 32, 1, 19456, 2)` produjo la misma derivación que Bouncy Castle aplicado a los bytes UTF-8 exactos con la misma sal. Se verificaron la coincidencia exacta, el rechazo de variantes con omisión, sustitución, truncamiento, cambio de sufijo, recorte o normalización, y los parámetros y sales del PHC. [Implementación de Spring Security](https://github.com/spring-projects/spring-security/blob/6.5.11/crypto/src/main/java/org/springframework/security/crypto/argon2/Argon2PasswordEncoder.java) · [Conversión UTF-8 de Bouncy Castle](https://github.com/bcgit/bc-java/blob/r1rv87/core/src/main/java/org/bouncycastle/crypto/PasswordConverter.java)
- Con ICU4J 78.3 se verificó que el plegado produce la misma clave para `Straße` y `STRASSE` y preserva la diferencia entre `Café` y `Cafe` seguido de U+0301. También se comprobó que la propiedad `White_Space` excluye U+0000.

## Cuestiones pendientes

- El repositorio contiene el contrato, modelos y estrategia. La implementación, las migraciones versionadas, la integración del contrato HTTP y los recorridos de aceptación quedan para las fases correspondientes. La guía de una eventual conversión de datos binarios figura en el modelo relacional.
- DIS-01 registra la indicación inicial de usar JWT. La línea base arquitectónica aplica el modelo de sesión de la ERS v1.1. [Discrepancias del SAD](../arquitectura/v1.0/diseno/02-arquitectura.md#discrepancias-documentadas)
- El bootstrap de demostración usa la variable de entorno de credencial inicial. Ese canal de Windows no puede transportar U+0000. En las operaciones de credenciales de la API se aplica el dominio completo, incluido el cambio de contraseña de la cuenta inicial. [Bloque de entorno de Windows](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw#parameters)

## SC-03. Simplificación de requisitos y arquitectura para su adecuación al alcance académico del TFG

| Campo | Registro |
|---|---|
| Solicitud | SC-03, presentada y aprobada el 02/12/2026. |
| Origen y evidencia | Encargo de revisión integral y confirmación expresa del usuario en la sesión de Codex `01a23435-b2cc-72c3-9e6e-3f555f7af9e9`. |
| Estado | Aprobada. Nuevas líneas base congeladas y vigentes desde el 02/12/2026. |
| Líneas base sustituidas | ERS v1.1 y DAS v1.0. |
| Productos vigentes | ERS v1.2, DAS v1.1 y OpenAPI 1.2.0, con decisiones, diseño, diagramas y procedimiento de verificación asociados. |

El usuario declaró «He revisado los resultados de la solicitud de cambio SC-03 y apruebo expresamente las modificaciones propuestas». La aprobación comprende los requisitos y las decisiones arquitectónicas de SC-03. La verificación y la aceptación del producto se realizarán sobre la aplicación implementada.

La solicitud reduce el esfuerzo de implementación y verificación para una organización, una cola de soporte y una única instancia local de demostración. Mantiene las funciones de los tres roles, la privacidad, la revocación efectiva, las invariantes del ciclo de vida y la durabilidad de los datos de negocio. Se conservan los identificadores RF, RNF, RN, CU, CA, DA y DEC.

SC-03 mantiene la estrategia de usabilidad de SC-01. En el dominio textual amplía el rechazo de U+0000 a las contraseñas y sustituye los mecanismos de comparación de SC-02 por la convención de la ERS v1.2. La edición previa a la congelación consolida la exposición de la ERS y el DAS dentro de las versiones aprobadas.

La motivación, las alternativas y las comprobaciones del cierre editorial se conservan con el análisis de la interacción. [Justificación y cierre de SC-03](../arquitectura/v1.1/revision-sc-03.md)

### Huellas de congelación de SC-03

Las sumas SHA-256 se calcularon sobre los archivos definitivos de la copia de trabajo, incluidos sus finales de línea, después de repetir las comprobaciones documentales.

| Producto vigente | Archivo | SHA-256 |
|---|---|---|
| ERS v1.2 | `docs/requisitos/ERS_v1.2.md` | `89DB7F2093E5A541599F7D57D9CADE0B587283617438A715F955BAA7D4F2FAA8` |
| DAS v1.1 | `docs/arquitectura/v1.1/DAS.md` | `9DB3EEC7A96943DAFCF67C972D90BDEB3F0A7EC72C3B4B0C22A0534319A9E083` |
| OpenAPI 1.2.0 | `docs/arquitectura/v1.1/openapi.yaml` | `DA57AB6AF0C5B389D7A6FA2F601C78DDA40307652F51DC60019D1D4781D7BA44` |
