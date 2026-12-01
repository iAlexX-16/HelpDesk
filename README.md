# HelpDesk

HelpDesk es el proyecto de una aplicación web de gestión de incidencias. Su alcance comprende el registro, la búsqueda, la clasificación y el cierre de tickets de soporte. Los agentes pueden asignarse incidencias. El diseño incluye la gestión de cuentas y categorías, los paneles por rol y el historial de conversación y solución.

La aplicación es el producto del TFG «Desarrollo de un sistema software usando un modelo de lenguaje de gran tamaño (LLM)», del Grado en Ingeniería Informática de la Escuela Técnica Superior de Ingenieros Informáticos de la Universidad Politécnica de Madrid. El TFG estudia el desarrollo asistido por Codex a partir de las interacciones y de los productos obtenidos durante el proyecto.

## Estado del proyecto

La ERS v1.0 es la línea base aprobada y congelada. La ERS v1.1 propone revisar la estrategia de evaluación de usabilidad (SC-01) y restringir el carácter U+0000 en los campos textuales ordinarios (SC-02). La propuesta de arquitectura incorpora ambos cambios y documenta el diseño, el contrato de la API y la estrategia de verificación. La ERS v1.1 y la arquitectura están pendientes de revisión y aprobación. La implementación y las pruebas sobre la aplicación corresponden a las fases siguientes.

## Documentación

### Requisitos

- [ERS v1.0](docs/requisitos/ERS_v1.0.md)
- [ERS v1.1](docs/requisitos/ERS_v1.1.md)
- [Control de cambios y comprobaciones de la revisión](docs/requisitos/control-de-cambios.md)

### Arquitectura y diseño

- [Drivers arquitectónicos](docs/architecture/design/01-drivers.md)
- [Arquitectura del sistema, estrategia de verificación y trazabilidad](docs/architecture/design/02-architecture.md)
- [Modelo de dominio y persistencia](docs/architecture/design/03-domain-and-data.md)
- [Seguridad y concurrencia](docs/architecture/design/04-security-and-concurrency.md)
- [Contrato REST](docs/architecture/design/05-api.md) y [especificación OpenAPI](docs/architecture/openapi.yaml)
- [Diagramas Mermaid](docs/architecture/diagrams/)
- [Registro de decisiones arquitectónicas](docs/architecture/decisiones.md)

### Evidencias y referencias del TFG

- [Historiales de conversaciones exportadas con SpecStory](.specstory/history/)
- [Plantilla de memoria del TFG de la ETSI Informáticos](docs/referencias/plantilla-tfg-etsiinf.docx)
- [Guía de citas IEEE](docs/referencias/ieee-citation-reference.pdf)
- [Instrucciones permanentes para Codex](AGENTS.md)
