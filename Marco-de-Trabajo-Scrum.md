# Proceso de Implementación de Scrum en el Proyecto Movinin+

## 1. Introducción

Para la gestión del proyecto Movinin+ se adoptó el marco de trabajo Scrum, con el
objetivo de organizar el desarrollo de manera iterativa e incremental, facilitando la
planificación, el seguimiento y la entrega continua de funcionalidades sobre la
plataforma base de gestión de alquileres Movin' In.

La implementación se realizó utilizando herramientas de GitHub, específicamente
**GitHub Issues**, **GitHub Projects** y **GitHub Actions**, permitiendo representar los
eventos, roles y artefactos definidos por Scrum.

## 2. Conformación del Equipo Scrum

**Product Owner.** El rol de Product Owner fue asumido por una persona externa al
equipo de desarrollo, especialista en el dominio inmobiliario. Su responsabilidad
consistió en definir las necesidades del negocio, priorizar el Product Backlog y validar
el valor de los incrementos entregados al finalizar cada Sprint.

**Scrum Master.** El rol de Scrum Master fue asumido por otra persona externa al equipo
de desarrollo, especialista en metodologías ágiles. Su función fue garantizar el
cumplimiento de las prácticas Scrum, facilitar los eventos y promover la mejora continua
del proceso.

**Equipo de Desarrollo.** El equipo de desarrollo estuvo conformado por cinco
integrantes, todos con el rol de Developer:

- Renzo Geomar Mamani Quispe
- Emanuel David Hilacondo Begazo
- Sergio Emilio Estrada Arce
- Christian Alexander Yana Huanca
- Brayan Carlos Auccacusi Conde

El equipo fue responsable de transformar las Historias de Usuario priorizadas en
incrementos funcionales del sistema durante cada Sprint.

## 3. Construcción del Product Backlog

La implementación inició con la elaboración del Product Backlog del producto, compuesto
por **63 ítems** (Historias de Usuario y tareas técnicas) asociados a los principales
módulos del ecosistema Movinin+. Cada ítem fue documentado como un Issue de GitHub con:

- Descripción funcional (formato "Como [rol], quiero [acción], para [beneficio]") para
  las Historias de Usuario.
- Labels de módulo (`backend`, `frontend`, `mobile`, `client-web`, `admin-panel`,
  `security`, `devops`, `infrastructure`, `database`, `payments`, `documentation`,
  `enhancement`, `core`, `setup`, `ci-cd`).
- Prioridad (`High` / `Medium` / `Low`).
- Estimación mediante Story Points (campo Size: XS=1, S=2, M=3, L=5).
- Asignación a un Sprint mediante el campo de iteración del Project (Sprint 0 a Sprint 5).

### Detalle del Product Backlog (Historias de Usuario)

| HU | Issue | Título | Módulo | Prioridad | Story Points |
|---|---|---|---|---|---|
| HU-01 | #76 | Como Administrador, quiero iniciar sesión en un panel seguro para gestionar la plataforma | admin-panel / frontend | High | 3 |
| HU-02 | #77 | Como Administrador, quiero crear, listar y editar usuarios (Agencias y Clientes) | admin-panel / frontend | High | 2 |
| HU-03 | #78 | Como Administrador, quiero gestionar (CRUD) la lista de ubicaciones o ciudades | backend / feature / frontend | High | 3 |
| HU-04 | #80 | Como Agencia, quiero un panel para gestionar mis propios datos y propiedades | admin-panel / frontend | High | 3 |
| HU-05 | #82 | Como Agencia, quiero crear y listar las propiedades de mi inventario | backend / core / frontend | High | 5 |
| HU-06 | #83 | Como Agencia, quiero subir y gestionar múltiples imágenes para una propiedad | backend / feature / frontend | High | 3 |
| HU-07 | #84 | Como Agencia, quiero editar las características, disponibilidad y precio de mis propiedades | backend / feature / frontend | High | 3 |
| HU-08 | #85 | Como Administrador, quiero poder ver el inventario global de todas las agencias | client-web / frontend | High | 3 |
| HU-09 | #86 | Como Cliente, quiero una página de inicio con un buscador principal (Ubicación, fechas) | client-web / frontend | High | 3 |
| HU-10 | #87 | Como Cliente, quiero ver un listado paginado de propiedades disponibles | client-web / frontend | High | 5 |
| HU-11 | #88 | Como Cliente, quiero filtrar los resultados por características (precio, tipo, disponibilidad) | feature / frontend | High | 3 |
| HU-12 | #89 | Como Cliente, quiero ver el detalle completo de una propiedad (imágenes, descripción) | client-web / frontend | High | 3 |
| HU-13 | #90 | Como Cliente, quiero registrarme o iniciar sesión desde la aplicación web | frontend / security | High | 2 |
| HU-14 | #91 | Como Cliente, quiero un panel "Mi Cuenta" para gestionar mi perfil y preferencias de idioma | feature / frontend | Medium | 2 |
| HU-15 | #95 | Como Cliente, quiero seleccionar fechas en el detalle de la propiedad y ver el precio | feature / frontend | High | 3 |
| HU-16 | #96 | Como Cliente, quiero un flujo de Checkout seguro para ingresar mis datos de pago | frontend / payments | High | 5 |
| HU-17 | #98 | Como Cliente, quiero ver mi historial de reservas y su estado (Pendiente, Pagado, Cancelado) | feature / frontend | High | 3 |
| HU-18 | #99 | Como Agencia, quiero recibir una notificación por correo cuando se realiza una nueva reserva | backend / enhancement | Medium | 2 |
| HU-19 | #101 | Como Cliente (Móvil), quiero poder iniciar sesión en mi cuenta desde la app | mobile / security | High | 2 |
| HU-20 | #102 | Como Cliente (Móvil), quiero usar el buscador y ver la lista de propiedades adaptada a pantallas pequeñas | feature / mobile | High | 5 |
| HU-21 | #103 | Como Cliente (Móvil), quiero ver los detalles de la propiedad y mi historial de reservas | feature / mobile | High | 3 |
| HU-22 | #105 | Como Usuario (Móvil), quiero recibir notificaciones push sobre el estado de mis reservas | feature / mobile | High | 2 |

