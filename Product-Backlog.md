# 📋 Product Backlog

El Product Backlog representa la lista priorizada de funcionalidades, requerimientos y mejoras identificadas para el desarrollo de **FCC App**.

Este artefacto se mantiene actualizado durante todo el ciclo de vida del proyecto y constituye la principal fuente de trabajo para la planificación de los Sprints.

---

## 🎯 Objetivo

Organizar y priorizar las necesidades del producto para garantizar la entrega incremental de valor al cliente.

---

## Funcionalidades Principales

### 🚗 Gestión de Clientes y Vehículos
- Registro y administración de clientes.
- Registro y seguimiento de vehículos.
- Historial de intervenciones.

### 🔧 Gestión de Órdenes de Trabajo
- Creación de órdenes de trabajo.
- Actualización de estados.
- Presupuestos y aprobaciones.

### 👥 Portal del Cliente
- Consulta del estado del vehículo.
- Visualización de presupuestos.
- Historial de reparaciones.

### 🧾 Facturación Electrónica
- Integración con ARCA.
- Emisión de comprobantes.
- Gestión de facturas.

### 🔐 Seguridad y Acceso
- Autenticación OAuth.
- Gestión de roles y permisos.
- Control de acceso por perfil.

---

## Gestión del Backlog y Metodología Scrum

La priorización de historias de usuario se realiza mediante la metodología Scrum y técnicas de estimación colaborativa como Planning Poker.

El backlog es revisado y actualizado durante cada Sprint en función de las necesidades del proyecto y del feedback recibido por parte del cliente.

---

## 👥 Gobernanza y Rotación del Rol de Product Manager (PM)
En cumplimiento de los lineamientos ágiles del proyecto y la rotación obligatoria de roles por iteración, la conducción del Product Backlog fue asumida de forma rotativa en cada sprint:
| Sprint | Período / Hito | Product Manager (PM) | Scrum Master | Rango de Tickets Kanban | Alcance y Responsabilidad Principal |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Sprint 0 y 1** | Mayo – Junio 2026 | **Ignacio Areosa** *(PM inicial)* | Ignacio Areosa | Definición Inicial | Relevamiento del negocio de taller, definición del alcance preliminar, arquitectura base y Dockerización. |
| **Sprint 2** | Junio – Agosto 2026 | **Karina Quinteros** | Laura Zárate | `TK01` al `TK72` *(72 tickets)* | Priorización del núcleo funcional: autenticación JWT / Google OAuth2, legajos de Clientes y Vehículos, y máquina de estados base. |
| **Sprint 3** | Agosto – Septiembre 2026 | **Laura Zárate** | Cristian Vargas | `TK73` al `TK129` *(57 tickets)* | Módulo Administrador, órdenes de trabajo (OTs), presupuestos dinámicos, agenda de turnos con FullCalendar, facturación ARCA y WebSockets. |
| **Sprint 4** | Septiembre – Octubre 2026 | **Cristian Vargas** | Karina Quinteros | `TK131` al `TK242` *(112 tickets)* | Calidad y V&V: pirámide de automatización (Backend, Postman, Playwright), accesibilidad WCAG 2.2 AA (Lighthouse ≥ 90), performance y resolución de 80 defectos. |
---
## 🚀 Evolución y Cierre de Sprints (Sprint Backlogs)
### 🔹 Sprint 1 — Fundamentos y Legajos Base
- **Objetivo:** Configuración de entorno Dockerizado, seguridad con OAuth2/JWT y ABM inicial de clientes y vehículos.
- **Entregables:** MVP funcional, envío de emails de bienvenida con Mailtrap y modelos relacionales en PostgreSQL.
### 🔹 Sprint 2 — Núcleo Operativo (`TK01` a `TK72`)
- **Objetivo:** Construcción de endpoints principales de la API REST y vistas en Angular para administración de legajos.
- **Entregables:** 72 tickets completados. Creación y edición reactiva de clientes, registro de vehículos por patente argentina y control de permisos por roles (RBAC).
### 🔹 Sprint 3 — Operaciones, Facturación y Portal (`TK73` a `TK129`)
- **Objetivo:** Digitalización del flujo operativo del taller y comunicación en vivo con el cliente.
- **Entregables:** 57 tickets completados. Expediente de OTs, cálculo automatizado de presupuestos, integración fiscal con WebServices de ARCA (ex AFIP), galería de fotos de diagnóstico y canales WebSocket con Django Channels y Redis.
### 🔹 Sprint 4 — Calidad, Automatización y Accesibilidad (`TK131` a `TK242`)
- **Objetivo:** Verificación y Validación integral de software (V&V), automatización en tres capas, auditoría de accesibilidad web y estabilización.
- **Entregables:** 112 tickets completados:
  - **Testing Automatizado Backend:** 27 tests con DRF `APITestCase` y cobertura superior al 86%.
  - **Testing API Caja Negra:** Colección Postman v2.1 automatizada con Newman CLI (flujos positivos y negativos 400/401).
  - **Testing E2E Frontend:** 10 specs de Playwright aplicando Page Object Model (POM) en flujos de autenticación, legajos y taller.
  - **Accesibilidad Web (WCAG 2.2 Nivel AA):** Auditorías con `axe-core` (0 violaciones críticas) y Google Lighthouse con puntaje ≥ 90/100 en todas las vistas principales.
  - **Gestión y Cierre de Defectos:** Resolución y verificación en verde de 80 bugs en el tablero Kanban (destacando `ACC-BUG-01` de contraste, `ACC-BUG-02` de etiquetas ARIA y `ACC-BUG-03` de títulos dinámicos en Angular).
---
## 📊 Estado Final del Product Backlog
- **Total de Historias de Usuario (HU):** 24 planificadas (`US-01` a `US-24`).
- **Estado de Cumplimiento:** **100% Completadas** (24 cerradas en estado *Terminado / Completada*, 0 pendientes, 0 descartadas).
- **Total de Tickets Técnicos en Kanban:** **242 tareas completadas** en la columna `Done`.
---
## Documento Completo
📄 [Ver Product Backlog en Google Sheets](https://docs.google.com/spreadsheets/d/18bk6mBoyyrO_kGhaLSdjyv0_2jlCSm4rkookrUoueS8/edit?gid=1738449475#gid=1738449475)
