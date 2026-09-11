# Testing y Calidad de Software

El proceso de aseguramiento de la calidad (QA) y pruebas de software en **FCC_APP** reúne la estrategia, planificación, ejecución y certificación de resultados obtenidos a lo largo del ciclo de vida del proyecto.

El marco metodológico adopta los lineamientos del estándar internacional **IEEE Std 829-2008** (*Master Test Plan*) y las directrices del **ISTQB**, articulados con las ceremonias de Scrum y los acuerdos de la **Definition of Done (DoD)** de los Sprints 2 y 3.

---

## 📄 Documento Maestro Formal

El plan completo, detallado y exhaustivo se encuentra versionado en el repositorio oficial:

👉 **[Ver Plan Maestro de Pruebas de Software (IEEE 829)](https://github.com/TeamYear3/FCC_APP/blob/develop/docs/PLAN_DE_PRUEBAS_DE_SOFTWARE.md)**  
*(Ruta local en repositorio: [`FCC_APP/docs/PLAN_DE_PRUEBAS_DE_SOFTWARE.md`](file:///c:/Users/av-cr/OneDrive/Escritorio/Integrador-fullstack/FCC_APP/docs/PLAN_DE_PRUEBAS_DE_SOFTWARE.md))*

---

## 👥 Roles y Responsabilidades en Testing

| Integrante | Rol en el Proyecto | Rol en Pruebas | Responsabilidad Principal |
|---|---|---|---|
| **Laura Zarate** | Product Manager (PM) & Scrum Master | Product Owner / QA Functional | Validación de criterios de aceptación de usuario, pruebas funcionales de la SPA (Angular) y priorización de defectos. |
| **Cristian Vargas** | Fullstack Developer | **QA Lead** / Líder de Pruebas | Diseño y redacción del Plan de Pruebas, implementación de suites automatizadas en Backend (Django/DRF) y certificación técnica. |
| **Karina Quinteros** | DevOps Lead | Tester de Infraestructura | Entornos de prueba en Docker, integridad de migraciones de base de datos y automatización de verificaciones pre-merge. |

---

## 🏛️ Pirámide y Estrategia de Testing

El proyecto adopta una estrategia con fuerte énfasis en la automatización en capas base:

```
                  ┌────────────────────────┐
                  │       E2E Manual       │  ← Validación visual y UX en browser
                  │     (5% Esfuerzo)      │
                  ├────────────────────────┤
                  │   Integración de API   │  ← DRF APITestCase, contratos JSON,
                  │     (25% Esfuerzo)     │    códigos HTTP, flujos de base de datos
                  ├────────────────────────┤
                  │   Pruebas Unitarias    │  ← Django TestCase (Modelos, Serializers)
                  │     (70% Esfuerzo)     │    + Angular Spec (Servicios y componentes)
                  └────────────────────────┘
```

1. **Pruebas Unitarias de Backend:** Ejecutadas con `python manage.py test`. Validan reglas de negocio, cálculos de presupuestos, validaciones de CUIT/DNI, patentes y restricciones de modelos.
2. **Pruebas Unitarias de Frontend:** Ejecutadas con `ng test`. Cubren servicios reactivos, componentes e interceptores en Angular.
3. **Pruebas de Integración (API REST):** Empleo de `APITestCase` y `APIClient` para validar endpoints, payloads JSON, estados HTTP y control de acceso basado en roles (RBAC: `ADMIN`, `TECNICO`, `CLIENTE`).
4. **Pruebas de Regresión Continua:** Ejecución obligatoria de la suite completa antes de fusionar cualquier Pull Request a `develop` o `main`.

---

## 📊 Cobertura por Módulos (Elementos de Prueba)

### Backend (Django 5.0.6 + DRF 3.15.2)
- **`usuarios`**: Autenticación JWT, Google OAuth2, logout con blacklist, roles y búsqueda transversal.
- **`clientes`**: ABM completo, unicidad estricta de CUIT/DNI, validación en serializers.
- **`vehiculos`**: Patentes tradicionales y Mercosur, validación de chasis (VIN), control de kilometraje no decreciente y borrado lógico (*soft-delete*).
- **`ordenes`**: Máquina de estados de la OT (`RECIBIDO` → `ENTREGADO`), cálculo reactivo de presupuestos (repuestos y mano de obra) y signals.
- **`facturacion`**: Emisión fiscal, liquidación de IVA, integración mock con web service de ARCA para CAE.
- **`turnos`**: Agenda interactiva, disponibilidad de mecánicos y prevención de sobrecupos.
- **`taller`**: Dashboard directivo, métricas de productividad y KPIs.
- **`diagnosticos`**: Gestión fotográfica en Cloudinary.
- **`infrastructure/email`**: Plantillas y despacho de notificaciones transaccionales.

### Frontend (Angular 19/20 + Tailwind CSS)
- 9 módulos funcionales (`admin`, `autenticacion`, `clientes`, `vehiculos`, `ordenes`, `portal-cliente`, `configuracion`, `acceso-denegado`, `facturacion`) con 26 suites de especificación (`*.spec.ts`).

---

## 🎯 Criterios de Aceptación (DoD de Pruebas)

- **100% de tests automatizados en verde:** Cero fallos tolerados en `manage.py test` y `ng test`.
- **Compilación limpia:** `ng build --configuration production` sin errores ni advertencias.
- **Cero credenciales sensibles:** Ningún token, secreto ni clave privada en el historial de commits.
- **Revisión por pares (Code Review):** Aprobación formal obligatoria en GitHub antes del merge a `develop`.