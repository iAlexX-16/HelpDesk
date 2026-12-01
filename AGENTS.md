# Instrucciones permanentes de HelpDesk

## Contexto y alcance

- HelpDesk es una aplicación web de gestión de incidencias y el producto del TFG «Desarrollo de un sistema software usando un modelo de lenguaje de gran tamaño (LLM)», del Grado en Ingeniería Informática de la ETSII de la UPM. El TFG estudia el desarrollo asistido por Codex, documenta sus interacciones y evalúa las prácticas observadas desde la perspectiva del estudiante.
- El proyecto es individual, académico y dispone de 297 horas. Ajusta la profundidad de cada producto al esfuerzo de la tarea en el plan aprobado. Usa Codex de escritorio como herramienta de desarrollo y objeto de estudio. Mantén HelpDesk libre de funcionalidades de IA.
- Prioriza simplicidad, mantenibilidad, seguridad, coherencia, reproducibilidad y trazabilidad. Reutiliza soluciones apropiadas al alcance y justifica las dependencias y abstracciones que aporten valor.

## Restricciones tecnológicas

- Backend con Java 21, Spring Boot 3, API REST, JPA, autenticación JWT, autorización RBAC y OpenAPI/Swagger. Base de datos PostgreSQL 18.
- Frontend con React, TypeScript, Vite, Tailwind CSS y shadcn/ui.
- Verificación con JUnit 5 y Mockito para unitarias, JaCoCo para cobertura, Spring Boot Test para integración y pruebas de sistema de extremo a extremo. Selecciona la herramienta E2E, las versiones concretas, las dependencias y los mecanismos técnicos en la fase correspondiente y deja constancia de la elección.
- Git y GitHub para control de versiones. Desarrolla desde la aplicación gráfica de Codex en Windows 11 y usa PowerShell y SpecStory como herramientas auxiliares.

## Fases y requisitos

- Al iniciar una conversación, lee estas instrucciones, revisa el estado y la sincronización de Git según la [guía del entorno](docs/entorno.md) y consulta los productos aprobados que correspondan.
- La [ERS v1.0](ERS_v1.0.md) es la línea base aprobada. Úsala como referencia de arquitectura, diseño, implementación y verificación. Mantén sus identificadores RF, RNF, RN, CU y CA. Ante una discrepancia, registra su referencia, efecto y cambio propuesto. Conserva la línea base y aplica los cambios mediante una revisión humana aprobada, documentada y versionada.
- Trabaja por fases. Parte de los productos aprobados y elabora los de la tarea en curso. Toma la iniciativa en decisiones técnicas proporcionadas. Consulta los cambios significativos de alcance, requisitos, restricciones o productos aprobados.

## Conversaciones y trazabilidad

- Dedica cada conversación a un objetivo acotado. Usa el formato `PREFIJO-001 — Nombre descriptivo`, con el prefijo confirmado de la fase y un contador correlativo de tres dígitos que arranca en `001` para cada fase. Antes de asignar un número, revisa los historiales sincronizados y las conversaciones locales, incluidas las archivadas y las pendientes de sincronizar del otro equipo.
- Conserva el vínculo entre tarea, conversación, sesión de SpecStory, requisitos, CU, decisiones, productos y cambios. Exporta y comprueba cada conversación relevante antes de cerrar la tarea, incluidos resultados incompletos, intentos fallidos y alternativas descartadas.
- Guarda los historiales en `.specstory/history/` mediante SpecStory. Mantén intactas las fuentes locales y sigue el procedimiento de revisión antes de publicar. Si hace falta anonimizar, conserva el original privado e identifica la copia anonimizada. La sincronización entre equipos se limita a GitHub para las copias revisadas.

## Entregables y revisión

- Produce Markdown técnico intermedio junto a los productos de cada tarea. Incluye, cuando corresponda, objetivos, fuentes, actividades, análisis, solución, productos, modelos, trazabilidad, comprobaciones reales y limitaciones. Usa los productos existentes y deja la maquetación académica para la elaboración posterior de la memoria.
- Desde arquitectura (T3), crea junto a los productos de cada tarea técnica su propio documento de justificación. Registra cada decisión relevante con ID, problema, restricciones y requisitos, alternativas realmente evaluadas, decisión y motivos, consecuencias, conversaciones y productos asociados, y estado.
- Desde T3, conserva durante la tarea evidencias de objetivos, contexto e instrucciones, propuestas, calidad observada, suposiciones, errores, intervenciones, correcciones, limitaciones y resultados aceptados. Al cerrarla, incluye un apartado de análisis de las interacciones con referencias a las conversaciones. Fundamenta las conclusiones sobre prácticas, calidad y productividad en lo observado.
- Comprueba corrección, coherencia, trazabilidad y viabilidad antes de dar un resultado por válido. Registra las comprobaciones ejecutadas, sus resultados y lo pendiente. Crea los directorios y documentos cuando la tarea los necesite.

## Git, dos equipos y repositorio público

- La unidad habitual de commit es una tarea completada, revisada y aprobada. En implementación, trabaja por casos de uso y asocia los commits al caso y a la conversación según las indicaciones del tutor. Incluye productos, documentación e historiales que proceda publicar. Haz commit y push únicamente con autorización explícita.
- Conserva los cambios existentes y evita operaciones destructivas de Git. Sigue la guía para cambiar de equipo y actualizar una copia de trabajo mediante avance rápido.
- Usa rutas relativas en el proyecto, configuración versionable y gestión reproducible de dependencias. Carga las credenciales mediante variables de entorno cuando se necesiten. Mantén los secretos, los datos privados, los volcados y los historiales sin revisar fuera de los commits. Usa datos sintéticos y conserva la forma de reconstruirlos desde una copia limpia.
