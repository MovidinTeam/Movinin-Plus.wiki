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

El Product Backlog del proyecto Movinin+ está compuesto exclusivamente por **38
Historias de Usuario (HU)**, documentadas como Issues de GitHub con:

- Descripción funcional (formato "Como [rol], quiero [acción], para [beneficio]").
- Labels de módulo (`admin-panel`, `agency-panel`, `client-web`, `mobile`, `backend`,
  `security`, `core`, `moderation`, `settings`, `inventory`, `feature`, `booking-core`,
  `ui-ux`, `notifications`, `search`, `conversion`, `payments`).
- Estimación mediante Story Points (campo Size: XS=2, S=3, M=5, L=8).
- Asignación a un Sprint mediante el campo de iteración del Project.

### Detalle del Product Backlog

| HU | Issue | Título | Módulo | Story Points |
|---|---|---|---|---|
| US01 | #120 | Como Administrador, quiero iniciar sesión en el panel seguro | admin-panel / security | 5 |
| US02 | #122 | Como Administrador, quiero recuperar mi contraseña olvidada | admin-panel / security | 3 |
| US03 | #123 | Como Administrador, quiero cambiar mi contraseña desde el perfil | admin-panel / security | 2 |
| US04 | #124 | Como Administrador, quiero registrar y activar cuentas de Agencias | admin-panel / core | 5 |
| US13 | #133 | Como Agencia, quiero iniciar sesión en mi panel privado y ver solo mis datos | agency-panel / security | 5 |
| US05 | #125 | Como Administrador, quiero listar, editar y suspender Agencias | admin-panel / moderation | 5 |
| US06 | #126 | Como Administrador, quiero gestionar (CRUD) la lista de Países | admin-panel / settings | 3 |
| US07 | #127 | Como Administrador, quiero gestionar (CRUD) las Ubicaciones/Ciudades | admin-panel / settings | 3 |
| US08 | #128 | Como Administrador, quiero listar, editar y suspender cuentas de Clientes | admin-panel / moderation | 5 |
| US09 | #129 | Como Administrador, quiero ver el inventario global de propiedades de todas las Agencias | admin-panel / inventory | 3 |
| US14 | #134 | Como Agencia, quiero actualizar mi perfil (logo, nombre, teléfono, descripción) | agency-panel / feature | 3 |
| US15 | #135 | Como Agencia, quiero crear propiedades con todos sus detalles en mi inventario | agency-panel / inventory | 8 |
| US16 | #136 | Como Agencia, quiero subir y gestionar múltiples imágenes para una propiedad | agency-panel / inventory | 5 |
| US17 | #137 | Como Agencia, quiero editar el precio, características y disponibilidad de mis propiedades | agency-panel / inventory | 5 |
| US10 | #130 | Como Administrador, quiero crear una reserva manualmente desde el panel | admin-panel / booking-core | 5 |
| US11 | #131 | Como Administrador, quiero gestionar y actualizar el estado de cualquier reserva | admin-panel / booking-core | 5 |
| US12 | #132 | Como Administrador, quiero ver un calendario visual con todas las reservas | admin-panel / ui-ux | 5 |
| US18 | #138 | Como Agencia, quiero ver mis reservas activas en un calendario/scheduler | agency-panel / ui-ux | 5 |
| US19 | #139 | Como Agencia, quiero recibir un correo cuando se confirma una nueva reserva | backend / notifications | 3 |
| US20 | #140 | Como Cliente, quiero registrarme con email y contraseña en la plataforma | client-web / security | 5 |
| US21 | #141 | Como Cliente, quiero iniciar sesión en la plataforma web | client-web / security | 3 |
| US22 | #142 | Como Cliente, quiero recuperar mi contraseña desde el sitio web | client-web / security | 2 |
| US23 | #143 | Como Cliente, quiero ver una landing page con un buscador de propiedades | client-web / search | 5 |
| US24 | #144 | Como Cliente, quiero ver un listado paginado de propiedades disponibles | client-web / search | 8 |
| US25 | #145 | Como Cliente, quiero filtrar los resultados por precio, tipo y características | client-web / search | 5 |
| US26 | #146 | Como Cliente, quiero ver el detalle completo de una propiedad (imágenes, etc.) | client-web / conversion | 5 |
| US27 | #147 | Como Cliente, quiero seleccionar fechas y ver el precio total antes de reservar | client-web / conversion | 5 |
| US28 | #148 | Como Cliente, quiero completar el pago de mi reserva de forma segura | client-web / payments | 8 |
| US29 | #149 | Como Cliente, quiero ver mi historial de reservas y cancelar una reserva pendiente | booking-core / client-web | 5 |
| US30 | #150 | Como Cliente, quiero actualizar mi perfil y cambiar el idioma de la interfaz | client-web / feature | 3 |
| US31 | #151 | Como Cliente (Móvil), quiero iniciar sesión en la app desde mi dispositivo | mobile / security | 3 |
| US34 | #152 | Como Cliente (Móvil), quiero buscar propiedades por ubicación y fechas | mobile / search | 8 |
| US33 | #154 | Como Cliente (Móvil), quiero recuperar mi contraseña olvidada desde la app | mobile / security | 2 |
| US32 | #153 | Como Cliente (Móvil), quiero registrarme con mis datos desde la app | mobile / security | 5 |
| US35 | #103 | Como Cliente (Móvil), quiero ver los detalles de la propiedad y mi historial de reservas | feature / mobile | 5 |
| US36 | #101 | Como Cliente (Móvil), quiero completar el pago de mi reserva desde la app | mobile / security | 8 |
| US37 | #102 | Como Cliente (Móvil), quiero recibir notificaciones push sobre el estado de mis reservas | feature / mobile | 5 |
| US38 | #105 | Como Cliente (Móvil), quiero gestionar mi perfil y configuración desde la app | feature / mobile | 5 |

