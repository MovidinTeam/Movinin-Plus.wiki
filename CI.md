# Arquitectura de Integración Continua (CI) con GitHub Actions

## 1. Introducción
En el proyecto **Movinin+**, la adopción de prácticas **DevOps** es fundamental para garantizar la estabilidad, escalabilidad y mantenibilidad de la plataforma. Para automatizar el ciclo de vida del desarrollo de software, se ha implementado un ecosistema de **Integración Continua (CI)** basado en **GitHub Actions**.

Debido a que la solución está estructurada como un monorepo que integra múltiples tecnologías (Backend en Node.js/Express, Frontends en React y una aplicación móvil en React Native/Expo), los flujos de trabajo (*workflows*) se encargan de orquestar de forma aislada e independiente la verificación de cada componente. Esto garantiza que cualquier cambio enviado a la rama principal (`main`) sea seguro y cumpla con los estándares de calidad del equipo.

---

## 2. Desglose Técnico de los Flujos de Trabajo (Workflows)

A continuación, se describen los 7 flujos automatizados que configuran el pipeline del repositorio:

### 2.1. `build.yml` (Construcción y Revisión Estática)
* **Eventos de Disparo (*Triggers*):** Se ejecuta ante cualquier `push` o `pull_request` dirigido a la rama `main`.
* **Proceso de Ejecución:**
  1. Configura un entorno virtual sobre la última versión estable de Ubuntu (`ubuntu-latest`) e inicializa Node.js (v20.x).
  2. Navega secuencialmente de forma aislada a las carpetas `/backend`, `/admin`, `/frontend` y `/mobile`.
  3. Ejecuta la instalación limpia de dependencias e inicia el proceso de *linting* (`npm run lint`) para auditar la calidad sintáctica del código bajo las reglas de ESLint.
  4. Ejecuta el proceso de compilación de producción (`npm run build`). En el frontend web, genera y añade las variables de entorno de producción (`.env`) apuntando a los servidores en la nube (ej. Render).
  5. Si el evento es un `push` en la rama `main`, empaqueta el compilado estático del frontend y lo despliega automáticamente en **GitHub Pages**.
* **Propósito en DevOps:** Actúa como la primera línea de defensa de la infraestructura. Previene el almacenamiento de código defectuoso o mal formateado en la rama principal y automatiza la actualización de la demo pública del sistema.

### 2.2. `test.yml` (Pruebas Automatizadas y Cobertura)
* **Eventos de Disparo (*Triggers*):** Se ejecuta tras un `push` en la rama `main`.
* **Proceso de Ejecución:**
  1. Aprovisiona de forma nativa **servicios efímeros en contenedores** dentro de la máquina virtual de GitHub: una instancia de base de datos NoSQL con `MongoDB 6` y un servidor SMTP local simulado con `Mailhog`.
  2. Crea dinámicamente un archivo `.env` seguro en el entorno de pruebas, inyectando variables y credenciales encriptadas guardadas en los *GitHub Secrets* y *Variables* del repositorio.
  3. Ejecuta las pruebas unitarias y de integración del servidor backend (`npm test`).
  4. Exporta los reportes de cobertura (`cobertura-coverage.xml`) y los sincroniza de manera automática con las plataformas externas **Codecov** y **Coveralls**.
  5. En caso de fallo en la carga de reportes, un script de la API de GitHub (`actions/github-script`) intercepta el error y añade una advertencia en los comentarios de los *Issues* de rastreo activos.
* **Propósito en DevOps:** Garantiza la integridad funcional de la lógica de negocio. Asegura que los cambios técnicos recientes o correcciones de bugs no generen regresiones en los flujos críticos de la aplicación (como la autenticación, reservas y pasarelas de pago).

### 2.3. `containerize.yml` (Contenerización e Imágenes Docker)
* **Eventos de Disparo (*Triggers*):** Se activa mediante un `push` en `main` o de manera manual (*Workflow Dispatch*) permitiendo al desarrollador seleccionar el entorno objetivo (`development`, `staging`, `production`).
* **Proceso de Ejecución:**
  1. Inicializa una estrategia de matriz para procesar en paralelo los tres componentes web de la arquitectura (`frontend`, `backend`, `admin`).
  2. Duplica los archivos de configuración base para entornos de contenedorización (`.env.docker.example` a `.env.docker`).
  3. Ejecuta el comando `docker build`, compilando los microservicios mediante sus respectivos `Dockerfile` y los etiqueta utilizando el hash de confirmación de Git (`github.sha`) en minúsculas para cumplir con el estándar de nombres del **GitHub Container Registry (GHCR)**.
* **Propósito en DevOps:** Estandariza el empaquetado del software. Prepara el código para ser distribuido bajo el concepto de "Infraestructura como Código", permitiendo que la aplicación corra exactamente igual en el servidor en la nube que en los entornos locales de desarrollo.

