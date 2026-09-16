# 🧪 Calidad, Verificación y Validación — FCC_APP

Bienvenido al **Hub Oficial de Calidad y Testing** de **FCC_APP** (*Full Check Car*), desarrollado por el equipo **TeamYear3** para la cátedra de *Verificación y Validación de Programas* (ISPC).

Esta página centraliza y articula todos los entregables de calidad del **Sprint 3 (Gestión Ágil del Testing)**, vinculando la planificación formal, la ejecución de pruebas sobre el stack real (**Angular + Django REST Framework + PostgreSQL**) y el seguimiento ágil en el tablero Kanban.

---

## 📂 Documentación y Entregables Oficiales

A continuación se presentan los accesos directos a los documentos formales de la entrega:

### 1. 📄 Plan Maestro de Pruebas de Software (IEEE 829)
Documento formal elaborado bajo los estándares **IEEE 829** e **ISO/IEC/IEEE 29119**. Contiene los 12 apartados normativos: alcance funcional, enfoque de pruebas, criterios de aceptación, matriz de responsabilidades RACI, gestión de riesgos y glosario técnico de 55 términos.
* 🔗 **[Abrir Documento Plan de Pruebas (.docx)](https://docs.google.com/document/d/1nkOR1U7kPirp7F6qVnUBY3eSS-FwRILIlkm6FWIlEfQ/edit?tab=t.0)** 
---

### 2. 📊 Planilla de Casos de Prueba (25 Casos en 5 Módulos)
Matriz completa de ejecución estructurada según la plantilla oficial de la cátedra. Incluye un **Dashboard ejecutivo con KPIs** y 5 pestañas detalladas (5 casos por módulo) con precondiciones, pasos, datos de prueba y resultado (`PASS`), con hipervínculos a cada captura.
* 🔗 **[Abrir Planilla de Casos de Prueba (.xlsx)](https://docs.google.com/spreadsheets/d/1G1sieunqL3PWvMLJGpKuVqlDWKt7nbDPNPHlztjlB_g/edit?gid=1516008392#gid=1516008392)** 

---

### 3. 🐞 Reporte Oficial de Defectos (3 Bugs del Sprint 3)
Informe técnico de las 3 incidencias detectadas, asignadas y resueltas durante el ciclo de testing en el tablero Kanban, siguiendo la plantilla oficial de reporte de bugs del ISPC.
* 🔗 **[Abrir Reporte de Defectos (.docx)](https://docs.google.com/document/d/1xhB8Jn7Rx_geiwOX-h1DWB2V69qoJbzDvezRl3XlD3Q/edit?tab=t.0)** 

---

### 4. 🖼️ Banco de Evidencias de Ejecución (28 Capturas Reales)
Registro de capturas de pantalla tomadas directamente sobre el entorno en ejecución (frontend Angular, API en Postman, consola de pruebas unitarias y comprobaciones en base de datos). Las evidencias se encuentran articuladas e hipervinculadas directamente por fila dentro de la planilla oficial de pruebas:
* 🔗 **[Consultar Evidencias en la Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1G1sieunqL3PWvMLJGpKuVqlDWKt7nbDPNPHlztjlB_g/edit?gid=1516008392#gid=1516008392)** *(o enlace a carpeta de Google Drive)*

---

### 5. 📋 Gestión Ágil en GitHub Projects (Tablero Kanban)
Seguimiento ágil del testing integrando la columna **`Testing (QA)`** y el hito **Milestone Sprint 3**.
* 🔗 **[Ver Tablero Kanban de GitHub](https://github.com/orgs/TeamYear3/projects/2)**

---

## 🔗 Matriz de Trazabilidad (Historias de Usuario ↔ Casos de Prueba)
Para garantizar la cobertura total de los requerimientos, cada caso de prueba se encuentra vinculado con su Historia de Usuario (HU) y sus criterios de aceptación:
| Historia de Usuario (HU) | Criterio de Aceptación Validado | Casos de Prueba (TC) | Módulo del Sistema | Estado |
|---|---|---|---|:---:|
| **HU-01: Registro de Usuarios** | Creación de cuenta cliente (201), validación de contraseñas desiguales, rechazo de email duplicado (400), formato de email y recuperación de password. | `TEST-REG-001`, `TEST-REG-002`, `TEST-REG-003`, `TEST-REG-004`, `TEST-REG-005` | Módulo 1: Ingreso y Registro | **PASS** |
| **HU-02: Autenticación Local JWT** | Login emite par access/refresh (200), rechazo con mensaje genérico ante password errónea (401) y logout seguro. | `TEST-LOG-001`, `TEST-LOG-003` | Módulo 2: Login y Auth | **PASS** |
| **HU-03: Google Sign-In** | Autenticación social federada con validación de id_token e inicio de sesión en la SPA. | `TEST-LOG-002` | Módulo 2: Login y Auth | **PASS** |
| **HU-04: Control de Roles (RBAC)** | `RoleGuard` intercepta intentos de acceso de clientes a rutas de `/admin` y redirige a denegación (403). | `TEST-LOG-004` | Módulo 2: Login y Auth | **PASS** |
| **HU-05: Cierre de Sesión Seguro** | Invalidación y guardado del refresh token en Blacklist impidiendo reutilización de sesiones viejas. | `TEST-LOG-005` | Módulo 2: Login y Auth | **PASS** |
| **HU-06: Gestión de Clientes** | Alta con validación fiscal de DNI/CUIT (201), edición reactiva sin recarga, unicidad en BD y protección `models.PROTECT`. | `TEST-CRUD-001`, `TEST-CRUD-004`, `TEST-BD-003`, `TEST-BD-004` | Módulo 3 y 4 | **PASS** |
| **HU-07: Gestión de Vehículos** | Validación de patente Mercosur/Tradicional, serialización de tipos en DRF y borrado lógico (*soft-delete* `activo=False`). | `TEST-CRUD-002`, `TEST-CRUD-005`, `TEST-BD-001` | Módulo 3 y 4 | **PASS** |
| **HU-08: Gestión de Órdenes y Kanban** | Máquina de estados de OT, cálculo de IVA en presupuestos, persistencia *Read-after-Write*, aislamiento transaccional y WebSockets. | `TEST-CRUD-003`, `TEST-BD-002`, `TEST-BD-005`, `TEST-PRO-001`, `TEST-PRO-005` | Módulo 3, 4 y 5 | **PASS** |
| **HU-09: Portal Cliente y Aprobación** | Acceso a cotización técnica y aprobación digital de presupuesto cambiando la OT a `APROBADO`. | `TEST-PRO-004` | Módulo 5: Funciones Propias | **PASS** |
| **HU-10: Inspección Fotográfica** | Carga de fotos de daños y diagnósticos vinculadas a la OT en Cloudinary y visualización en galería. | `TEST-PRO-002` | Módulo 5: Funciones Propias | **PASS** |
| **HU-11: Facturación Fiscal ARCA** | Emisión de factura legal A/B con asignación de CAE mock determinista (`74321890123456`) y generación de PDF. | `TEST-PRO-003` | Módulo 5: Funciones Propias | **PASS** |
---
## 🐛 Resumen de Defectos (Bugs) Gestionados en Sprint 3
| ID Bug | Título de la Incidencia | Módulo | Responsable | Estado en Kanban |
|:---:|---|---|---|:---:|
| **BUG-01** | Validación de CUIT con Guiones en Registro de Clientes | Backend (`clientes`) | **Cristian Vargas** | `Done` ✅ |
| **BUG-02** | Recálculo de Total en Presupuesto al Eliminar Ítem | Frontend (`ordenes`) | **Laura Zárate** | `Done` ✅ |
| **BUG-03** | Permitir Agendamiento de Turnos en Días Domingos | Backend / Frontend (`turnos`) | **Karina Quinteros** | `Done` ✅ |
---
## 👥 Equipo de Calidad y Matriz de Responsabilidades (RACI)
* **Cristian Vargas:** QA Lead & Fullstack Developer — Diseño de casos backend, pruebas de API y suite automatizada.
* **Laura Zárate:** Product Manager & Scrum Master — Aprobación de criterios de aceptación, pruebas de UX/UI y presupuestos.
* **Karina Quinteros:** DevOps Lead & Tester — Configuración de entornos Docker, verificación de integridad de base de datos y turnos.