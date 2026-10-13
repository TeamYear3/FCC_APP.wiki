# ✅ Definition of Done (DoD) - SPRINT2

La Definition of Done (DoD) establece los criterios mínimos de calidad que debe cumplir una Historia de Usuario antes de considerarse finalizada y apta para formar parte de un incremento del producto.

Su propósito es asegurar consistencia, calidad técnica y cumplimiento de los estándares acordados por el equipo.

---

## 🎯 Objetivos

- Garantizar la calidad del software.
- Reducir deuda técnica.
- Unificar criterios de aceptación.
- Facilitar la integración continua.
- Asegurar entregas consistentes en cada Sprint.

---

## ✔️ Criterios Principales

### 💻 Código

- Pull Request revisado y aprobado.
- Código sin errores de linting.
- Sin credenciales ni secretos expuestos.

### 🧪 Testing

- Cumplimiento de criterios de aceptación.
- Validación de funcionalidades implementadas.
- Verificación del flujo completo de usuario.

### 🔄 Integración

- Merge exitoso a la rama de desarrollo.
- Entorno Docker funcionando correctamente.
- Sin regresiones en funcionalidades existentes.

### 📚 Documentación

- Actualización de documentación técnica.
- Actualización del README cuando corresponda.

### 🔒 Seguridad

- Roles y permisos correctamente aplicados.
- Validación de accesos no autorizados.

---

### 📄 Documento Completo