**Total del Product Backlog: 38 Historias de Usuario — 178 Story Points.**

A continuación, una breve nota funcional de cada Historia de Usuario:

- **US01–US04, US13 (Acceso y cuentas iniciales):** autenticación del Administrador y de
  la Agencia, recuperación y cambio de contraseña, y registro/activación de cuentas de
  Agencias por parte del Administrador.
- **US05–US09, US14–US17 (Gestión administrativa y de inventario):** moderación de
  Agencias y Clientes desde el panel admin, configuración de países y ubicaciones,
  visibilidad del inventario global, y gestión completa del perfil e inventario de
  propiedades por parte de cada Agencia (alta, imágenes, precio y disponibilidad).
- **US10–US12, US18–US19 (Gestión de reservas back-office):** creación y administración
  manual de reservas desde el panel admin, calendario visual de reservas tanto para el
  Administrador como para la Agencia, y notificación por correo a la Agencia ante una
  nueva reserva confirmada.
- **US20–US30 (Experiencia web del Cliente):** registro, login y recuperación de
  contraseña en la web, landing con buscador, listado paginado y filtrado de propiedades,
  detalle de propiedad, selección de fechas con cálculo de precio, pago seguro, historial
  y cancelación de reservas, y gestión de perfil/idioma.
- **US31–US38 (Experiencia móvil del Cliente):** réplica completa del flujo del Cliente
  en la app móvil: registro, login, recuperación de contraseña, búsqueda por ubicación y
  fechas, detalle de propiedad e historial, pago de reserva, notificaciones push y gestión
  de perfil.

## 4. Planificación de Sprints

Una vez priorizado el Product Backlog, se realizó el Sprint Planning para distribuir las
38 Historias de Usuario en cinco iteraciones quincenales, agrupándolas por dependencia
funcional y valor de negocio incremental: primero los accesos y cuentas base, luego la
gestión administrativa y de inventario, después las reservas desde el back-office, a
continuación toda la experiencia web del Cliente, y finalmente la réplica móvil.

### Sprint 1 — Accesos y Cuentas Base

**Período:** 10 May – 23 May

#### Sprint Backlog