### 2.4. `bump-version.yml` (Versionado Semántico Automatizado)
* **Eventos de Disparo (*Triggers*):** Se ejecuta automáticamente cuando se publica un nuevo *Release* en el repositorio o manualmente ingresando una etiqueta específica.
* **Proceso de Ejecución:**
  1. Configura una máquina virtual basada en Windows (`windows-latest`) y utiliza scripts avanzados de **PowerShell**.
  2. Consulta la API de GitHub para extraer la versión del último release publicado (ej. `v1.1.0`) y remueve el prefijo "v".
  3. Aplica lógica matemática de versionado semántico (*Semantic Versioning*): incrementa el número menor (*minor*), y si este llega o supera el límite de estabilidad (.9), realiza el reinicio e incrementa el número mayor (*major*).
  4. Invoca el script interno `./__scripts/bump-version.ps1` para reescribir las versiones en los archivos locales de metadatos.
  5. El bot de GitHub Actions realiza un *commit* automatizado de mantenimiento (`chore: bump version...`) y empuja los cambios con permisos de escritura tanto a la rama `main` como a la rama `demo`.
* **Propósito en DevOps:** Elimina el error humano en la gestión de versiones. Automatiza el control de los estados de entrega del software (*releases*), asegurando que el historial de producción mantenga una correlación numérica estricta y transparente.

### 2.5. `releases.yml` (Historial de Cambios - Changelog)
* **Eventos de Disparo (*Triggers*):** Se ejecuta al publicarse un nuevo *Release* en GitHub o mediante activación manual.
* **Proceso de Ejecución:**
  1. Descarga el repositorio con el historial completo de commits (`fetch-depth: 0`).
  2. Inicializa Node.js y descarga las dependencias generales.
  3. Ejecuta el script de compilación documental (`npm run releases`), el cual extrae de forma automatizada los mensajes de commits y pull requests cerrados desde la versión anterior.
  4. Actualiza e inserta las notas estructuradas en el archivo `.github/RELEASES.md`.
  5. Realiza un *pull con rebase* automático para unificar la rama por defecto del repositorio y empuja la actualización documental de forma segura.
* **Propósito en DevOps:** Mantiene la trazabilidad y la visibilidad de la evolución del sistema. Proporciona al equipo de desarrollo y a los *stakeholders* una bitácora automatizada y limpia de todos los cambios, mejoras y correcciones introducidas en cada versión.

### 2.6. `update-mobile-app-url.yml` (Sincronización del Artefacto Móvil)
* **Eventos de Disparo (*Triggers*):** Se ejecuta tras la publicación de un nuevo *Release* o por disparo manual.
* **Proceso de Ejecución:**
  1. Determina el nombre exacto de la última etiqueta de versión en el repositorio.
  2. Genera dinámicamente un archivo estructurado en formato JSON (`.github/latest-release.json`).
  3. Inyecta en el JSON la URL exacta y directa de descarga del instalador de Android (`.apk`) que se empaqueta adjunto en ese release de GitHub.
  4. El bot de Actions realiza un commit del archivo y lo empuja a la rama por defecto, ejecutando un bucle de reintentos (*retry loop*) de hasta 3 oportunidades con retrasos asíncronos en caso de que existan conflictos de concurrencia en el servidor.
* **Propósito en DevOps:** Desacopla la entrega del artefacto. Permite que cualquier aplicación externa o el mismo frontend web consulten un archivo JSON estático muy ligero para conocer siempre cuál es la última versión disponible de la app móvil y redirigir al usuario al enlace de descarga correcto sin alterar el código fuente.

### 2.7. `loc.yml` (Métricas de Líneas de Código)
* **Eventos de Disparo (*Triggers*):** Se ejecuta en cada `push` directo en la rama `main`.
* **Proceso de Ejecución:**
  1. Descarga el repositorio e invoca una acción especializada en análisis de volumen de código (`shadowmoose/GHA-LoC-Badge`).
  2. Realiza un escaneo total de las líneas del monorepo, aplicando una regla estricta de exclusión (`ignore`) para no contar carpetas de dependencias (`node_modules`), reportes de cobertura, metadatos temporales de TypeScript o archivos de configuración locales (`.env`).
  3. Calcula el conteo neto e imprime las métricas en la consola de Actions.
  4. Genera una medalla visual (Badge en formato SVG) con el conteo total en color verde y la despliega de forma aislada en una rama huérfana llamada `loc`.
* **Propósito en DevOps:** Monitoreo y visibilidad del proyecto. Proporciona un indicador ágil del volumen y complejidad del software en el archivo principal del repositorio, sirviendo como métrica de auditoría técnica.

---

## 3. Conclusión e Impacto Metodológico
La implementación de estos flujos de trabajo en GitHub Actions permite que el equipo opere bajo un marco de desarrollo seguro y profesional. Al automatizar las tareas repetitivas (revisión de formato, ejecución de pruebas, compilación de entornos Docker y generación de documentación), los desarrolladores pueden enfocarse puramente en resolver tareas del sprint, reduciendo a cero el tiempo desperdiciado en configuraciones manuales y garantizando un software robusto en cada entrega.