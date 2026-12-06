# CHANGELOG - FINANZAPP

Este archivo registra los cambios relevantes realizados en el proyecto FINANZAPP.

El historial se organiza por versiones o etapas de desarrollo. Los identificadores de commit permiten relacionar cada modificación con el repositorio Git.

## [Unreleased]

### Integración continua con CircleCI
- Incorporación del archivo `.circleci/config.yml`.
- Configuración del entorno de ejecución con Bun 1.4.4.
- Preparación del servicio PostgreSQL 16 para las pruebas automatizadas.
- Ejecución de validaciones TypeScript y pruebas de API.
- Incorporación de etapas de construcción del frontend y validación Docker.

Commit: `c9e5921`

### Corrección del pipeline de GitHub Actions
- Retiro de la instrucción temporal utilizada para provocar un fallo controlado.
- Restablecimiento de la configuración normal del workflow.
- Conservación de la trazabilidad de la prueba y su corrección.

Commit: `d03c2e7`

### Prueba controlada de integración continua
- Incorporación temporal de una etapa para provocar un fallo intencional.
- Verificación de la detección del código de salida 1 por GitHub Actions.

Commit: `90e62cf`

### Ajustes de infraestructura y base de datos
- Corrección del montaje del script SQL en Docker Compose.

Commit: `70d15eb`

---

## Convención de versionamiento

El proyecto adopta como referencia el versionamiento semántico:

`MAJOR.MINOR.PATCH`

Las versiones de lanzamiento se registrarán mediante etiquetas Git cuando se establezcan formalmente. Hasta entonces, los cambios se documentan bajo la sección `Unreleased`.