| HU | Issue | Título | Size | Story Points |
|---|---|---|---|---|
| US01 | #120 | Como Administrador, quiero iniciar sesión en el panel seguro | M | 5 |
| US02 | #122 | Como Administrador, quiero recuperar mi contraseña olvidada | S | 3 |
| US03 | #123 | Como Administrador, quiero cambiar mi contraseña desde el perfil | XS | 2 |
| US04 | #124 | Como Administrador, quiero registrar y activar cuentas de Agencias | M | 5 |
| US13 | #133 | Como Agencia, quiero iniciar sesión en mi panel privado y ver solo mis datos | M | 5 |

**Total Sprint 1: 5 Historias de Usuario — 20 Story Points.**

#### Sprint Planning

Se priorizó este conjunto de Historias de Usuario por ser la base de acceso de todo el
sistema: sin autenticación de Administrador ni de Agencia, ningún otro módulo
administrativo o de inventario podía construirse ni probarse. Se seleccionaron US01 a
US04 (ciclo completo de acceso del Administrador, incluyendo recuperación y cambio de
contraseña) junto con US13 (acceso aislado por Agencia), dejando fuera de este sprint el
acceso del Cliente final, que depende de un catálogo de propiedades que todavía no
existe.

#### Daily Scrum

El seguimiento diario se centró en el avance del modelo de autenticación compartido entre
Administrador y Agencia, verificando que el aislamiento de datos de US13 (cada Agencia
solo ve los suyos) no introdujera fugas de información hacia el panel de Administrador.
Se registró el avance de cada Historia moviéndola entre los estados Sprint Backlog → In
progress → In review → Done a medida que se completaban login, recuperación y cambio de
contraseña.

#### Sprint Review

Al cierre del sprint se validó el incremento entregado: un Administrador podía iniciar
sesión, recuperar y cambiar su contraseña, y registrar/activar una cuenta de Agencia; y
esa Agencia podía iniciar sesión en un panel propio viendo únicamente sus datos. Se
verificó el aislamiento de datos entre Agencias como criterio de aceptación central de
US13.

#### Sprint Retrospective

Se documentó que, al ser la primera iteración funcional del proyecto, el mayor riesgo
identificado fue la reutilización de lógica de autenticación entre los dos roles
(Administrador y Agencia) sin duplicar código; se acordó mantener un módulo de seguridad
compartido como base para los accesos de Cliente que se construirían en sprints
posteriores.

### Sprint 2 — Gestión Administrativa e Inventario de Agencias

**Período:** 24 May – 06 Jun

#### Sprint Backlog

| HU | Issue | Título | Size | Story Points |
|---|---|---|---|---|
| US05 | #125 | Como Administrador, quiero listar, editar y suspender Agencias | M | 5 |
| US06 | #126 | Como Administrador, quiero gestionar (CRUD) la lista de Países | S | 3 |
| US07 | #127 | Como Administrador, quiero gestionar (CRUD) las Ubicaciones/Ciudades | S | 3 |
| US08 | #128 | Como Administrador, quiero listar, editar y suspender cuentas de Clientes | M | 5 |
| US09 | #129 | Como Administrador, quiero ver el inventario global de propiedades de todas las Agencias | S | 3 |
| US14 | #134 | Como Agencia, quiero actualizar mi perfil (logo, nombre, teléfono, descripción) | S | 3 |
| US15 | #135 | Como Agencia, quiero crear propiedades con todos sus detalles en mi inventario | L | 8 |
| US16 | #136 | Como Agencia, quiero subir y gestionar múltiples imágenes para una propiedad | M | 5 |
| US17 | #137 | Como Agencia, quiero editar el precio, características y disponibilidad de mis propiedades | M | 5 |

**Total Sprint 2: 9 Historias de Usuario — 40 Story Points.**

#### Sprint Planning

Con el acceso ya resuelto en el Sprint 1, este sprint se enfocó en dotar de contenido al
sistema: por un lado, las herramientas de moderación y configuración del Administrador
(Agencias, Clientes, países, ubicaciones e inventario global); por otro, el flujo
completo de la Agencia para poblar su propio catálogo (perfil, alta de propiedades,
imágenes y edición). Se priorizó US15 (alta de propiedades) como historia central, dado
que ninguna funcionalidad de búsqueda o reserva en sprints posteriores podía probarse sin
datos reales de propiedades.