**Total de Historias de Usuario: 22 — 70 Story Points.**

### Detalle del Product Backlog (Tareas técnicas e infraestructura)

| Tarea | Issue | Título | Módulo | Prioridad | Story Points |
|---|---|---|---|---|---|
| T-01 | #38 | Realizar presentación utilizando GitHub Pages sobre el proyecto elegido (Movinin) | documentation | Medium | 1 |
| T-02 | #55 | Definir roles Scrum del equipo | documentation | High | 1 |
| T-03 | #57 | Hacer fork del repositorio Movinin | devops | High | 1 |
| T-04 | #58 | Levantar Movinin con Docker Compose localmente | devops | Medium | 1 |
| T-05 | #51 | Documentar stack tecnológico en GitHub Pages | documentation | Low | 1 |
| T-06 | #63 | Inicializar repositorio y configurar monorepo (Backend, Frontend, Admin) | infrastructure / setup | High | 3 |
| T-07 | #64 | Configurar pipeline de CI/CD (GitHub Actions) y linter (ESLint) | ci-cd / devops | High | 3 |
| T-08 | #65 | Diseñar arquitectura de la base de datos (Modelo E-R NoSQL) y levantar cluster en MongoDB | backend / database | High | 3 |
| T-09 | #66 | Configurar estructura del servidor Express, variables de entorno y conexión a DB | backend / setup | High | 2 |
| T-10 | #67 | Implementar Docker y Docker Compose para entorno de desarrollo local | devops / infrastructure | Medium | 5 |
| T-11 | #68 | Configurar bucket de almacenamiento estático (CDN) para imágenes de propiedades | backend / infrastructure | Medium | 2 |
| T-12 | #69 | Implementar modelos de datos de Usuario (User) y Token en MongoDB | backend / database | High | 2 |
| T-13 | #70 | Desarrollar endpoints REST para Registro (Sign Up) y encriptación de contraseñas (bcrypt) | backend / security | High | 3 |
| T-14 | #71 | Implementar sistema de login con JWT y protección de rutas (Middlewares) | backend / core / security | Medium | 3 |
| T-15 | #72 | Configurar servicio SMTP (Nodemailer) e implementar envío de correos transaccionales | backend / infrastructure | Medium | 3 |
| T-16 | #73 | Implementar flujo de verificación de cuenta por correo electrónico (Activation link) | backend / security | High | 3 |
| T-17 | #74 | Implementar flujo de recuperación y reseteo de contraseña | backend / security | Medium | 3 |
| T-18 | #75 | Implementar endpoints de gestión de perfil (Actualizar datos, Subir/Eliminar avatar) | backend / feature | Medium | 3 |
| T-19 | #79 | Implementar internacionalización (i18n) base en el panel de administración | enhancement / frontend | Low | 2 |
| T-20 | #81 | Implementar modelo de datos de Propiedad en MongoDB | backend / database | High | 2 |
| T-21 | #92 | Implementar modelo de datos de Reservas (Booking) con validación de fechas conflictivas | backend / core | High | 5 |
| T-22 | #93 | Integrar API de Stripe y configurar webhooks de confirmación de pago | backend / payments | High | 5 |
| T-23 | #94 | Integrar API de PayPal (opcional/alternativo) como método de pago | backend / payments | Medium | 3 |
| T-24 | #97 | Implementar lógica de Backend para generar el recibo y enviar confirmación por email | backend / feature | Medium | 2 |
| T-25 | #61 | Habilitar pipeline CD para despliegue de staging en GitHub Pages (Frontend) | devops | High | 1 |
| T-26 | #52 | Documentar guía de instalación local en Wiki | documentation | — | 1 |
| T-27 | #54 | Documentar módulos y componentes en GitHub Wiki | documentation | — | 1 |
| T-28 | #53 | Documentar arquitectura de software en Wiki | documentation | — | 2 |
| T-29 | #48 | Bug: bloqueo del pipeline (timeout) por incompatibilidad de mocks ESM y promesas | devops / bug | High | 1 |
| T-30 | #50 | Bug: fallo en el pipeline por errores de formato de ESLint (saltos de línea innecesarios) | devops / bug | High | 1 |
| T-31 | #60 | Bug: configurar permisos de escritura en Actions para resolver bloqueos de Git (Error 128) | devops / bug | Medium | 1 |
| T-32 | #56 | Research: fallos en la ejecución de los workflows CI iniciales (doc, build, Unit Testing) tras el fork | devops / help wanted | High | 3 |
| T-33 | #100 | Inicializar proyecto con Expo, React Native y configurar navegación (React Navigation) | mobile / setup | High | 3 |
| T-34 | #104 | Configurar Expo Push Notifications e integrarlas con el Backend (Modelo PushToken) | backend / mobile | High | 3 |
| T-35 | #106 | Auditar seguridad (CORS, Rate Limiting, sanitización de inputs contra XSS/NoSQL Injection) | backend / security | High | 3 |
| T-36 | #107 | Integrar Sentry para monitoreo de errores en producción (Backend y Frontends) | devops / infrastructure | Medium | 2 |
| T-37 | #108 | Configurar despliegue de Base de Datos en producción (MongoDB Atlas - Tier Producción) | database / devops | High | 2 |
| T-38 | #109 | Desplegar servicios Frontend (Web y Admin) en Vercel o Netlify | devops / frontend | High | 3 |
| T-39 | #110 | Desplegar servidor Node.js/Express en plataforma de alojamiento (Render, Heroku, AWS o DigitalOcean) | backend / devops | High | 3 |
| T-40 | #111 | Configurar dominios personalizados y certificados SSL (HTTPS) | devops / infrastructure | Medium | 2 |
| T-41 | #112 | Escribir documentación final técnica en GitHub (README.md) y Wiki | documentation | Low | 2 |

