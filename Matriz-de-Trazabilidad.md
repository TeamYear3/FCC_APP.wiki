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
#  Matriz de Trazabilidad de Requerimientos — Sprint 4 (V&V)

La matriz de trazabilidad permite verificar de punta a punta la coherencia entre los **Casos de Uso (CU)**, las **Historias de Usuario (HU)** del Product Backlog, los **Casos de Prueba (TC)** de la planilla oficial, las **Suites de Pruebas Automatizadas** en el repositorio Git y los **Defectos (Bugs)** resueltos en el tablero Kanban.

Este artefacto constituye la evidencia formal de cobertura total de requerimientos funcionales y no funcionales para la entrega final del **Sprint 4**.

---

##  Objetivos de la Trazabilidad en Sprint 4

1. **Garantizar la Cobertura Total:** Vincular cada funcionalidad e Historia de Usuario (`US-01` a `US-24`) con sus pruebas de validación.
2. **Articular la Pirámide de Automatización:** Trazar la ejecución en las tres capas (Backend DRF, API Postman/Newman, Frontend E2E Playwright) y el eje transversal de Accesibilidad (WCAG 2.2 AA).
3. **Cierre de Defectos:** Certificar que cada anomalía detectada en el ciclo de pruebas (`FAIL`) cuenta con su corrección aplicada y verificación definitiva en verde (`PASS ✅`).

---

##  Matriz de Trazabilidad: Casos de Uso ↔ Backlog ↔ Validación Sprint 4

