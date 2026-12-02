# HelpDesk

HelpDesk es el proyecto de una aplicación web de gestión de incidencias. Su alcance comprende el registro, la búsqueda, la clasificación y el cierre de tickets de soporte. Los agentes pueden asignarse incidencias. El diseño incluye la gestión de cuentas y categorías, los paneles por rol y el historial de conversación y solución.

La aplicación es el producto del TFG «Desarrollo de un sistema software usando un modelo de lenguaje de gran tamaño (LLM)», del Grado en Ingeniería Informática de la Escuela Técnica Superior de Ingenieros Informáticos de la Universidad Politécnica de Madrid. El TFG estudia el desarrollo asistido por Codex a partir de las interacciones y de los productos obtenidos durante el proyecto.

## Estado del proyecto

La ERS v1.2 y el DAS v1.1 son las líneas base vigentes desde el 2 de diciembre de 2026, fecha de aprobación de SC-03. OpenAPI 1.2.0 documenta el contrato REST de esta arquitectura. Quedan pendientes la implementación, la verificación y la aceptación del producto.

## Documentación

### Líneas base vigentes

- [ERS v1.2](docs/requisitos/ERS_v1.2.md)
- [DAS v1.1](docs/architecture/v1.1/DAS.md)
- [OpenAPI 1.2.0](docs/architecture/v1.1/openapi.yaml)
- [Control de cambios y aprobación de SC-03](docs/requisitos/control-de-cambios.md)

### Diseño y verificación

- [Drivers arquitectónicos](docs/architecture/v1.1/design/01-drivers.md) y [arquitectura y trazabilidad](docs/architecture/v1.1/design/02-architecture.md)
- [Dominio y persistencia](docs/architecture/v1.1/design/03-domain-and-data.md), [seguridad y concurrencia](docs/architecture/v1.1/design/04-security-and-concurrency.md) y [convenciones de la API](docs/architecture/v1.1/design/05-api.md)
- [Decisiones arquitectónicas](docs/architecture/v1.1/decisiones.md) y [fuentes Mermaid](docs/architecture/v1.1/diagrams/)
- [Procedimiento de verificación](docs/architecture/v1.1/verificacion.md)

### Líneas base históricas

- [ERS v1.0](docs/requisitos/ERS_v1.0.md) y [ERS v1.1 sustituida por SC-03](docs/requisitos/ERS_v1.1.md)
- [DAS v1.0 sustituido por SC-03](docs/architecture/DAS.md) y [contrato OpenAPI de esa línea base](docs/architecture/openapi.yaml)

### Evidencias y referencias del TFG

- [Revisión, justificación y cierre de SC-03](docs/architecture/v1.1/revision-sc-03.md)
- [Historiales de conversaciones exportadas con SpecStory](.specstory/history/)
- Material de consulta local en `docs/referencias/`.
- [Instrucciones permanentes para Codex](AGENTS.md)