**Total de tareas técnicas: 41 — 94 Story Points.**

**Total del Product Backlog: 63 ítems — 164 Story Points.**

A continuación, una breve nota funcional de cada Historia de Usuario:

- **HU-01 (Login admin):** acceso seguro al panel de administración para gestionar la
  plataforma global.
- **HU-02 (Gestión de usuarios):** alta, listado y edición de cuentas de Agencias y
  Clientes desde el panel admin.
- **HU-03 (CRUD ubicaciones):** administración de la lista jerárquica de ubicaciones y
  ciudades del sistema.
- **HU-04 (Panel de Agencia):** espacio propio de cada Agencia para gestionar sus datos y
  propiedades.
- **HU-05 (Inventario de Agencia):** alta y listado de propiedades pertenecientes a una
  Agencia.
- **HU-06 (Galería de imágenes):** carga y gestión de múltiples imágenes por propiedad.
- **HU-07 (Edición de propiedad):** actualización de características, disponibilidad y
  precio de una propiedad ya creada.
- **HU-08 (Inventario global):** vista consolidada para el Administrador de todas las
  propiedades de todas las Agencias.
- **HU-09 (Home con buscador):** página de inicio con buscador principal por ubicación y
  fechas.
- **HU-10 (Listado paginado):** resultados de búsqueda de propiedades con paginación.
- **HU-11 (Filtros):** refinamiento de resultados por precio, tipo y disponibilidad.
- **HU-12 (Detalle de propiedad):** vista ampliada con imágenes y descripción completa.
- **HU-13 (Registro/login web):** alta y autenticación de Clientes desde la web.
- **HU-14 (Mi Cuenta):** panel de perfil con gestión de datos personales e idioma.
- **HU-15 (Selección de fechas y precio):** cálculo dinámico del costo de alquiler según
  las fechas elegidas.
