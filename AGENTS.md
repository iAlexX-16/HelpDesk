# Instrucciones permanentes de HelpDesk

## Contexto y alcance

- HelpDesk es una aplicación web de gestión de incidencias y el producto del TFG «Desarrollo de un sistema software usando un modelo de lenguaje de gran tamaño (LLM)», del Grado en Ingeniería Informática de la ETSII de la UPM. El TFG estudia el desarrollo asistido por Codex, documenta sus interacciones y evalúa las prácticas observadas desde la perspectiva del estudiante.
- El proyecto es individual, académico y dispone de 297 horas. Ajusta la profundidad de cada producto al esfuerzo de la tarea en el plan aprobado. Usa Codex de escritorio como herramienta de desarrollo y objeto de estudio. Mantén HelpDesk libre de funcionalidades de IA.
- Prioriza simplicidad, mantenibilidad, seguridad, coherencia, reproducibilidad y trazabilidad. Reutiliza soluciones apropiadas al alcance y justifica las dependencias y abstracciones que aporten valor.

## Productos de referencia y fases

- Al iniciar una conversación, lee estas instrucciones, revisa la rama, los cambios locales y la sincronización con GitHub, y consulta los productos de la fase.
- Parte de la [ERS v1.2](docs/requisitos/ERS_v1.2.md) y el [DAS v1.1](docs/arquitectura/v1.1/DAS.md), líneas base vigentes desde el 02/12/2026 mediante SC-03. Usa [OpenAPI 1.2.0](docs/arquitectura/v1.1/openapi.yaml) como contrato REST. La ERS v1.0, la ERS v1.1 y el DAS v1.0 se conservan como líneas base históricas. Consulta el [control de cambios](docs/requisitos/control-de-cambios.md) para verificar las aprobaciones.
- Conserva los identificadores RF, RNF, RN, CU y CA. Ante una discrepancia, registra su referencia, su efecto y el cambio propuesto. Documenta y versiona la aprobación humana antes de cambiar un producto aprobado.
- Trabaja por fases. Usa los productos aprobados y los criterios de aceptación para delimitar el trabajo. Toma la iniciativa en decisiones técnicas proporcionadas y consulta los cambios significativos de alcance, requisitos, restricciones o productos aprobados.

## Tecnologías y verificación