| Código y Caso de Uso | Historias de Usuario Asociadas (Backlog) | Caso de Prueba (Planilla QA) | Test Automatizado en Repo (archivo::método) | Resultado de Validación | Observación de Coherencia y Resolución |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **CU01: Autenticación y Control de Acceso (RBAC)** | • **US-15:** Login social con Google OAuth2.<br>• **US-16:** Control de acceso por roles (Admin, Técnico, Cliente).<br>• **US-17:** Recuperación de contraseña y bienvenida. | `TEST-LOG-001`<br>`TEST-LOG-002`<br>`TEST-LOG-004` | `backend/usuarios/tests.py::TC-AUTH-01..06`<br>`frontend/e2e/tests/auth.spec.ts::LoginExitoso` | **PASS ✅** | **Coincidencia Total.** Validación en backend de emisión de par JWT (`access`/`refresh`), revocación en blacklist y restricción de rutas en Angular mediante `RoleGuard`. |
| **CU02: Gestión de Legajos (Clientes y Vehículos)** | • **US-01:** Registro de cliente con DNI/CUIT.<br>• **US-02:** Alta de vehículo vinculado a cliente.<br>• **US-23 / US-24:** Modificación reactiva de legajos. | `TEST-CRUD-001`<br>`TEST-CRUD-002`<br>`TEST-BD-001` | `backend/clientes/tests.py::ClientesTests`<br>`frontend/e2e/tests/crud-clientes.spec.ts` | **PASS ✅** | **Coincidencia Total.** Validación de unicidad de CUIT en PostgreSQL, validación de patentes Mercosur/tradicionales y borrado lógico (*soft-delete*). |
| **CU03: Apertura y Gestión Operativa de OT** | • **US-04:** Creación de OT y notificación por email.<br>• **US-05:** Carga de presupuesto (mano de obra y repuestos).<br>• **US-06:** Transición de estados de reparación. | `TEST-CRUD-003`<br>`TEST-P-001`<br>`TEST-P-005` | `backend/ordenes/tests.py::OrdenesTests`<br>`frontend/e2e/tests/flujo-taller.spec.ts` | **PASS ✅** | **Coincidencia Total.** Máquina de estados íntegra (`ingresado` → `en_proceso` → `finalizado` → `entregado`), recálculo automático de subtotales y disparo de signals. |
| **CU04: Portal del Cliente y Seguimiento en Vivo** | • **US-09:** Consulta de avance en tiempo real.<br>• **US-10:** Aprobación/Rechazo digital de presupuestos.<br>• **US-11:** Descarga de comprobantes en PDF. | `TEST-G-003`<br>`TEST-P-004` | `frontend/e2e/tests/screen-reader-flow.spec.ts`<br>`frontend/src/app/core/services/websocket.service.ts` | **PASS ✅** | **Coincidencia Total.** Suscripción asíncrona a eventos vía WebSockets (Channels + Redis), autorización a distancia y descarga de PDFs dinámicos. |
| **CU05: Interoperabilidad Fiscal y Facturación** | • **US-12:** Emisión de facturas A, B o C con ARCA.<br>• **US-13:** Listado de comprobantes y estado fiscal. | `TEST-P-003`<br>`TEST-API-002` | `backend/facturacion/tests.py::ARCATests`<br>`tests/api/fcc_api_collection.json` | **PASS ✅** | **Coincidencia Total.** Comunicación con WebServices oficiales de ARCA en homologación, obtención de CAE, renderizado de código QR legal y persistencia de auditoría. |
| **CU06: Agenda Operativa y Reserva de Turnos** | • **US-22:** Asignación de turnos y notificación por email. | `TEST-G-005`<br>`TEST-P-005` | `backend/turnos/tests.py::TurnosTests`<br>`frontend/src/app/features/turnos/` | **PASS ✅** | **Coincidencia Total.** Validación de cupo diario (máx. 2 turnos/día), soporte de sobre-cupo forzado documentado y visualización interactiva con FullCalendar. |
| **CU07: Mantenimientos Programados y Telemetría** | • **US-21:** Registro de kilometraje y alertas preventivas. | `TEST-D-002`<br>`TEST-D-005` | `backend/vehiculos/tests.py::MantenimientoTests`<br>`TK211 (#271)` | **PASS ✅** | **Coincidencia Total.** Cálculo automatizado de `porcentaje_desgaste` según kilometraje acumulado y emisión de alertas visuales en el portal del cliente. |
| **CU08: Accesibilidad Web Universal (WCAG 2.2 AA)** | • **Requisito No Funcional de Calidad Transversal** | `TEST-ACC-001`<br>al<br>`TEST-ACC-008` | `frontend/e2e/tests/accessibility.spec.ts`<br>`frontend/e2e/tests/keyboard-navigation.spec.ts`<br>`frontend/e2e/tests/contrast-responsive.spec.ts` | **PASS ✅** | **Coincidencia Total.** 0 violaciones críticas con `axe-core`, puntaje Lighthouse ≥ 90/100, navegación 100% por teclado, foco visible `#FFCC00` y contraste superior a 4.5:1. |
| **CU09: Verificación de API Caja Negra (HTTP)** | • **Requisito de Contrato de Integración** | `TEST-API-001`<br>al<br>`TEST-API-005` | `tests/api/fcc_api_collection.json`<br>`tests/api/entorno.local.json` | **PASS ✅** | **Coincidencia Total.** Ejecución mediante Newman CLI validando contratos JSON, códigos de respuesta (200, 201), pruebas negativas (400, 401) y tiempos < 500 ms. |
| **CU10: Infraestructura, DevOps y Persistencia** | • **US-18:** Despliegue con Docker Compose.<br>• **US-19:** Auditoría y logs en MongoDB.<br>• **US-20:** Fotos de diagnóstico en la nube. | `TEST-G-001`<br>`TEST-DB-002` | `FccApp/docker-compose.yml`<br>`backend/diagnosticos/mongo_client.py` | **PASS ✅** | **Coincidencia Total.** Orquestación multi-servicio en un comando (`docker compose up`), persistencia NoSQL de trazas de auditoría y almacenamiento de imágenes. |

---

## Trazabilidad de Defectos (Bugs) Gestionados y Resueltos en Sprint 4

En el marco de la verificación y validación del Sprint 4, se auditó el ciclo de vida completo de las anomalías detectadas en la planilla de testing, garantizando su resolución mediante Pull Requests y su posterior verificación en verde:

