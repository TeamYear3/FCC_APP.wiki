# Matriz de Trazabilidad de Requerimientos

La matriz de trazabilidad permite verificar la coherencia entre los requerimientos del sistema, las historias de usuario del Product Backlog y los casos de uso definidos para FCC App.

Este artefacto facilita el seguimiento de cada funcionalidad desde su definición hasta su implementación y validación.

---

## Objetivo

- Garantizar la cobertura de requerimientos.
- Validar la consistencia entre artefactos.
- Facilitar el seguimiento del desarrollo.
- Mejorar el control de cambios.

---

## Relación de Artefactos

La matriz relaciona:

- Casos de Uso.
- Historias de Usuario.
- Requerimientos Funcionales.
- Funcionalidades implementadas.

A partir del **Sprint 3 (Gestión Ágil del Testing)**, la matriz articula directamente cada Requerimiento e Historia de Usuario con sus **Casos de Prueba (Test Cases)** y criterios de aceptación, asegurando la trazabilidad bidireccional entre la definición funcional y la validación de software.

---

## Matriz de Trazabilidad: Requerimientos ↔ Casos de Prueba (Sprint 3)

| Historia de Usuario (HU) | Requerimiento Funcional / Criterio de Aceptación | Casos de Prueba (TC) | Módulo del Sistema | Estado |
|---|---|---|---|:---:|
| **HU-01: Visualización Pública** | Carga de banner, catálogo público de servicios del taller y acceso al login. | `TEST-G-001` | Módulo 1: Invitado | **PASS** |
| **HU-02: Control de Acceso y Rutas** | Redirección por `auth.guard` ante rutas protegidas y bloqueo 401 a peticiones anónimas en API. | `TEST-G-002`, `TEST-G-004` | Módulo 1: Invitado | **PASS** |
| **HU-03: Autenticación Local JWT** | Login con emisión de par access/refresh token; logout con revocación en tabla de blacklist. | `TEST-L-001`, `TEST-L-003`, `TEST-L-005` | Módulo 2: Auth / Login | **PASS** |
| **HU-04: Google Sign-In** | Autenticación social federada con validación de id_token y emisión de tokens JWT de la app. | `TEST-L-002` | Módulo 2: Auth / Login | **PASS** |
| **HU-05: Control de Roles (RBAC)** | `RoleGuard` y permisos DRF restringen vistas y endpoints administrativos a usuarios clientes (HTTP 403). | `TEST-L-004` | Módulo 2: Auth / Login | **PASS** |
| **HU-06: Gestión de Clientes** | Validación fiscal de DNI/CUIT (formato y unicidad en PostgreSQL); edición reactiva de legajos. | `TEST-D-001`, `TEST-D-004`, `TEST-DB-003`, `TEST-DB-004` | Módulo 3 y 4: CRUD / DB | **PASS** |
| **HU-07: Gestión de Vehículos** | Formato de patentes Mercosur/Tradicional, asignación a cliente, kilometraje no decreciente y soft-delete. | `TEST-D-002`, `TEST-D-005`, `TEST-DB-001` | Módulo 3 y 4: CRUD / DB | **PASS** |
| **HU-08: Gestión de Órdenes y Turnos** | Máquina de estados de la OT, cálculo de presupuestos, persistencia transaccional y agenda de turnos. | `TEST-G-005`, `TEST-D-003`, `TEST-DB-002`, `TEST-P-001`, `TEST-P-005` | Módulo 1, 3, 4 y 5 | **PASS** |
| **HU-09: Portal Cliente** | Consulta de estado de reparación con patente/token y flujo de aprobación digital de presupuesto. | `TEST-G-003`, `TEST-P-004` | Módulo 1 y 5: Portal / Taller | **PASS** |
| **HU-10: Inspección Fotográfica** | Carga y almacenamiento en la nube (Cloudinary) de fotos de daños y diagnóstico inicial del vehículo. | `TEST-P-002` | Módulo 5: Taller (Diagnóstico) | **PASS** |
| **HU-11: Facturación Fiscal** | Emisión y timbrado de comprobante fiscal electrónico con CAE mock de ARCA y descarga PDF. | `TEST-P-003` | Módulo 5: Taller (Facturación) | **PASS** |

---

## Documento Completo

📄 [Ver Matriz de Trazabilidad en Google Docs](https://docs.google.com/document/d/1V1vu0b8LJnnnrxleQXXUzWXjHTdcaft1NZYaK9hNAY8/edit?tab=t.0#heading=h.sq4b3trj678d)