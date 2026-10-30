# 🧪 Calidad, Verificación y Validación — FCC_APP

Bienvenido al **Hub Oficial de Calidad y Testing** de **FCC_APP** (*Full Check Car*), desarrollado por el equipo **TeamYear3** para la cátedra de **Verificación y Validación de Programas** (ISPC).

Esta página centraliza y articula todos los entregables de calidad del **Sprint 3 (Gestión Ágil del Testing)** y **Sprint 4 (Automatización y Accesibilidad)**, vinculando la planificación formal bajo el estándar **IEEE 829**, la ejecución de pruebas sobre el stack real (**Angular + Django REST Framework + PostgreSQL + MongoDB**) y el seguimiento ágil en el tablero Kanban de GitHub Projects.

---

## 📂 Documentación y Entregables Oficiales

A continuación, se presentan los accesos directos a los documentos formales de la entrega.

### 1. 📄 Plan Maestro de Pruebas de Software (IEEE 829 / ISO 29119)

Documento formal elaborado bajo los estándares **IEEE 829** e **ISO/IEC/IEEE 29119**. Contiene los apartados normativos: alcance funcional, enfoque de pruebas, criterios de aceptación, matriz de responsabilidades RACI, cronograma de pruebas, gestión de riesgos con mitigaciones, gestión de defectos y catálogo completo de casos de prueba atómicos.