| Código de Caso (QA) | Defecto Asociado (Kanban) | Severidad | Comportamiento Inicial (FAIL) | Corrección Aplicada y Justificación | Estado Final |
| :---: | :---: | :---: | :--- | :--- | :---: |
| `TEST-ACC-006` | **`BUG-298 (TK237)`**<br>*ACC-BUG-01* | Alta | Contraste insuficiente en textos secundarios (`#A0A0A0` sobre `#1E1E1E`, ratio 3.2:1) y badges de estado. | Reajuste de tokens de diseño superando el ratio de 4.5:1 (17.2:1 en textos, 14.1:1 en acentos). Cumple WCAG 1.4.3. | **PASS ✅** |
| `TEST-ACC-007` | **`BUG-299 (TK238)`**<br>*ACC-BUG-02* | Media | Errores de validación en inputs no asociados mediante `aria-describedby` ni anunciados a lectores de pantalla. | Vinculación explícita con `aria-describedby="error-id"` y contenedor de alerta con `role="alert"` / `aria-live="polite"`. Cumple WCAG 3.3.1 y 4.1.3. | **PASS ✅** |
| `TEST-ACC-008` | **`BUG-300 (TK239)`**<br>*ACC-BUG-03* | Media | El elemento `<title>` del navegador permanecía estático en "FCC APP" al navegar entre vistas de la SPA. | Implementación de `TitleStrategy` reactivo en `app.routes.ts` actualizando el título dinámicamente por pantalla. Cumple WCAG 2.4.2. | **PASS ✅** |
| `TEST-ACC-001` | **`BUG-213 (TK150)`** | Media | Repetición innecesaria del término "cliente" en la interfaz del directorio. | Depuración de plantillas y normalización semántica de tablas y tarjetas de navegación. | **PASS ✅** |
| `TEST-ACC-002` | **`BUG-223 (TK154)`** | Media | Fecha de ingreso de la OT no centralizada en la zona horaria de Argentina (`America/Argentina/Cordoba`). | Configuración de timezone en `settings.py` y serialización uniforme en formato ISO 8601. | **PASS ✅** |
| `TEST-ACC-003` | **`BUG-238 (TK156)`** | Media | Condición tributaria del cliente no editable antes de emitir la factura fiscal. | Habilitación de modificación previa de condición fiscal con recálculo dinámico del tipo de comprobante (A, B o C). | **PASS ✅** |
| `TEST-ACC-004` | **`BUG-256 (TK173)`** | Media | Falta de evaluación sistemática de optimizaciones secundarias de rendimiento. | Implementación de profiling con Django Silk y documentación de la línea base en `docs/EVALUACION_OPTIMIZACIONES_RENDIMIENTO.md`. | **PASS ✅** |
| `TEST-ACC-005` | **`BUG-263 (TK180)`** | Media | Ausencia de caché HTTP en catálogos de baja variación (marcas, modelos y tipos de servicios). | Configuración de capas de caché en memoria con Redis y cabeceras HTTP `Cache-Control`. | **PASS ✅** |

---

##  Cobertura Consolidada del Sistema

* **Total de Historias de Usuario Trazadas:** 24/24 (100% de cobertura).
* **Total de Casos de Prueba Ejecutados:** 105 casos en la planilla oficial (100% PASS, 0 FAIL).
* **Total de Defectos Resueltos y Verificados:** 80 bugs cerrados en el tablero Kanban de GitHub Projects.
* **Cobertura de Código en Backend:** > 86% en modelos, serializadores, vistas y lógica fiscal.

---

##  Enlaces y Documentación Oficial de Respaldo

*  [Planilla Oficial de Casos de Prueba (Google Sheets)](https://docs.google.com/spreadsheets/d/1G1sieunqL3PWvMLJGpKuVqlDWKt7nbDPNPHlztjlB_g/edit?gid=1516008392#gid=1516008392)
*  [Product Backlog Oficial (Google Sheets)](https://docs.google.com/spreadsheets/d/18bk6mBoyyrO_kGhaLSdjyv0_2jlCSm4rkookrUoueS8/edit?gid=1738449475#gid=1738449475)
*  [Hub de Calidad y Testing en la Wiki (Testing.md)](https://github.com/TeamYear3/FCC_APP/wiki/Testing)
* [Documento Maestro: Matriz de Trazabilidad en Google Docs](https://docs.google.com/document/d/1V1vu0b8LJnnnrxleQXXUzWXjHTdcaft1NZYaK9hNAY8/edit?tab=t.0#heading=h.sq4b3trj678d)