- **HU-16 (Checkout):** flujo de pago seguro para completar la reserva.
- **HU-17 (Historial de reservas):** consulta de reservas pasadas y su estado.
- **HU-18 (Notificación a Agencia):** aviso automático por correo ante una nueva reserva.
- **HU-19 (Login móvil):** autenticación de Clientes desde la app móvil.
- **HU-20 (Buscador móvil):** búsqueda y listado de propiedades adaptado a pantallas
  pequeñas.
- **HU-21 (Detalle y reservas móvil):** vista de detalle de propiedad e historial de
  reservas en la app.
- **HU-22 (Notificaciones push):** alertas push sobre el estado de las reservas del
  Cliente.

## 4. Planificación de Sprints

Una vez priorizado el Product Backlog, se realizó el Sprint Planning para distribuir las
22 Historias de Usuario y las 41 tareas técnicas en seis iteraciones, agrupándolas por
dependencia técnica y valor de negocio incremental.

### Sprint 0 — Fundación del Proyecto

**Período:** 28 Abr – 13 May
**Objetivo:** Seleccionar y analizar el producto open source base (Movinin), configurar
el entorno de trabajo y definir los roles del equipo.

**Descripción:** Sprint de preparación que estableció la infraestructura mínima del
equipo: fork del repositorio, definición de roles Scrum, validación del entorno local con
Docker Compose y documentación inicial del stack en GitHub Pages.

**Tareas incluidas:** #38, #55, #57, #58, #51.
**Story Points:** 5
**Resultado esperado:** Plan de proyecto aprobado, entorno local funcionando, roles del
equipo definidos.

### Sprint 1 — Infraestructura Base y Autenticación

**Período:** 14 May – 27 May
**Objetivo:** Construir la base técnica del monorepo (backend, frontend, admin) e
implementar el sistema completo de autenticación.

**Descripción:** Sobre el entorno validado en el Sprint 0, este sprint construyó la
columna vertebral técnica del proyecto: arquitectura de base de datos, servidor Express,
pipeline de CI/CD, y todo el flujo de autenticación (registro, login con JWT,
verificación por correo, recuperación de contraseña, gestión de perfil). También se
resolvieron los primeros bloqueos del pipeline de CI (mocks ESM y formato ESLint) y se
documentó la wiki inicial del proyecto.

**Tareas e historias incluidas:** #63, #64, #65, #66, #67, #68, #69, #70, #71, #72, #73,
#74, #75, #48, #50, #52, #53, #54, #60, #56.
**Story Points:** 48
**Resultado esperado:** Backend con autenticación completa (JWT, verificación de cuenta,
recuperación de contraseña), pipeline de CI/CD estable, wiki técnica documentada.

### Sprint 2 — Gestión de Agencias y Propiedades

**Período:** 28 May – 10 Jun
**Objetivo:** Habilitar el panel de Administrador y el panel de Agencia para la gestión
completa del catálogo de propiedades, y estabilizar el despliegue continuo.

**Descripción:** Con la autenticación ya operativa, este sprint construyó los paneles de
gestión: el Administrador puede iniciar sesión y administrar usuarios y ubicaciones, y
cada Agencia obtiene su propio panel para crear, editar y gestionar imágenes de sus
propiedades. En paralelo se resolvió el bloqueo crítico del pipeline (Timeout por
incompatibilidad de mocks) y se habilitó el despliegue continuo de staging en GitHub
Pages, condición necesaria antes de exponer el catálogo a los clientes en el sprint
siguiente.

**Tareas e historias incluidas:** #76, #77, #78, #79, #80, #81, #82, #83, #84, #61.
**Story Points:** 27
**Resultado esperado:** Panel de Administrador funcional (usuarios, ubicaciones), panel
de Agencia funcional (alta, edición e imágenes de propiedades), pipeline de CI/CD
estabilizado con despliegue continuo a staging.

### Sprint 3 — Experiencia de Compra y Pagos

**Período:** 11 Jun – 24 Jun
**Objetivo:** Completar el flujo de cara al Cliente: descubrimiento de propiedades,
checkout, pago y gestión de cuenta.

