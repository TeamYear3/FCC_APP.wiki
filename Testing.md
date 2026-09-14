# 🧪 Calidad, Verificación y Validación — FCC_APP

Bienvenido al **Hub Oficial de Calidad y Testing** de **FCC_APP** (*Full Check Car*), desarrollado por el equipo **TeamYear3** para la cátedra de *Verificación y Validación de Programas* (ISPC).

Esta página centraliza y articula todos los entregables de calidad del **Sprint 3 (Gestión Ágil del Testing)**, vinculando la planificación formal, la ejecución de pruebas sobre el stack real (**Angular + Django REST Framework + PostgreSQL**) y el seguimiento ágil en el tablero Kanban.

---

## 📂 Documentación y Entregables Oficiales

A continuación se presentan los accesos directos a los documentos formales de la entrega:

### 1. 📄 Plan Maestro de Pruebas de Software (IEEE 829)
Documento formal elaborado bajo los estándares **IEEE 829** e **ISO/IEC/IEEE 29119**. Contiene los 12 apartados normativos: alcance funcional, enfoque de pruebas, criterios de aceptación, matriz de responsabilidades RACI, gestión de riesgos y glosario técnico de 55 términos.
* 🔗 **[Abrir Documento Plan de Pruebas (.docx)](https://github.com/TeamYear3/FCC_APP/raw/develop/testing/Plan_de_Pruebas_de_Software_FCC_APP.docx)** *(o enlace a Google Docs)*

---

### 2. 📊 Planilla de Casos de Prueba (25 Casos en 5 Módulos)
Matriz completa de ejecución estructurada según la plantilla oficial de la cátedra. Incluye un **Dashboard ejecutivo con KPIs** y 5 pestañas detalladas (5 casos por módulo) con precondiciones, pasos, datos de prueba y resultado (`PASS`), con hipervínculos a cada captura.
* 🔗 **[Abrir Planilla de Casos de Prueba (.xlsx)](https://github.com/TeamYear3/FCC_APP/raw/develop/testing/Planilla_Casos_de_Prueba_FCC_APP.xlsx)** *(o enlace a Google Sheets)*

---

### 3. 🐞 Reporte Oficial de Defectos (3 Bugs del Sprint 3)
Informe técnico de las 3 incidencias detectadas, asignadas y resueltas durante el ciclo de testing en el tablero Kanban, siguiendo la plantilla oficial de reporte de bugs del ISPC.
* 🔗 **[Abrir Reporte de Defectos (.docx)](https://github.com/TeamYear3/FCC_APP/raw/develop/testing/REPORTE_DE_BUGS_FCC_APP.docx)** *(o enlace a Google Docs)*

---

### 4. 🖼️ Banco de Evidencias de Ejecución (28 Capturas Reales)
Carpeta con las 28 capturas de pantalla tomadas directamente sobre el entorno en ejecución (frontend Angular, API en Postman, consola de pruebas unitarias y validaciones de base de datos).
* 🔗 **[Explorar Carpeta de Evidencias](https://github.com/TeamYear3/FCC_APP/tree/develop/testing/evidencias)** *(o enlace a carpeta de Google Drive)*

---

### 5. 📋 Gestión Ágil en GitHub Projects (Tablero Kanban)
Seguimiento ágil del testing integrando la columna **`Testing (QA)`** y el hito **Milestone Sprint 3**.
* 🔗 **[Ver Tablero Kanban de GitHub](https://github.com/orgs/TeamYear3/projects/1)**

---

## 🔗 Matriz de Trazabilidad (Historias de Usuario ↔ Casos de Prueba)

Para garantizar la cobertura total de los requerimientos, cada caso de prueba se encuentra vinculado con su Historia de Usuario (HU) y sus criterios de aceptación:

| Historia de Usuario (HU) | Criterio de Aceptación Validado | Casos de Prueba (TC) | Módulo del Sistema | Estado |
|---|---|---|---|:---:|
| **HU-01: Visualización Pública** | Carga de banner, catálogo de servicios y acceso a login. | `TEST-G-001` | Módulo 1: Invitado | **PASS** |
| **HU-02: Control de Acceso y Rutas** | Redirección 403 y bloqueo 401 a peticiones anónimas a la API. | `TEST-G-002`, `TEST-G-004` | Módulo 1: Invitado | **PASS** |
| **HU-03: Autenticación Local JWT** | Login emite par access/refresh; logout revoca en blacklist. | `TEST-L-001`, `TEST-L-003`, `TEST-L-005` | Módulo 2: Auth | **PASS** |
| **HU-04: Google Sign-In** | Autenticación social federada con emisión de token JWT. | `TEST-L-002` | Módulo 2: Auth | **PASS** |
| **HU-05: Control de Roles (RBAC)** | `RoleGuard` restringe vistas de administración a clientes. | `TEST-L-004` | Módulo 2: Auth | **PASS** |
| **HU-06: Gestión de Clientes** | Validación fiscal de DNI/CUIT y unicidad en PostgreSQL. | `TEST-D-001`, `TEST-D-004`, `TEST-DB-003`, `TEST-DB-004` | Módulo 3 y 4 | **PASS** |
| **HU-07: Gestión de Vehículos** | Formato de patente Mercosur/Tradicional y borrado lógico. | `TEST-D-002`, `TEST-D-005`, `TEST-DB-001` | Módulo 3 y 4 | **PASS** |
| **HU-08: Gestión de Órdenes y Turnos** | Máquina de estados de OT, presupuestos y control de sobrecupo. | `TEST-G-005`, `TEST-D-003`, `TEST-DB-002`, `TEST-P-001`, `TEST-P-005` | Módulo 1, 3, 4 y 5 | **PASS** |
| **HU-09: Portal Cliente** | Consulta de estado con patente y aprobación digital. | `TEST-G-003`, `TEST-P-004` | Módulo 1 y 5 | **PASS** |
| **HU-10: Inspección Fotográfica** | Carga de fotos de daños y diagnóstico adjuntas a la orden. | `TEST-P-002` | Módulo 5: Taller | **PASS** |
| **HU-11: Facturación Fiscal** | Emisión de comprobantes fiscales con CAE mock de ARCA. | `TEST-P-003` | Módulo 5: Taller | **PASS** |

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