#### Daily Scrum

Al ser el sprint con mayor carga (40 SP, el más alto de todo el proyecto), el seguimiento
diario priorizó detectar cuellos de botella entre la creación de propiedades (US15) y la
gestión de imágenes (US16), ya que ambas historias dependían del mismo modelo de datos de
Propiedad. Se monitoreó de cerca el avance de US09 (inventario global) por ser la
historia que consume directamente los datos creados en US15.

#### Sprint Review

Se validó que una Agencia pudiera completar el ciclo real de alta de una propiedad con
imágenes y disponibilidad, y que esos datos aparecieran correctamente reflejados en el
inventario global del Administrador (US09), confirmando la integración entre ambos roles
antes de declarar el incremento como entregado. También se revisó que la suspensión de
Agencias (US05) y Clientes (US08) no afectara datos ya creados por cuentas activas.

#### Sprint Retrospective

Se identificó que la concentración de 40 Story Points en un solo sprint generó más carga
de la planificada, especialmente por la complejidad de US15 (Size L); como mejora para
sprints siguientes se acordó vigilar con más atención el total de SP por iteración y
evitar agrupar más de una historia de Size L por sprint salvo que el resto de la carga sea
baja.

### Sprint 3 — Gestión de Reservas (Back-office)

**Período:** 07 Jun – 20 Jun

#### Sprint Backlog

| HU | Issue | Título | Size | Story Points |
|---|---|---|---|---|
| US10 | #130 | Como Administrador, quiero crear una reserva manualmente desde el panel | M | 5 |
| US11 | #131 | Como Administrador, quiero gestionar y actualizar el estado de cualquier reserva | M | 5 |
| US12 | #132 | Como Administrador, quiero ver un calendario visual con todas las reservas | M | 5 |
| US18 | #138 | Como Agencia, quiero ver mis reservas activas en un calendario/scheduler | M | 5 |
| US19 | #139 | Como Agencia, quiero recibir un correo cuando se confirma una nueva reserva | S | 3 |

**Total Sprint 3: 5 Historias de Usuario — 23 Story Points.**

#### Sprint Planning

Con el inventario de propiedades ya disponible (Sprint 2), este sprint introdujo el
concepto de Reserva desde el back-office, antes de exponerlo al Cliente final en el
Sprint 4. Se priorizó la creación y gestión manual de reservas por el Administrador
(US10, US11) como base del modelo de datos de Reservas, seguido de las vistas de
calendario para Administrador y Agencia (US12, US18) y la notificación automática a la
Agencia (US19), que cierra el ciclo de comunicación back-office antes de abrir el flujo
público.

#### Daily Scrum

El seguimiento diario verificó que el modelo de datos de Reservas creado para US10
soportara correctamente los distintos estados gestionados en US11 (pendiente,
confirmada, cancelada), y que ambas vistas de calendario (US12, US18) consumieran ese
mismo modelo sin duplicar lógica entre el panel de Administrador y el de Agencia.

#### Sprint Review

Se validó el ciclo completo de una reserva creada manualmente por el Administrador: que
cambiara de estado correctamente (US11), que apareciera en ambos calendarios visuales
(US12 y US18), y que la Agencia recibiera la notificación por correo (US19) al momento de
la confirmación.

#### Sprint Retrospective

Se documentó que construir el modelo de Reservas desde el back-office (antes de la
versión pública del Cliente) permitió validar la lógica de estados y conflictos de fechas
con un menor riesgo, ya que los datos de prueba eran controlados directamente por el
equipo a través del panel de Administrador; se acordó mantener este mismo modelo de datos
sin modificaciones para el flujo de Cliente en el Sprint 4.

### Sprint 4 — Experiencia Web del Cliente

**Período:** 21 Jun – 04 Jul

#### Sprint Backlog