**Descripción:** Este es el sprint de mayor alcance del proyecto: conecta el catálogo de
propiedades ya construido (Sprint 2) con todo el recorrido del Cliente final. Se
implementa el registro/login web, la home con buscador, el listado paginado y filtrado de
propiedades, el detalle completo de cada propiedad, la selección de fechas con cálculo de
precio, el modelo de datos de Reservas con validación de conflictos, el Checkout, la
integración con Stripe y PayPal, la generación de recibo y confirmación por correo, la
notificación a la Agencia ante una nueva reserva, el historial de reservas del Cliente, y
el panel "Mi Cuenta".

**Historias y tareas incluidas:** #85, #86, #87, #88, #89, #90, #91, #92, #93, #94, #95,
#96, #97, #98, #99.
**Story Points:** 49
**Resultado esperado:** Flujo de compra funcional de principio a fin: búsqueda, detalle,
selección de fechas, checkout, pago (Stripe/PayPal), confirmación por correo al Cliente y
a la Agencia, historial de reservas y panel de cuenta operativo.

### Sprint 4 — Aplicación Móvil

**Período:** 25 Jun – 08 Jul
**Objetivo:** Llevar el flujo principal del Cliente (login, búsqueda, detalle, reservas y
notificaciones) a una aplicación móvil nativa.

**Descripción:** Con el flujo web completo (Sprint 3), este sprint replica la experiencia
del Cliente en una app móvil construida con Expo y React Native: inicialización del
proyecto y navegación, login, buscador y listado de propiedades adaptado a pantallas
pequeñas, detalle de propiedad e historial de reservas, y notificaciones push sobre el
estado de las reservas integradas con el backend. En paralelo se refuerza la seguridad
del backend y se prepara la infraestructura de producción.

**Historias y tareas incluidas:** #100, #101, #102, #103, #104, #105, #106, #107, #108.
**Story Points:** 25
**Resultado esperado:** App móvil funcional (iOS/Android vía Expo) con login, búsqueda,
detalle de propiedad, historial de reservas y notificaciones push; backend auditado en
seguridad, monitoreado con Sentry y base de datos de producción configurada en MongoDB
Atlas.

### Sprint 5 — Despliegue a Producción y Documentación Final

**Período:** 09 Jul – 22 Jul
**Objetivo:** Desplegar el sistema completo a producción y cerrar la documentación
técnica final del proyecto.

**Descripción:** Último sprint del roadmap. Con todos los módulos funcionales
(web, admin, mobile, backend) ya completados en los sprints anteriores, este sprint se
enfoca exclusivamente en llevar el sistema a un entorno de producción real: despliegue de
los frontends en Vercel o Netlify, despliegue del backend en una plataforma de
alojamiento, configuración de dominio propio con certificados SSL, y la redacción de la
documentación técnica final en el README y la Wiki del repositorio.

**Tareas incluidas:** #109, #110, #111, #112.
**Story Points:** 10
**Resultado esperado:** Sistema completo (web, admin, backend) accesible públicamente
mediante dominio propio con HTTPS, y documentación técnica final publicada.

### Resumen de Sprints

| Sprint | Período | Issues incluidas | Story Points |
|---|---|---|---|
| Sprint 0 | 28 Abr – 13 May | #38, #51, #55, #57, #58 | 5 |
| Sprint 1 | 14 May – 27 May | #48, #50, #52, #53, #54, #56, #60, #63–#75 | 48 |
| Sprint 2 | 28 May – 10 Jun | #61, #76–#84 | 27 |
| Sprint 3 | 11 Jun – 24 Jun | #85–#99 | 49 |
| Sprint 4 | 25 Jun – 08 Jul | #100–#108 | 25 |
| Sprint 5 | 09 Jul – 22 Jul | #109–#112 | 10 |
| **Total** | | **63 issues** | **164** |

## 5. Gestión del Sprint Backlog

Durante cada Sprint, las Historias de Usuario seleccionadas fueron descompuestas en
tareas técnicas específicas dentro de GitHub Projects. Cada tarea incluyó:

- Tamaño relativo (XS, S, M, L).
- Estimación en Story Points (equivalente a horas de esfuerzo relativo).
- Prioridad (`High`, `Medium`, `Low`).
- Tipo (`Task`, `User Story`, `Bug`, `Research`).
- Asignación a uno o más integrantes del equipo (campo Assignees).

Esta descomposición permitió realizar un seguimiento detallado del trabajo en equipo,
manteniendo cada tarea visible en el tablero del Sprint correspondiente.