- Backend con Java 21, Spring Boot 3, API REST, JPA, autorización RBAC y OpenAPI/Swagger. PostgreSQL 18 conserva los datos de negocio. Aplica el modelo de identidad del DAS vigente con sesiones HTTP revocables del contenedor y protección CSRF de Spring Security. Consulta [DIS-01](docs/arquitectura/v1.1/diseno/02-arquitectura.md#discrepancias-documentadas) para el antecedente del modelo de identidad.
- Frontend con React, TypeScript, Vite, Tailwind CSS y shadcn/ui.
- Verificación con JUnit 5 y Mockito para unitarias, JaCoCo para cobertura, Spring Boot Test para integración y Playwright para E2E. Aplica el [procedimiento de verificación vigente](docs/arquitectura/v1.1/verificacion.md). Conserva la evaluación de usabilidad de SC-01 y aplica los dominios de entrada aprobados en SC-03. Registra las versiones y dependencias adoptadas en los productos correspondientes.
- Comprueba corrección, coherencia, trazabilidad y viabilidad antes de dar un resultado por válido. Registra las comprobaciones ejecutadas, sus resultados y lo pendiente.

## Conversaciones y trazabilidad

- Dedica cada conversación a un objetivo acotado. Usa el formato `PREFIJO-001 — Nombre descriptivo`, con el prefijo confirmado de la fase y un contador correlativo de tres dígitos que arranca en `001` para cada fase. Antes de asignar un número, revisa los historiales sincronizados y las conversaciones locales, incluidas las archivadas y las pendientes de sincronizar del otro equipo.
- Conserva el vínculo entre tarea, conversación, sesión de SpecStory, requisitos, CU, decisiones, productos y cambios. Exporta y comprueba cada conversación relevante antes de cerrar la tarea, incluidos resultados incompletos, intentos fallidos y alternativas descartadas.
- Exporta cada sesión por UUID desde la raíz de la copia local con `specstory sync codex -s <UUID> --no-cloud-sync`. Comprueba que el Markdown de `.specstory/history/` corresponde a la conversación y contiene su resultado. Usa una copia revisada por UUID con el formato `AAAA-MM-DD_HH-MM-SSZ_<tema>_<UUID>[-anonimizada].md`, con la fecha UTC de SpecStory, y conserva intacto el registro nativo.
- Los historiales pueden publicarse con su redacción original cuando se autorice. Revisa antes las credenciales, los tokens y los datos privados. Añade a Git cada copia revisada por su ruta exacta con `git add -f -- <ruta>`. Sincroniza las copias revisadas entre equipos mediante GitHub.

## Entregables y redacción

- Produce Markdown técnico intermedio junto a los productos de cada tarea. Incluye, cuando corresponda, objetivos, fuentes, actividades, análisis, solución, productos, modelos, trazabilidad, comprobaciones reales y limitaciones. Usa los productos existentes y deja la maquetación académica para la elaboración posterior de la memoria.
- En documentos finales como `ERS.md`, `DAS.md` y `Memoria_Final`, redacta con un tono académico, técnico, descriptivo y reflexivo, utilizando construcciones impersonales y un lenguaje formal, natural y claro. Prioriza los párrafos cohesionados y evita expresiones grandilocuentes, redundancias y afirmaciones sin fundamento.
- Desde arquitectura (T3), crea junto a los productos de cada tarea técnica su propio documento de justificación. Registra cada decisión relevante con ID, problema, restricciones y requisitos, alternativas realmente evaluadas, decisión y motivos, consecuencias, conversaciones y productos asociados, y estado.
- Desde T3, conserva durante la tarea evidencias de objetivos, contexto e instrucciones, propuestas, calidad observada, suposiciones, errores, intervenciones, correcciones, limitaciones y resultados aceptados. Al cerrarla, incluye un apartado de análisis de las interacciones con referencias a las conversaciones. Fundamenta las conclusiones sobre prácticas, calidad y productividad en lo observado.

## Git, dos equipos y repositorio público

- Desarrolla desde Codex de escritorio en Windows 11 y usa PowerShell, Git y SpecStory como herramientas auxiliares. El [README](README.md) contiene el resumen permanente del TFG. Registra el avance y las versiones en los productos de la fase.
- La unidad habitual de commit es una tarea completada, revisada y aprobada. En implementación, trabaja por casos de uso y asocia los commits al caso y a la conversación según las indicaciones del tutor. Incluye productos, documentación e historiales que proceda publicar. Haz commit y push únicamente con autorización explícita.
- Nunca subas a GitHub la carpeta `docs/referencias/` ni su contenido. Mantén sus archivos en local y excluye sus rutas de los commits que se publiquen, incluidos los cambios en archivos que Git ya siga.
- Conserva los cambios existentes y consulta antes de ejecutar operaciones destructivas. Antes de cambiar de equipo, exporta y comprueba los historiales locales y publica el avance autorizado. En la copia de destino, consulta `git status --short --branch`, actualiza las referencias con `git fetch origin` e integra por avance rápido si la rama está por detrás y la copia está preparada. Revisa divergencias y cambios locales antes de integrar.
- Usa rutas relativas en el proyecto, configuración versionable y gestión reproducible de dependencias. Carga las credenciales mediante variables de entorno cuando se necesiten. Mantén los secretos, los datos privados, los volcados y los historiales sin revisar fuera de los commits. Usa datos sintéticos y conserva la forma de reconstruirlos desde una copia limpia.
