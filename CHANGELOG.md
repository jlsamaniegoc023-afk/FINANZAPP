# CHANGELOG - FINANZAPP

Este archivo registra los cambios relevantes realizados en FINANZAPP.
Se organiza por versiones y conserva referencias a los commits de Git.

## [Unreleased]

En esta sección se documentarán los cambios posteriores a la última versión publicada.

---

## [1.0.0] - 2026-12-05

Primera versión formal del proyecto FINANZAPP.

### Integración continua y automatización
- Incorporación de la configuración de integración continua con CircleCI.
- Configuración del entorno de ejecución con Bun 1.4.4.
- Preparación del servicio PostgreSQL 16 para las pruebas automatizadas.
- Incorporación de validaciones TypeScript y pruebas de API.
- Validación de la construcción del frontend y de las imágenes Docker.

Commit de configuración CircleCI: `c9e5921`

### Automatización con GitHub Actions
- Ejecución de una prueba controlada para comprobar la detección de fallos del workflow.
- Corrección posterior de la configuración temporal de prueba.
- Conservación de la trazabilidad de la ejecución y su corrección.

Commit de prueba controlada: `90e62cf`
Commit de corrección: `d03c2e7`

### Infraestructura y base de datos
- Corrección del montaje del script SQL en Docker Compose.
- Preparación de imágenes independientes para la aplicación y PostgreSQL.
- Validación de la comunicación entre la aplicación y la base de datos en un entorno aislado.

Commit de ajuste de infraestructura: `70d15eb`

### Seguridad y construcción Docker
- Fortalecimiento de las exclusiones de archivos sensibles y copias de respaldo en los contextos Docker.
- Incorporación de reglas específicas para limitar el contexto de construcción de PostgreSQL.

Commit de seguridad Docker: `7a00aff`

### Publicación de imágenes
- Publicación de la imagen `finanzapp-app` en GitHub Container Registry.
- Publicación de la imagen `finanzapp-db` en GitHub Container Registry.
- Disponibilidad de las etiquetas `1.0.0`, `latest` y `sha-7a00aff` para ambas imágenes.
- Verificación de los digest de las seis referencias publicadas.

### Versionamiento y trazabilidad
- Adopción del versionamiento semántico `MAJOR.MINOR.PATCH`.
- Creación de la etiqueta Git anotada `v1.0.0`.
- Asociación de la versión `v1.0.0` con el commit `7a00aff`.

---

## Convención de versionamiento semántico

FINANZAPP adopta el formato `MAJOR.MINOR.PATCH`:

- **MAJOR:** cambios incompatibles con versiones anteriores.
- **MINOR:** incorporación de funcionalidades compatibles.
- **PATCH:** correcciones compatibles con la versión publicada.

Las versiones formales se identificarán mediante etiquetas Git, por ejemplo: `v1.0.0`, `v1.1.0` y `v1.0.1`.

Las modificaciones futuras se registrarán inicialmente en `Unreleased` y se trasladarán a la sección de la versión correspondiente cuando se publique una nueva versión.

### Verificacion de integracion continua
- Fecha de prueba: 2026-12-08 08:01
- Validacion: cambio controlado para demostrar el flujo GitHub y Jenkins.

### Verificacion de integracion continua
- Fecha de prueba: 2026-12-08 09:42
- Validacion: cambio controlado para demostrar el flujo GitHub y Jenkins.