### Sprint 3 — Tareas del Sprint con mayor carga (Experiencia de Compra y Pagos)

| ID | Issue | Tarea | Size | Priority | Tipo |
|---|---|---|---|---|---|
| T3-01 | #85 | Inventario global de todas las agencias | M | High | User Story |
| T3-02 | #86 | Página de inicio con buscador principal | M | High | User Story |
| T3-03 | #87 | Listado paginado de propiedades disponibles | L | High | User Story |
| T3-04 | #88 | Filtrar resultados por características | M | High | User Story |
| T3-05 | #89 | Detalle completo de propiedad | M | High | User Story |
| T3-06 | #90 | Registro/login desde la aplicación web | S | High | User Story |
| T3-07 | #91 | Panel "Mi Cuenta" | S | Medium | User Story |
| T3-08 | #92 | Modelo de datos de Reservas (Booking) con validación de conflictos | L | High | Task |
| T3-09 | #93 | Integrar API de Stripe y webhooks de confirmación | L | High | Task |
| T3-10 | #94 | Integrar API de PayPal | M | Medium | Task |
| T3-11 | #95 | Selección de fechas y cálculo de precio | M | High | User Story |
| T3-12 | #96 | Flujo de Checkout seguro | L | High | User Story |
| T3-13 | #97 | Lógica de backend para recibo y confirmación por email | S | Medium | Task |
| T3-14 | #98 | Historial de reservas y su estado | M | High | User Story |
| T3-15 | #99 | Notificación a la Agencia por nueva reserva | S | Medium | User Story |

### Sprint 4 — Tareas del Sprint (Aplicación Móvil)

| ID | Issue | Tarea | Size | Priority | Tipo |
|---|---|---|---|---|---|
| T4-01 | #100 | Inicializar proyecto con Expo, React Native y navegación | M | High | Task |
| T4-02 | #101 | Login móvil | S | — | User Story |
| T4-03 | #102 | Buscador y listado responsivo de propiedades | L | — | User Story |
| T4-04 | #103 | Detalle de propiedad e historial de reservas (móvil) | M | — | User Story |
| T4-05 | #104 | Configurar Expo Push Notifications con el backend | M | High | Task |
| T4-06 | #105 | Notificaciones push de estado de reserva | S | — | User Story |
| T4-07 | #106 | Auditar seguridad (CORS, Rate Limiting, sanitización) | M | High | Task |
| T4-08 | #107 | Integrar Sentry en backend y frontends | S | Medium | Task |
| T4-09 | #108 | Configurar MongoDB Atlas (Tier Producción) | S | High | Task |

## 6. Implementación de los Artefactos Scrum

**Product Backlog.** Representó el conjunto completo de 63 ítems (22 Historias de Usuario
y 41 tareas técnicas) del proyecto Movinin+, organizado y gestionado como Issues dentro
de GitHub, con labels de módulo, prioridad y estimación, totalizando 164 Story Points.

**Sprint Backlog.** Cada Sprint Backlog estuvo conformado por las Historias de Usuario
seleccionadas para la iteración y sus respectivas tareas técnicas, visibles en las
columnas "Sprint Backlog" e "In progress" del tablero de GitHub Projects.

**Incremento.** Al finalizar cada Sprint se generó un incremento potencialmente
entregable: al cierre del Sprint 2 las Agencias podían gestionar su inventario completo
de propiedades; al cierre del Sprint 3 el Cliente podía completar una reserva de
principio a fin (búsqueda, checkout, pago y notificación); y al cierre del Sprint 5 el
sistema completo (web, admin, backend) quedó desplegado y accesible públicamente en
producción.

## 7. Implementación de los Eventos Scrum