| HU | Issue | Título | Size | Story Points |
|---|---|---|---|---|
| US20 | #140 | Como Cliente, quiero registrarme con email y contraseña en la plataforma | M | 5 |
| US21 | #141 | Como Cliente, quiero iniciar sesión en la plataforma web | S | 3 |
| US22 | #142 | Como Cliente, quiero recuperar mi contraseña desde el sitio web | XS | 2 |
| US23 | #143 | Como Cliente, quiero ver una landing page con un buscador de propiedades | M | 5 |
| US24 | #144 | Como Cliente, quiero ver un listado paginado de propiedades disponibles | L | 8 |
| US25 | #145 | Como Cliente, quiero filtrar los resultados por precio, tipo y características | M | 5 |
| US26 | #146 | Como Cliente, quiero ver el detalle completo de una propiedad (imágenes, etc.) | M | 5 |
| US27 | #147 | Como Cliente, quiero seleccionar fechas y ver el precio total antes de reservar | M | 5 |
| US28 | #148 | Como Cliente, quiero completar el pago de mi reserva de forma segura | L | 8 |
| US29 | #149 | Como Cliente, quiero ver mi historial de reservas y cancelar una reserva pendiente | M | 5 |
| US30 | #150 | Como Cliente, quiero actualizar mi perfil y cambiar el idioma de la interfaz | S | 3 |

**Total Sprint 4: 11 Historias de Usuario — 54 Story Points.**

#### Sprint Planning

Este es el sprint de mayor alcance del proyecto (54 SP, 11 historias). Con el inventario
(Sprint 2) y el modelo de Reservas (Sprint 3) ya construidos y validados, se planificó el
recorrido completo del Cliente final en la web: acceso (US20-US22), descubrimiento
(US23-US26), reserva (US27-US28) y gestión posterior (US29-US30). Se decidió mantener
todas las historias del recorrido del Cliente en un mismo sprint para poder validar el
flujo de extremo a extremo como un único incremento coherente, en lugar de fragmentarlo
en iteraciones distintas.

#### Daily Scrum

Dada la carga del sprint, el seguimiento diario se organizó por sub-flujo: acceso,
búsqueda y pago, vigilando especialmente la dependencia entre US27 (selección de fechas y
precio) y US28 (pago), ya que el monto a cobrar en el pago depende directamente del
cálculo de precio resuelto en la historia anterior. También se dio seguimiento cercano a
US24 (listado paginado, Size L) por ser la historia de mayor complejidad de búsqueda.

#### Sprint Review

Se revisó el flujo completo de un Cliente nuevo: registro, login, búsqueda en la landing,
filtrado de resultados, visualización del detalle de una propiedad, selección de fechas
con el precio correcto, pago seguro de la reserva, y verificación de que esa reserva
apareciera en su historial (US29) y respetara el idioma configurado en su perfil (US30).

#### Sprint Retrospective

Se identificó que este sprint, al concentrar 54 Story Points (el valor más alto de las
cinco iteraciones), habría sido más manejable dividido en dos sprints (por ejemplo,
acceso+búsqueda en uno y reserva+pago en otro); se documentó como aprendizaje para la
planificación del Sprint 5, donde se decidió mantener un volumen más moderado de Story
Points por sprint.

### Sprint 5 — Experiencia Móvil del Cliente

**Período:** 05 Jul – 18 Jul

#### Sprint Backlog

| HU | Issue | Título | Size | Story Points |
|---|---|---|---|---|
| US31 | #151 | Como Cliente (Móvil), quiero iniciar sesión en la app desde mi dispositivo | S | 3 |
| US32 | #153 | Como Cliente (Móvil), quiero registrarme con mis datos desde la app | M | 5 |
| US33 | #154 | Como Cliente (Móvil), quiero recuperar mi contraseña olvidada desde la app | S | 2 |
| US34 | #152 | Como Cliente (Móvil), quiero buscar propiedades por ubicación y fechas | L | 8 |
| US35 | #103 | Como Cliente (Móvil), quiero ver los detalles de la propiedad y mi historial de reservas | M | 5 |
| US36 | #101 | Como Cliente (Móvil), quiero completar el pago de mi reserva desde la app | L | 8 |
| US37 | #102 | Como Cliente (Móvil), quiero recibir notificaciones push sobre el estado de mis reservas | M | 5 |
| US38 | #105 | Como Cliente (Móvil), quiero gestionar mi perfil y configuración desde la app | M | 5 |