- 🔗 **[Abrir Documento Plan de Pruebas (.docx en Google Drive)](https://docs.google.com/document/d/1nkOR1U7kPirp7F6qVnUBY3eSS-FwRILIlkm6FWIlEfQ/edit?tab=t.0)**
- 📁 **[Ruta en repositorio](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/PLAN_DE_PRUEBAS_DE_SOFTWARE.md)** 

---

### 2. 📊 Planilla de Casos de Prueba (Sprint 4 y Correcciones Sprint 3)

Matriz completa de ejecución estructurada según la plantilla oficial de la cátedra. Incluye dashboard ejecutivo con KPIs, casos atómicos corregidos (con resolución de atomicidad en `TEST-CRUD-003-A..D` y datos reproducibles en `TEST-DB-001`), nuevo **Módulo 6 de Accesibilidad (WCAG 2.2 AA)**, registro histórico de fallas iniciales y las cuatro columnas de automatización: tipo de testing, capa de pirámide, automatizable e ID en repositorio.

- 🔗 **[Abrir Planilla de Casos de Prueba (.xlsx en Google Drive)](https://docs.google.com/spreadsheets/d/1G1sieunqL3PWvMLJGpKuVqlDWKt7nbDPNPHlztjlB_g/edit?gid=1516008392#gid=1516008392)**
- 🔗 **[Evidencias de Casos de Prueba y Capturas](https://drive.google.com/drive/folders/1_pmL-S4rYMZL6he16oHeD-hjoYk3IXKQ?usp=drive_link)**

---

### 3. 🐛 Registro Maestro de Defectos (83 Bugs del Tablero Kanban)

Catálogo consolidado de **83 bugs gestionados y resueltos** en el tablero Kanban a lo largo de los sprints.

- 📁 **Ruta en repositorio:** [Registro de Bugs](https://github.com/TeamYear3/FCC_APP/wiki/Registro-Maestro-de-Defectos)
- 🔗 **[Ver Tablero Kanban de GitHub Projects](https://github.com/orgs/TeamYear3/projects/2)**

---

## 🏛️ Estrategia de Calidad: Pirámide de Automatización (Sprint 4)

La estrategia del equipo respeta la estructura de la pirámide de pruebas para maximizar la velocidad y confiabilidad.

```text
             ┌────────────────────────┐
             │       UI / E2E         │  ← 3 flujos críticos en navegador real
             │  (Playwright con POM)  │    (Auth, CRUD Clientes/Vehículos, Taller/Turnos)
             ├────────────────────────┤
             │    API (Caja Negra)    │  ← Contratos HTTP, códigos de estado y tiempos
             │   (Postman + Newman)   │    (Colección CRUD encadenada con variables)
             ├────────────────────────┤
             │   Backend Integración  │  ← Modelos, Serializers, Vistas y permisos RBAC
             │ (DRF APITestCase + BD) │    (Base PostgreSQL temporal, patrón AAA)
             └────────────────────────┘
```

### Resumen de Suites Implementadas

| Capa de Pirámide | Herramienta | Archivos / Colecciones | Requisito Sprint 4 | Cobertura / Estado |
|---|---|---|:---:|---|
| **1. Unitaria / Integración BE** | Django TestCase / DRF `APITestCase` + Coverage | `backend/<app>/tests.py` | Mín. 12 tests | **27 tests** (100 % pasando, cobertura superior al 86 %) |
| **2. API Caja Negra** | Postman v2.1 + Newman CLI | `tests/api/fcc_api_collection.json` | Mín. 1 colección | **Colección completa**, con pruebas positivas y negativas (400, 401) |
| **3. UI / E2E** | Playwright Test + Page Object Model (POM) | `frontend/e2e/tests/*.spec.ts` | Mín. 3 flujos | **10 specs** (Auth parametrizado, CRUD y flujo de taller) |
| **4. Accesibilidad** | axe-core + Lighthouse + NVDA | `e2e/tests/accessibility.spec.ts` | WCAG 2.2 AA | **0 violaciones graves**, Lighthouse > 90 y NVDA auditado |

---
---

## 📑 Informes Técnicos y Auditorías de Calidad (Evidencias de Sprint 4)

Todos los resultados de las suites y auditorías de calidad se encuentran archivados y documentados en el repositorio:

| Área de Calidad | Informe / Artefacto Técnico | Herramienta | Resultado / Métrica Clave | Enlace al Archivo |
|---|---|:---:|:---:|:---:|
| **Accesibilidad Automatizada** | Informe WCAG 2.2 AA (`ACC-01`) | `axe-core` + Playwright | **0 violaciones graves / críticas** (5/5 suites pasando) | [Ver Informe](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/reporte_accesibilidad_wcag.md) |
| **Accesibilidad Visual** | Evidencias Lighthouse (`ACC-02`) | Google Lighthouse | 4 vistas clave auditadas con capturas de pantalla | [Ver Informe](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/evidencias_accesibilidad/reporte_lighthouse_accesibilidad.md) |
| **Accesibilidad Perceptual** | Auditoría con Lector de Pantalla | Lector NVDA | Validación de flujos de teclado y foco en modales | [Ver Auditoría](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/auditoria_lector_pantalla_nvda.md) |
| **Diseño y Responsive** | Reporte de Contraste y Responsive | WCAG Contrast Checker | Ratios de contraste ajustados a >4.5:1 | [Ver Reporte](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/reporte_contraste_responsive.md) |
| **Evidencias Forenses E2E** | Registro Forense de Regresiones (`AUT-E2E-07`) | Playwright Test | Captura (`.png`), Video (`.webm`) y Traza (`.zip`) | [Ver Informe Forense](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/evidencias_e2e/reporte_evidencias_e2e.md) |
| **Cobertura de Backend** | Reporte de Cobertura Django | `Coverage.py` + `pytest` | **86%+ de cobertura** en modelos, serializadores y RBAC | [Ver Cobertura](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/reporte_cobertura_backend.md) |
| **Rendimiento y BD** | Línea Base de Rendimiento y Queries | Django Silk + Profiler | Eliminación de consultas N+1 e índices optimizados | [Ver Línea Base](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/LINEA_BASE_RENDIMIENTO.md) |

> [!NOTE]
> Las capturas visuales, videos de ejecución continua de pruebas y trazas interactivas de Playwright se encuentran preservadas en los directorios [`docs/evidencias_accesibilidad/`](https://github.com/TeamYear3/FCC_APP/tree/develop/docs/evidencias_accesibilidad) y [`docs/evidencias_e2e/`](https://github.com/TeamYear3/FCC_APP/tree/develop/docs/evidencias_e2e).





***

# 🚀 Cómo Ejecutar las Pruebas Localmente

Para garantizar la reproducibilidad desatendida del proceso de Verificación y Validación de **FCC_APP**, la suite de pruebas automatizadas multicapa se ejecuta localmente mediante los siguientes procedimientos:

---

### 📋 Prerrequisitos de Entorno y Variables

Antes de iniciar la ejecución de las suites, verificar que las siguientes herramientas se encuentren instaladas y configuradas:

| Herramienta | Versión Mínima | Propósito |
| :--- | :---: | :--- |
| **Python** | `3.12.x` / `3.13.x` | Intérprete para backend Django y runner de tests |
| **Node.js & npm** | `22.x LTS` / `npm 10.x+` | Compilación de Angular, Playwright Test y Newman |
| **PostgreSQL** | `16.x` | Motor de base de datos relacional transaccional |
| **Newman CLI** | `6.x+` (`npm i -g newman newman-reporter-htmlextra`) | Runner de pruebas de API en línea de comandos |

> **Variables de Entorno:** Asegurar la existencia de las variables locales copiando la plantilla base:
> ```bash
> # En Windows PowerShell:
> Copy-Item .env.example .env
> Copy-Item .env.example backend\.env
> ```

---

### 1. Capa Unitaria y de Integración Backend (DRF + PostgreSQL + Coverage)

Pruebas ejecutadas sobre la base de datos de test PostgreSQL dedicada (`test_fcc_app`), con rollback atómico y aislamiento hermético:

```bash
# 1. Posicionarse en la carpeta del backend
cd backend

# 2. Activar el entorno virtual de Python
# En Windows:
.venv\Scripts\activate
# En Linux / macOS:
# source .venv/bin/activate

# 3. Ejecutar la suite completa de 346 métodos de prueba
python manage.py test --settings=config.settings.test --verbosity=2

# 4. Medir cobertura de código con coverage.py (umbral mínimo exigido: 80%)
coverage run --source='.' manage.py test --settings=config.settings.test
coverage report -m

# 5. Generar reporte visual navegable en HTML (opcional)
coverage html
```

*Los resultados de cobertura se exportan al directorio `backend/htmlcov/index.html`.*

---

### 2. Capa de API de Caja Negra (Postman v2.1 + Newman CLI)

Verificación de contratos HTTP, cabeceras, tiempos de respuesta (< 1000 ms) y flujo CRUD encadenado (Clientes y Órdenes) con propagación dinámica de variables:

> **Precondición:** El servidor de backend debe estar ejecutándose en `http://127.0.0.1:8000`.

```bash
# Desde la raíz del repositorio:
newman run tests/api/fcc_api_collection.json \
  -e tests/api/entorno.local.json \
  -r cli,htmlextra,junit \
  --reporter-htmlextra-export tests/api/reports/report_newman.html \
  --reporter-junit-export tests/api/reports/report_newman.xml
```

* **Reporte HTML interactivo:** [`tests/api/reports/report_newman.html`](file:///c:/Users/lauza/Desktop/PROYECTOS/FCC_APP/tests/api/reports/report_newman.html)  
* **Reporte XML para JUnit / CI:** [`tests/api/reports/report_newman.xml`](file:///c:/Users/lauza/Desktop/PROYECTOS/FCC_APP/tests/api/reports/report_newman.xml)  

---

### 3. Capa E2E y de Interfaz (Playwright Test + Page Object Model)

Pruebas de interfaz en navegador Chromium real aplicando las 6 reglas de POM y cero esperas ciegas (`waitForTimeout`):

```bash
# 1. Posicionarse en la carpeta frontend
cd frontend

# 2. Instalar navegadores de Playwright (solo la primera vez)
npx playwright install chromium

# 3. Ejecutar todos los flujos E2E de la suite
npx playwright test

# 4. Ejecutar flujos críticos específicos
npx playwright test e2e/tests/login-flow.spec.ts
npx playwright test e2e/tests/clientes-crud-flow.spec.ts
npx playwright test e2e/tests/keyboard-navigation.spec.ts

# 5. Visualizar reporte interactivo de Playwright
npx playwright show-report
```

*Las evidencias de fallo intencional (captura `.png`, video `.webm` y trace `.zip`) se archivan en `docs/evidencias_e2e/`.*

---

### 4. Capa de Accesibilidad Web (WCAG 2.2 Nivel AA)

Auditoría automatizada y asistida en todas las pantallas principales:

```bash
cd frontend

# 1. Ejecutar auditoría automatizada con axe-core
npm run test:a11y

# 2. Ejecutar validación de árbol accesible y anunciado
npx playwright test e2e/tests/screen-reader-flow.spec.ts
```

* **Auditoría Lighthouse:** Los reportes HTML y JSON por vista se encuentran archivados en [`docs/evidencias_accesibilidad/`](file:///c:/Users/lauza/Desktop/PROYECTOS/FCC_APP/docs/evidencias_accesibilidad).  
* **Auditoría NVDA:** El registro de sesión manual y locuciones audibles se encuentra documentado en [`docs/auditoria_lector_pantalla_nvda.md`](file:///c:/Users/lauza/Desktop/PROYECTOS/FCC_APP/docs/auditoria_lector_pantalla_nvda.md).  

---

### 5. Control de Cambios y Fechas de Evidencias (Sprint 4)

| Fecha | Hito / Procedimiento | Justificación Técnica de Trazabilidad |
| :---: | :--- | :--- |
| **16/10/2026** | **Cierre Formal Sprint 4** | Ejecución inicial y congelamiento de casos de prueba manuales de los Módulos 1 al 6 en la planilla de cálculo del proyecto. |
| **23/10/2026** | **Certificación de Evidencias API y E2E** | Desbloqueo de `.gitignore` para archivar los reportes oficiales generados por Newman (`report_newman.html` y `.xml`) y exportación del arnés visual de Playwright. |
| **24/10/2026** | **Auditoría Lighthouse y Estabilización** | Ejecución de auditorías Lighthouse en 4 vistas críticas (score 100/100 en accesibilidad), resolución de hallazgos en grilla de clientes y formalización de citas normativas WCAG 2.2 AA. |

> [!NOTE]
> Las evidencias registradas con posterioridad a la fecha de corte formal (16 de octubre) corresponden estrictamente a la **etapa de estabilización técnica, certificación de artefactos desatendidos y resolución de observaciones del Sprint 4**, manteniendo la coherencia entre el repositorio Git y la documentación viva de calidad.

---


# ♿ Informe de Accesibilidad (WCAG 2.2 — Nivel AA)

La evaluación de accesibilidad combinó escaneo automatizado mediante **axe-core** y **Google Lighthouse**, junto con una lista de verificación manual.

### Resultados de la auditoría

- **Puntaje Lighthouse:** ≥ 90/100 en todas las pantallas principales: Login, Clientes, Vehículos, Turnos y Taller.
- **Violaciones críticas o serias:** 0 violaciones remanentes tras la aplicación de correcciones.

### Bugs de Accesibilidad Reportados y Resueltos

| Bug | Ticket | Descripción | Solución aplicada |
|---|---|---|---|
| BUG-298 | TK237 / ACC-BUG-01 | Contraste de color insuficiente en textos secundarios y badges de estado. | Ajuste de tokens de color para alcanzar una relación de contraste superior a 4.5:1. |
| BUG-299 | TK238 / ACC-BUG-02 | Errores de validación sin asociación mediante `aria-describedby` ni anuncio mediante `aria-live`. | Incorporación de atributos accesibles para asociar y anunciar los errores. |
| BUG-300 | TK239 / ACC-BUG-03 | El título de página (`<title>`) no se actualizaba al navegar entre rutas de la SPA. | Implementación de `TitleStrategy` dinámico. |

### Documentación complementaria

- Reporte completo de Accesibilidad WCAG 2.2 AA.
- Auditoría con lector de pantalla NVDA.
- Checklist manual de accesibilidad.

---

## 🔗 Matriz de Trazabilidad Extendida (Sprint 4)

La siguiente matriz vincula las historias de usuario con sus criterios de aceptación, casos de prueba, automatizaciones, resultados y defectos asociados.

| Historia de Usuario | Criterio de Aceptación Validado | Casos de Prueba (TC) | Test Automatizado en Repo (archivo::nombre) | Resultado Última Ejecución | Defecto / Bug Asociado del Kanban |
|---|---|---|---|---|---|
| **HU-01: Registro de Usuarios** | Creación de cuenta cliente (201), validación de contraseñas y unicidad de email. | `TEST-REG-001`, `TEST-REG-002` | `backend/usuarios/tests.py::TC-AUTH-01`<br>`e2e/tests/auth.spec.ts::Registro` | PASS ✅ | N/A |
| **HU-02: Autenticación Local JWT** | Emisión de par access/refresh (200), bloqueo ante contraseña inválida (401) y blacklist en logout. | `TEST-LOG-001`, `TEST-LOG-003`, `TEST-LOG-005` | `backend/usuarios/tests.py::TC-AUTH-02`<br>`backend/usuarios/tests.py::TC-AUTH-03`<br>`backend/usuarios/tests.py::TC-AUTH-04` | PASS ✅ | BUG-198 (TK138), BUG-192 (TK131), BUG-193 (TK132) |
| **HU-03: Google Sign-In** | Login social con validación de `id_token` e ingreso seguro a la SPA. | `TEST-LOG-002` | `e2e/tests/auth.spec.ts::GoogleOAuth` | PASS ✅ | BUG-196 (TK135), BUG-197 (TK136) |
| **HU-04: Control de Roles (RBAC)** | `RoleGuard` redirige a clientes que intentan ingresar a `/admin` (403). | `TEST-LOG-004` | `backend/usuarios/tests.py::TC-AUTH-06`<br>`e2e/tests/auth.spec.ts::AuthGuard` | PASS ✅ | BUG-220 (TK197) |
| **HU-05: Cierre de Sesión Seguro** | Invalida y registra el refresh token en Blacklist para impedir su reutilización. | `TEST-LOG-005` | `backend/usuarios/tests.py::TC-AUTH-04` | PASS ✅ | BUG-194 (TK133), BUG-195 (TK134) |
| **HU-06: Gestión de Clientes** | Alta con sanitización de CUIT (201), edición reactiva e integridad referencial `models.PROTECT`. | `TEST-CRUD-001`, `TEST-CRUD-004`, `TEST-BD-003`, `TEST-CRUD-014` | `backend/clientes/tests.py::ClientesTests`<br>`e2e/tests/crud-clientes.spec.ts::TEST-CRUD-001`<br>`frontend/src/app/features/clientes/clientes.component.spec.ts::TEST-CRUD-014` | PASS ✅ | BUG-01 (TK114), BUG-216 (TK181), BUG-204 (TK149), BUG-415 (TK243) |
| **HU-07: Gestión de Vehículos** | Patente Mercosur/tradicional, kilometraje no decreciente y borrado lógico (*soft-delete*). | `TEST-CRUD-002`, `TEST-CRUD-005`, `TEST-BD-001` | `backend/vehiculos/tests.py::VehiculosTests`<br>`tests/api/fcc_api_collection.json::POST Vehiculo Invalido` | PASS ✅ | BUG-217 (TK161), BUG-218 (TK162), BUG-219 (TK182) |
| **HU-08: Gestión de Órdenes y Kanban** | Máquina de estados atómica, recálculo de IVA en presupuestos, persistencia y WebSockets. | `TEST-CRUD-003-A..D`, `TEST-BD-002`, `TEST-BD-005`, `TEST-CRUD-015` | `backend/ordenes/tests.py::test_transicion_estados_valida`<br>`backend/ordenes/tests.py::test_calculo_presupuesto_con_items`<br>`frontend/src/app/features/ordenes/orden-estado-modal/orden-estado-modal.component.spec.ts::TEST-CRUD-015` | PASS ✅ | BUG-02 (TK115), BUG-232 (TK199), BUG-226 (TK160), BUG-227 (TK183), BUG-417 (TK244) |
| **HU-09: Portal Cliente y Aprobación** | Visualización de avance y aprobación digital de presupuesto, cambiando la OT a APROBADO. | `TEST-PRO-004` | `e2e/tests/flujo-taller.spec.ts::AprobacionCliente` | PASS ✅ | BUG-222 (TK152), BUG-221 (TK151) |
| **HU-10: Inspección Fotográfica** | Carga de fotografías de averías vinculadas a Cloudinary y al expediente de OT. | `TEST-PRO-002` | `backend/diagnosticos/tests.py`<br>`backend/ordenes/tests.py` | PASS ✅ | BUG-231 (TK198), BUG-170 (TK123) |
| **HU-11: Facturación Fiscal ARCA** | Facturación con CAE mock determinista (`74321890123456`), discriminación de IVA y PDF. | `TEST-PRO-003` | `backend/facturacion/tests.py::test_emitir_factura_con_cae_mock`<br>`tests/api/fcc_api_collection.json::POST Factura` | PASS ✅ | BUG-241 (TK190), BUG-242 (TK191), BUG-243 (TK200), BUG-238 (TK156) |
| **HU-12: Agendamiento de Turnos** | Reserva en calendario, restricción de domingos/inhábiles y control de sobrecupo en boxes. | `TEST-PRO-001`, `TEST-PRO-005` | `backend/turnos/tests.py::test_rechazo_turno_sobrecupo`<br>`e2e/tests/flujo-taller.spec.ts::AgendamientoTurnos` | PASS ✅ | BUG-03 (TK116), BUG-234 (TK153), BUG-237 (TK196) |
| **RNF-01: Accesibilidad Web (WCAG 2.2 AA)** | Navegación por teclado, contraste > 4.5:1, etiquetas y alertas en formularios y títulos dinámicos. | `TEST-ACC-001` a `TEST-ACC-005` | `e2e/tests/accessibility.spec.ts`<br>`e2e/tests/keyboard-navigation.spec.ts` | PASS ✅ | BUG-298 (ACC-BUG-01 / TK237), BUG-299 (ACC-BUG-02 / TK238), BUG-300 (ACC-BUG-03 / TK239) |
| **RNF-02: Infraestructura y Despliegue (Docker Compose)** | Despliegue desatendido en un solo comando (`docker compose up --build -d`), espera activa de salud en PostgreSQL (`pg_isready`) y auto-migración del backend. | `TEST-NF-016` | `docker-compose.yml::postgres_healthcheck`<br>`backend/Dockerfile::auto_migrate` | PASS ✅ | BUG-418 (TK245) |


---

## 👥 Equipo de Calidad y Matriz RACI

### Responsabilidades del equipo

- **Cristian Vargas — QA Lead & Fullstack Developer:** diseño de casos de prueba backend, pruebas de API de caja negra y suite automatizada DRF.
- **Laura Zárate — Product Manager & Scrum Master:** aprobación de criterios de aceptación, pruebas funcionales de UX/UI, presupuesto y matriz de accesibilidad.
- **Karina Quinteros — DevOps Lead & Tester:** configuración de entornos Docker, verificación de integridad en PostgreSQL y pruebas de turnos.

---

**Proyecto:** FCC_APP (*Full Check Car*)  
**Equipo:** TeamYear3  
**Institución:** ISPC  
**Cátedra:** Verificación y Validación de Programas (VyV)  
**Sprints:** Sprint 3 — Gestión Ágil del Testing / Sprint 4 — Automatización y Accesibilidad

---

### Poster ABP [Poster ABP](https://drive.google.com/file/d/1DJInOk003zMP-c_w_8puHA1Dhl327vCu/view?usp=drive_link)

***

### Proyecto ABP [Proyecto ABP](https://drive.google.com/file/d/15QPxUI59AOeUzqtRZXfLb1pP5wL0s3H7/view?usp=drive_link)

*** 

### Demo de FccApp [DemoFccApp](https://drive.google.com/file/d/14NgKVmIRlp1QoWYtyLZ62FtRIE_JzEYb/view)
