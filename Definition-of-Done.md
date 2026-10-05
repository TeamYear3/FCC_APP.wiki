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