**Total Sprint 5: 8 Historias de Usuario — 41 Story Points.**

#### Sprint Planning

Último sprint del roadmap. Con toda la experiencia del Cliente ya validada en la web
(Sprint 4), se planificó su réplica completa en la aplicación móvil: acceso (US31-US33),
búsqueda (US34), detalle e historial (US35), pago (US36), notificaciones push (US37) y
gestión de perfil (US38). Se priorizó reutilizar la misma lógica de negocio del backend
ya probada en la web, enfocando el esfuerzo del sprint en la capa de interfaz móvil y en
la integración de notificaciones push, exclusiva de este canal.

#### Daily Scrum

El seguimiento diario se centró en verificar que cada historia móvil consumiera
correctamente los mismos endpoints ya validados en el Sprint 4, evitando reimplementar
lógica de negocio en el cliente móvil. Se dio atención particular a US36 (pago desde la
app, Size L) por ser la historia de mayor riesgo al involucrar un flujo de pago en un
entorno móvil, y a US37 (notificaciones push) por depender de la integración con el
servicio de notificaciones del dispositivo.

#### Sprint Review

Se validó que un Cliente pudiera completar desde la app el mismo recorrido ya disponible
en la web: registro, login, búsqueda por ubicación y fechas, ver detalle y reservar con
pago seguro, recibir una notificación push sobre el estado de su reserva, y gestionar su
perfil. Se cerró el sprint confirmando paridad funcional entre la experiencia web y móvil
del Cliente.

#### Sprint Retrospective

Se documentó que reutilizar la lógica de negocio ya construida y probada en la web
(Sprint 4) redujo considerablemente el riesgo de este sprint a pesar de tener una carga
similar (41 SP); se concluyó que separar primero la experiencia web y luego su réplica
móvil, en lugar de construir ambas en paralelo, fue una decisión de planificación
acertada para todo el proyecto.

### Resumen de Sprints

| Sprint | Período | Historias incluidas | Story Points |
|---|---|---|---|
| Sprint 1 | 10 May – 23 May | US01, US02, US03, US04, US13 | 20 |
| Sprint 2 | 24 May – 06 Jun | US05–US09, US14–US17 | 40 |
| Sprint 3 | 07 Jun – 20 Jun | US10, US11, US12, US18, US19 | 23 |
| Sprint 4 | 21 Jun – 04 Jul | US20–US30 | 54 |
| Sprint 5 | 05 Jul – 18 Jul | US31–US38 | 41 |
| **Total** | | **38 Historias de Usuario** | **178** |

## 5. Implementación de los Artefactos Scrum

**Product Backlog.** Representó el conjunto completo de 38 Historias de Usuario del
proyecto Movinin+, organizado y gestionado como Issues dentro de GitHub, totalizando 178
Story Points.

**Sprint Backlog.** Cada uno de los cinco Sprints contó con su propio Sprint Backlog,
compuesto únicamente por las Historias de Usuario seleccionadas para esa iteración,
visibles en la columna "Sprint Backlog" del tablero de GitHub Projects y detalladas
individualmente en la sección 4 de este documento.

**Incremento.** Al finalizar cada Sprint se generó un incremento potencialmente
entregable: al cierre del Sprint 2, las Agencias podían gestionar su inventario completo
de propiedades; al cierre del Sprint 3, el back-office podía administrar reservas de
principio a fin; al cierre del Sprint 4, el Cliente podía completar una reserva real desde
la web; y al cierre del Sprint 5, ese mismo recorrido quedó disponible también desde la
aplicación móvil.

## 6. Uso de GitHub para la Simulación de Scrum

La implementación práctica de Scrum se apoyó en GitHub mediante los siguientes
componentes:

**GitHub Issues.** Cada Historia de Usuario fue registrada como un Issue, etiquetado con
su módulo correspondiente (`admin-panel`, `agency-panel`, `client-web`, `mobile`,
`backend`, `security`, `core`, `moderation`, `settings`, `inventory`, `feature`,
`booking-core`, `ui-ux`, `notifications`, `search`, `conversion`, `payments`).