**Sprint Planning.** Al inicio de cada Sprint se seleccionaron las Historias de Usuario y
tareas técnicas de mayor prioridad y valor de negocio, siguiendo un criterio de
dependencia funcional claro: primero la infraestructura y autenticación (Sprint 1, 48
SP), luego la gestión de Agencias y propiedades (Sprint 2, 27 SP) como prerrequisito del
catálogo, después la experiencia de compra del Cliente (Sprint 3, 49 SP) que consume ese
catálogo, posteriormente la réplica móvil de esa misma experiencia (Sprint 4, 25 SP), y
finalmente el despliegue a producción (Sprint 5, 10 SP). Para cada selección se ponderó
la capacidad del equipo frente a la suma de Story Points del Sprint y la complejidad
relativa de cada tarea (tamaño XS a L), priorizando siempre que una Historia de Usuario no
quedara planificada antes que la tarea técnica de la que dependía funcionalmente —por
ejemplo, el modelo de Reservas (#92) se planificó en el mismo Sprint que el Checkout (#96)
y no después, precisamente para no bloquear su desarrollo.

**Daily Scrum.** Las reuniones diarias fueron simuladas mediante la actualización
continua de los items del tablero de GitHub Projects. En lugar de una simple revisión
genérica de "lo hecho y lo pendiente", el seguimiento se centró en mover cada Issue entre
los estados reales del Kanban (Product Backlog → Sprint Backlog → In progress → In
review → Done) a medida que avanzaba el trabajo, lo que dejó evidencia concreta de
bloqueos puntuales y su resolución, por ejemplo:

- El bloqueo del pipeline de CI por incompatibilidad de mocks ESM (#48) y los fallos de
  formato de ESLint (#50), ambos detectados durante el Sprint 1 y resueltos antes de
  iniciar el Sprint 2.
- El error de permisos de escritura en Actions (Error 128, #60), que bloqueaba los
  workflows de CI y se resolvió dentro del mismo Sprint 1.
- La investigación abierta sobre fallos en los workflows iniciales de CI tras el fork del
  repositorio (#56, label `Research`), que requirió un seguimiento diario más cercano por
  tratarse de una tarea de diagnóstico y no de implementación directa.

**Sprint Review.** Al finalizar cada Sprint se revisó el incremento desarrollado y se
comparó el trabajo completado con lo planificado inicialmente, usando como evidencia el
estado de cierre ("Done") de las Historias de Usuario y tareas del Sprint en GitHub
Projects. Por ejemplo, al cierre del Sprint 3 se verificó específicamente que el flujo de
pago funcionara de extremo a extremo probando tanto la integración de Stripe (#93) como
la de PayPal (#94), y no solo que ambos issues estuvieran marcados como completados; y al
cierre del Sprint 2 se validó que una Agencia pudiera completar el ciclo real de alta de
propiedad con imágenes (#82, #83) antes de declarar el incremento como entregado.

**Sprint Retrospective.** Después de cada Sprint se documentaron observaciones puntuales
relacionadas con:

- **Precisión de las estimaciones:** el Sprint 1 concentró 48 Story Points frente a un
  promedio de 27 SP en los sprints intermedios, lo que evidenció una subestimación inicial
  del esfuerzo que implica construir la infraestructura base (modelos de datos,
  autenticación completa y pipeline de CI/CD) en una sola iteración.
- **Dependencias no previstas:** el módulo de Reservas (#92) y los métodos de pago (#93,
  #94) resultaron más interdependientes de lo planificado, ya que el Checkout (#96) no
  podía probarse de forma aislada sin tener primero un modelo de Booking validado.
- **Problemas de coordinación:** al ser un equipo de cinco Developers sin roles
  diferenciados entre sí, varias tareas del Sprint 1 y Sprint 2 quedaron asignadas a
  múltiples integrantes simultáneamente (visible en el campo Assignees de varios Issues),
  lo que en retrospectiva sugirió la necesidad de una asignación más explícita por tarea
  en los sprints siguientes.
- **Oportunidades de mejora:** a partir del Sprint 3 se observó una distribución más
  pareja del trabajo (49 SP repartidos entre 15 ítems, frente a 48 SP entre 20 ítems del
  Sprint 1, pero sin nuevos bugs de pipeline), lo que se documentó como una mejora directa
  derivada de la retrospectiva del Sprint 1.

## 8. Uso de GitHub para la Simulación de Scrum

La implementación práctica de Scrum se apoyó en GitHub mediante los siguientes
componentes:

**GitHub Issues.** Cada Historia de Usuario y cada tarea técnica fue registrada como un
Issue, etiquetado con su módulo correspondiente (`backend`, `frontend`, `mobile`,
`client-web`, `admin-panel`, `security`, `devops`, `infrastructure`, `database`,
`payments`, `documentation`, `enhancement`, `core`, `setup`, `ci-cd`) y su prioridad
(`High`, `Medium`, `Low`). El campo Type distinguió entre `User Story` (22 ítems),
`Task` (38 ítems), `Bug` (3 ítems: #48, #50, #60) y `Research` (1 ítem: #56).

**GitHub Projects.** Se utilizó un tablero (vista Kanban y vista de tabla "Backlog") con
las columnas Product Backlog → Sprint Backlog → In progress → In review → Done. Cada
Issue se asoció a un Sprint (de Sprint 0 a Sprint 5) mediante un campo personalizado de
iteración, lo que permitió filtrar y agrupar el trabajo por Sprint directamente en el
tablero. Adicionalmente se usaron campos personalizados de tamaño (Size: XS/S/M/L) y
estimación numérica para dimensionar cada ítem.

**GitHub Actions.** Se implementaron automatizaciones para:

- Ejecución de pruebas (tests del backend).
- Procesos de build.
- Validaciones de calidad (lint con ESLint).
- Empaquetado en contenedores (containerize) y gestión de releases.

Sobre estas automatizaciones se registraron y resolvieron tres incidencias documentadas
como Bugs durante el Sprint 1 (#48, #50, #60), lo que confirma que el pipeline de CI/CD no
solo se configuró, sino que requirió iteración activa para estabilizarse.

## 9. Gestión de Dependencias

Durante la planificación se identificaron dependencias críticas entre Historias de
Usuario y tareas técnicas:

- Todo el flujo de gestión de propiedades (HU-05 a HU-08, Sprint 2) depende de que el
  modelo de datos de Propiedad en MongoDB (#81) y la autenticación de Agencias (Sprint 1)
  estén implementados.
- El listado y detalle de propiedades para el Cliente (HU-09 a HU-12, Sprint 3) depende
  de que las Agencias ya hayan cargado su inventario en el Sprint 2.
- La selección de fechas y precio (HU-15) depende del modelo de datos de Reservas con
  validación de conflictos (#92).
- El Checkout (HU-16) depende de HU-15 (fechas y precio) y de las integraciones de pago
  Stripe (#93) y PayPal (#94).
- El historial de reservas y su estado (HU-17) depende de que el flujo de pago (HU-16)
  esté operativo.
- La notificación a la Agencia (HU-18) depende de que exista una reserva confirmada, por
  lo tanto de HU-16 (Checkout).
- Las funcionalidades móviles de detalle y reservas (HU-21) dependen de que el login móvil
  (HU-19) esté implementado.
- Las notificaciones push móviles (HU-22) dependen de la configuración previa de Expo
  Push Notifications como tarea técnica (#104).
- El despliegue a producción (Sprint 5) depende de que el pipeline de CI/CD esté
  estabilizado (resuelto en el Sprint 1) y de que la auditoría de seguridad del backend
  (#106) y el monitoreo con Sentry (#107) se hayan completado en el Sprint 4.

## 10. Resultados de la Implementación

La aplicación del marco Scrum permitió:

- Organizar el trabajo de manera incremental a lo largo de seis Sprints, desde la
  fundación del proyecto hasta el despliegue a producción.
- Priorizar funcionalidades según valor de negocio: primero infraestructura y
  autenticación, luego gestión de Agencias, después experiencia de compra del Cliente,
  posteriormente la réplica móvil, y finalmente el despliegue.
- Gestionar dependencias técnicas de forma controlada, evitando por ejemplo construir el
  Checkout antes de contar con un modelo de Reservas validado.
- Dar seguimiento al progreso mediante herramientas colaborativas (GitHub Issues y
  Projects), incluyendo la identificación y cierre de tres bugs de pipeline durante el
  Sprint 1.
- Mantener una visión clara del estado del proyecto en cada Sprint (entre 5 y 49 Story
  Points por iteración), así como trazabilidad completa desde la definición de requisitos
  (Historias de Usuario) hasta la validación final de los incrementos (cierre de Issues).

## 11. Conclusiones

La implementación de Scrum en el proyecto Movinin+ permitió estructurar el desarrollo de
63 ítems de trabajo (164 Story Points) mediante seis iteraciones cortas y objetivos
claramente definidos. El uso de Product Backlog, Sprint Backlog, Incrementos, eventos
Scrum y herramientas de GitHub (Issues para Historias de Usuario y tareas, Projects con
campo de iteración para Sprints) facilitó la organización del trabajo, el seguimiento
continuo y la entrega progresiva de valor sobre la plataforma base de Movin' In.

La experiencia demostró que Scrum constituye una metodología adecuada para proyectos de
adaptación y extensión de software existente, especialmente cuando se combina con
herramientas colaborativas ligeras y procesos automatizados de integración continua. La
concentración de carga técnica en el Sprint 1 (48 SP) frente al resto de iteraciones (5 a
49 SP) también dejó como aprendizaje la importancia de descomponer con mayor granularidad
los sprints de infraestructura base en proyectos futuros.