📄 [Ver Definition of Done Completa](https://docs.google.com/document/d/1NvzoTB8oe3wHfHJv03IEtbP_mNx4PglP8H0I8YvvtPk/edit?tab=t.0)

----


# 📋 Definition of Done (DoD) — Sprint 3

**Alcance de Tickets:** TK073 al TK105  

---

## 🎯 Criterios de Aceptación y Calidad de la Entrega

Este documento establece las condiciones técnicas, operativas y de proceso que **DEBEN cumplirse al 100%** para dar por completada cualquier tarea o funcionalidad desarrollada durante el Sprint 3.

---

### 💻 1. Calidad de Código & Interfaz (UI / UX & Figma)
- [ ] **Alineación con Figma:** La interfaz respeta estrictamente la paleta cromática (`#0B0B0B`, `#1E1E1E`, `#FFCC00`), la jerarquía tipográfica y el diseño de tarjetas del Design System oficial.
- [ ] **Estandarización Iconográfica (SVG):** Cero emojis Unicode improvisados (`⚡`, `🚗`, `👤`, `✅`, `⚠️`, `📋`, etc.) en componentes. Todos fueron reemplazados por íconos SVG vectoriales limpios y responsivos con soporte para Dark Mode.
- [ ] **Diseño Mobile-First:** Las vistas operativas del taller (Órdenes de Trabajo, Checklist, Presupuestos, Diagnósticos por Foto y Agenda) son 100% navegables y utilizables desde dispositivos móviles (con áreas táctiles de al menos 48px de alto).
- [ ] **Compilación Limpia:** El proyecto frontend en Angular compila sin errores ni advertencias en modo producción (`ng build --configuration production`).

---

### ⚙️ 2. Backend, Persistencia & Rendimiento
- [ ] **Modelos y Migraciones Django:** Todos los cambios o agregados en modelos de Django (`tipo_motor`, `complejidad`, `estado_cobro`, `EN_PAUSA`) cuentan con sus archivos de migración generados y ejecutados correctamente sobre la base de datos PostgreSQL (`python manage.py migrate`).
- [ ] **Seguridad en Transacciones (Signals):** Las señales asincrónicas (envío de correos o hilos secundarios) utilizan `django.db.transaction.on_commit()` para garantizar que la transacción se consolide antes de consultar registros, evitando bloqueos de base de datos (`OperationalError: database table is locked`).
- [ ] **Consultas ORM sin N+1:** Los endpoints REST resuelven agregaciones y conteos mediante `annotate()`, `aggregate()`, `select_related()` o `prefetch_related()` sin incurrir en bucles de consulta N+1.

---

### 🧪 3. Testing & Verificación
- [ ] **Criterios de Aceptación al 100%:** Cada ticket (**TK073 al TK105**) cumple de manera verificable con la totalidad de los Criterios de Aceptación redactados en el Kanban.
- [ ] **Pruebas Automatizadas en Verde:** 
  - **Backend:** `python manage.py test` ejecuta todas las suites de pruebas unitarias e integración de Django al 100% exitosas.
  - **Frontend:** `ng test` (Vitest) ejecuta todos los archivos de prueba de Angular sin fallas.
- [ ] **Prueba de Flujo Completo (End-to-End):** Se verificó manualmente la navegación y operatividad de la funcionalidad completa en el navegador web sin errores ni excepciones en la consola de JavaScript.

---

### 🔀 4. Flujo Git & Reglas de Integración (FCC_APP)
- [ ] **Commits Atómicos:** Los cambios en el repositorio están empaquetados en commits atómicos e independientes según su responsabilidad (ej. desarrollo de funcionalidad/feature vs. arreglos estéticos/UI o refactors).
- [ ] **Ramas Efímeras para Pull Requests Atómicos:** El desarrollo continuo se realiza en la rama personal del desarrollador, pero cada ticket a integrar hacia `develop` se somete a revisión mediante un Pull Request atómico e independiente desde una rama temporal dedicada (`feature/tk<ID>-<slug>` o `fix/tk<ID>-<slug>`), prohibiendo PRs multitema.
- [ ] **Integración Exclusiva por PR y Limpieza Post-Merge:** La integración hacia `develop` se efectúa exclusivamente mediante PR aprobado sin conflictos. Una vez fusionado en `develop`, la rama efímera se elimina de inmediato en GitHub y en local, procediendo a sincronizar la rama personal con `develop`.
- [ ] **Revisión Previa de Borradores:** Todo borrador de comentario, descripción de PR o mensaje externo en GitHub fue mostrado y aprobado explícitamente en el chat antes de ser enviado o publicado.

---

### 📚 5. Documentación & Gestión Kanban
- [ ] **README.md Actualizado:** El archivo `README.md` describe la arquitectura completa del sistema, guía de puesta en marcha con Docker Compose, tabla de credenciales de prueba por rol y catálogo de endpoints principales.
- [ ] **Tablero Kanban & Milestones:** Cada ticket del Sprint 3 está movido a su columna correspondiente en el tablero Kanban de GitHub, enlazado a su **Historia de Usuario Padre (`Parent Issue`)** y asignado formalmente al **Milestone de Sprint 3**.

---

> [!NOTE]
> Esta Definition of Done aplica a todas las tarjetas del Sprint 3 (**TK073 al TK127**) como garantía de calidad y estándar de entrega técnica para el proyecto FCC_APP.




***
---

# 🚀 Definition of Done (DoD) — Sprint 4

**Alcance de Tickets:** TK131 al TK242  
**Hito:** Sprint 4 — Robustecimiento, Rendimiento, Accesibilidad Universal (WCAG 2.2 AA) & Automatización QA

---

## 🎯 Criterios de Aceptación y Calidad de la Entrega

Este documento establece las condiciones técnicas, funcionales, operativas y de proceso que **DEBEN cumplirse al 100%** para dar por completada cualquier tarjeta, funcionalidad, corrección o automatización desarrollada durante el Sprint 4.

---

### 💻 1. Calidad de Código & Interfaz Frontend (Angular 20/21 & UI/UX)
- [ ] **Sintaxis Exclusiva de Angular Control Flow:** La totalidad de las vistas y componentes implementan la sintaxis nativa de Angular 20/21 (`@if`, `@else`, `@for (track ...)`, `@switch`, `@case`, `@default`, `@empty`). Queda prohibido el uso de directivas estructurales antiguas (`*ngIf`, `*ngFor`).
- [ ] **Alineación con Figma & Design System:** Se respeta la paleta cromática (`#0B0B0B`, `#1E1E1E`, `#FFCC00`), diseño de tarjetas modulares con ícono a la izquierda, tipografía oficial y eliminación de elementos visuales redundantes o engañosos.
- [ ] **Estandarización de Formularios y Manejo de Errores:** Los formularios utilizan componentes reutilizables de error (`app-field-error`) mostrados junto a cada campo inválido, inputs con controles de visualización de contraseñas y sanitización de campos opcionales (evitando envío de cadenas vacías a la API).
- [ ] **Compilación Limpia:** Compilación exitosa en modo producción (`ng build --configuration production`) con cero errores de tipado TypeScript y cero advertencias de bundle no gestionadas.

---

### ♿ 2. Accesibilidad Universal (Normas WCAG 2.2 Nivel AA)
- [ ] **Contraste de Color:** Todos los textos y elementos interactivos cumplen con la relación de contraste mínima de **4.5:1** para texto normal y **3:1** para texto grande y componentes visuales/badges de estado del taller.
- [ ] **Navegación por Teclado & Foco Visible:** La interfaz es 100% operable mediante teclado (`Tab`, `Shift+Tab`, `Enter`, `Escape`, flechas) con indicador de foco claramente perceptible.
- [ ] **Semántica & Atributos ARIA:** Los mensajes de validación están vinculados al campo correspondiente mediante `aria-describedby` y `aria-invalid`, y los cambios dinámicos son notificados mediante regiones `aria-live`.
- [ ] **Título de Página Reactivo:** El servicio `Title` de Angular actualiza dinámicamente el título del navegador al navegar entre rutas (`FCC App - <Sección>`), permitiendo orientación inmediata al usuario y tecnologías de asistencia.
- [ ] **Diseño Responsivo y Reflow a 320px:** La interfaz permite zoom del 400% y navegación en pantallas de 320px sin pérdida de información, desbordamiento horizontal ni botones encimados, manteniendo áreas táctiles mínimas de 48px de alto.
- [ ] **Compatibilidad con Lectores de Pantalla:** Verificación del recorrido de los flujos principales mediante NVDA / lectores de pantalla con etiquetado claro de controles y botones.

---

### ⚙️ 3. Backend, Resiliencia, Seguridad & Persistencia (Django & PostgreSQL)
- [ ] **Respuestas y Excepciones Uniformes:** Todas las excepciones no controladas y errores de integridad son capturados por el manejador global devolviendo respuestas estructuradas en formato JSON con códigos HTTP adecuados (eliminación total de respuestas HTML 500).
- [ ] **Trazabilidad & Correlación Distribuida (`X-Request-ID`):** La API recibe, propaga e incluye el header `X-Request-ID` en logs de auditoría y en la respuesta HTTP, permitiendo la correlación unívoca de incidentes reportados desde el frontend.
- [ ] **Manejo de Concurrencia e Integridad Transaccional:** Generación de correlativos (como `numero_ot`) protegida contra condiciones de carrera mediante transacciones atómicas con bloqueo pesimista (`select_for_update`).
- [ ] **Gestión Robusta de Sesiones & Tokens JWT:** Rotación segura de Refresh Tokens con protección contra condiciones de carrera en renovaciones paralelas, y claims de usuario completos (nombre, apellido, roles) en el payload.
- [ ] **Normalización e Índices en Base de Datos:** Campos únicos opcionales normalizados como `null` en lugar de cadena vacía, y creación de índices PostgreSQL en campos de consulta y ordenamiento frecuente (estados, fechas de ingreso).
- [ ] **Desacople de Flujos Operativos:** La orden de trabajo permite su ingreso sin dependencia obligatoria de un turno previo, centralizando el registro de fechas en la zona horaria de Argentina (`America/Argentina/Buenos_Aires`).

---

### 🚀 4. Rendimiento & Estrategia de Carga
- [ ] **Carga Diferida con `@defer`:** Formularios pesados, modales secundarios y componentes complejos implementan bloques `@defer (on viewport/idle)` para reducir el tamaño del bundle principal.
- [ ] **Librerías de Alto Costo Diferidas:** Dependencias externas pesadas (como FullCalendar y sus plugins) se cargan bajo demanda únicamente al acceder al módulo de agenda.
- [ ] **Virtual Scrolling:** Listados con potencial crecimiento masivo de registros (directorio de clientes) implementan virtual scrolling para evitar la degradación del DOM.
- [ ] **Estrategia de Caché:** Implementación de caché HTTP en frontend para catálogos y consultas de baja variabilidad, complementada con soporte de caché Django en backend para consultas de solo lectura.

---

### 🧪 5. Pirámide de Automatización de Testing & QA
- [ ] **Pruebas Automatizadas Backend (DRF):**
  - Implementación bajo patrón AAA (Arrange-Act-Assert) y resolución dinámica de endpoints con `reverse()`.
  - Validación de casos felices (200/201), validación de errores de serializer por campo (400), pruebas de seguridad por rol (401 anónimo, 403 no autorizado) y validación de verbos no permitidos (405).
  - Ejecución sobre base de datos PostgreSQL de test aislada y reporte de cobertura generado con `coverage.py`.
- [ ] **Automatización de API con Postman & Newman:**
  - Colección Postman v2.1 organizada en carpetas por recurso con entornos parametrizados (`{{baseUrl}}`) sin credenciales fijas.
  - Flujo CRUD encadenado con extracción dinámica de variables de entorno (IDs).
  - Automatización por línea de comandos mediante Newman con generación de reportes HTML (`htmlextra`) y JUnit XML.
- [ ] **Pruebas End-to-End (E2E) con Playwright:**
  - Arquitectura basada en Page Object Model (POM) con selectores estándar y accesibles (`get_by_role`, `data-testid`).
  - Cobertura de flujos críticos de negocio: autenticación, gestión de clientes/vehículos y flujo operativo de taller.
  - Generación de capturas de pantalla y trazas automáticas ante fallos para diagnóstico ágil.
- [ ] **Auditoría Automatizada de Accesibilidad (axe-core):**
  - Integración de `@axe-core/playwright` en los flujos principales con **cero violaciones de impacto Crítico y Serio**.

---

### 🔀 6. Flujo Git, Ciclo de Ramas & Gobernanza (FCC_APP)
- [ ] **Commits Atómicos por Responsabilidad:** Los cambios se empaquetan en commits independientes según su naturaleza (funcionalidad, UI/UX, accesibilidad, testing, documentación).
- [ ] **Ramas Efímeras por Ticket:** Cada tarjeta se desarrolla en una rama temporal dedicada (`feature/tk<ID>-<slug>` o `fix/tk<ID>-<slug>`) derivada de la rama personal `laura-zarate`. Quedan prohibidos los PRs monolíticos o multitema.
- [ ] **Pull Request Atómico & Cierre Formal:** El PR se abre hacia `develop` vinculando la directiva de cierre (`Closes #ID`) con descripción clara.
- [ ] **Prohibición de Auto-Merge:** El PR permanece en estado `OPEN` hasta su revisión por pares por el equipo.
- [ ] **Limpieza Post-Merge & Sincronización:** Tras el merge oficial en `develop`, se eliminan las ramas efímeras y se sincroniza la rama personal `laura-zarate`.
- [ ] **Revisión Previa de Borradores:** Todo texto, comentario o actualización externa en GitHub se muestra previamente en el chat para aprobación del usuario.

---

### 📚 7. Documentación Técnica & Tablero Kanban
- [ ] **Plan Maestro de Pruebas (IEEE 829):** Documento formal de pruebas actualizado a la versión correspondiente reflejando las nuevas suites automatizadas y criterios de accesibilidad.
- [ ] **Página de Testing en la Wiki:** Actualización de `Testing.md` con la pirámide de pruebas del sistema, comandos de ejecución (DRF, Newman, Playwright) y lineamientos de accesibilidad.
- [ ] **Matriz de Trazabilidad:** Sincronización y correspondencia 1:1 entre Requisitos, Historias de Usuario, Casos de Prueba y Tickets en Kanban.
- [ ] **Tablero Kanban:** Tarjetas de tickets actualizadas en sus columnas correspondientes y asociadas al Milestone **SPRINT 4**.

---

> [!NOTE]
> Esta Definition of Done aplica a todas las tarjetas del Sprint 4 (**TK131 al TK242**) como estándar inquebrantable de calidad, robustez técnica y accesibilidad para el proyecto FCC_APP.