**GitHub Projects.** Se utilizó un tablero (vista Kanban y vista de tabla) con la columna
Sprint Backlog como estado principal de planificación. Cada Issue se asoció a un Sprint
(de Sprint 1 a Sprint 5) mediante un campo personalizado de iteración, lo que permitió
filtrar y agrupar el trabajo por Sprint directamente en el tablero. Adicionalmente se usó
un campo personalizado de tamaño (Size: XS/S/M/L) para dimensionar cada Historia de
Usuario.

**GitHub Actions.** Se implementaron automatizaciones para ejecución de pruebas, procesos
de build, validaciones de calidad (lint) y empaquetado en contenedores, dando soporte
técnico continuo a la entrega de cada Sprint.

## 7. Gestión de Dependencias

Durante la planificación se identificaron dependencias críticas entre Historias de
Usuario:

- Todo el Sprint 2 (gestión administrativa e inventario) depende de que el acceso de
  Administrador y Agencia (Sprint 1) esté implementado.
- La creación de reservas desde el back-office (US10, Sprint 3) depende de que exista
  inventario de propiedades real, creado en US15 (Sprint 2).
- El listado y filtrado de propiedades para el Cliente (US24, US25, Sprint 4) depende de
  que las Agencias ya hayan cargado su inventario en el Sprint 2.
- La selección de fechas y precio (US27) depende del modelo de datos de Reservas validado
  en el back-office durante el Sprint 3.
- El pago de la reserva (US28) depende de US27 (cálculo de precio) y de tener un modelo
  de Reservas sin conflictos de fechas.
- El historial de reservas del Cliente (US29) depende de que el flujo de pago (US28) esté
  operativo.
- Todo el Sprint 5 (experiencia móvil) depende de que la lógica de negocio equivalente ya
  esté probada en el Sprint 4 (experiencia web), ya que ambos canales consumen el mismo
  backend.
- Las notificaciones push móviles (US37) dependen de la integración con el servicio de
  notificaciones del dispositivo, configurada específicamente para ese canal.

## 8. Resultados de la Implementación

La aplicación del marco Scrum permitió:

- Organizar el trabajo de manera incremental a lo largo de cinco Sprints, desde el acceso
  base hasta la paridad completa entre web y móvil.
- Priorizar funcionalidades según valor de negocio: primero accesos, luego gestión
  administrativa e inventario, después reservas desde el back-office, posteriormente la
  experiencia web del Cliente, y finalmente su réplica móvil.
- Gestionar dependencias técnicas de forma controlada, evitando por ejemplo construir el
  pago del Cliente (US28) antes de contar con un modelo de Reservas validado en el
  back-office.
- Dar seguimiento al progreso de cada Sprint mediante sus propios eventos (Planning,
  Daily Scrum, Review y Retrospective), documentando decisiones y aprendizajes
  específicos de cada iteración en lugar de un seguimiento genérico para todo el
  proyecto.
- Mantener una visión clara del estado del proyecto en cada Sprint (entre 20 y 54 Story
  Points por iteración), así como trazabilidad completa desde la definición de requisitos
  hasta la validación final de los incrementos.

## 9. Conclusiones

La implementación de Scrum en el proyecto Movinin+ permitió estructurar el desarrollo de
38 Historias de Usuario (178 Story Points) mediante cinco iteraciones, cada una con sus
propios eventos de Planning, Daily Scrum, Review y Retrospective. Esta granularidad por
Sprint facilitó identificar aprendizajes concretos de cada iteración, como la
sobrecarga del Sprint 4 (54 SP) frente al resto, y aplicar ese aprendizaje en la
planificación del Sprint 5.

La experiencia demostró que documentar los eventos Scrum de forma específica para cada
Sprint, en lugar de describirlos de manera general para todo el proyecto, ofrece una
trazabilidad más fiel del proceso real de desarrollo y permite evidenciar cómo las
decisiones tomadas en una retrospectiva influyeron directamente en la planificación de la
siguiente iteración.