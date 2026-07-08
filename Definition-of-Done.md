# ✅ Definition of Done (DoD)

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

## 📄 Documento Completo

📄 [Ver Definition of Done Completa](https://docs.google.com/document/d/1NvzoTB8oe3wHfHJv03IEtbP_mNx4PglP8H0I8YvvtPk/edit?tab=t.0)


---

# Sprint 1 


## 📌 Milestone: Sprint 1 — Infraestructura, Autenticación y Legajos Base

## 📋 Descripción General
Este primer hito tiene como propósito establecer las bases técnicas estables y la arquitectura central del ecosistema de **FCC App**. El esfuerzo está concentrado en desplegar el entorno de desarrollo local automatizado, implementar el sistema de seguridad y control de accesos, y construir los módulos base de datos requeridos para la gestión operativa del taller mecánico (Clientes, Vehículos y Órdenes de Trabajo).

Al finalizar este hito, el sistema dejará de ser una maqueta estática para convertirse en una plataforma dinámica, con persistencia de datos firme y capacidad de comunicación vía email con los usuarios.



## 🎯 Objetivos Clave (Sprint Goals)
1. **Dockerización Completa:** Permitir que cualquier integrante del equipo levante el backend, frontend y las bases de datos en su máquina local con un único comando (`docker compose up`).
2. **Autenticación Centralizada:** Integrar el inicio de sesión seguro mediante Google OAuth, gestionando sesiones seguras en el backend a través de tokens JWT.
3. **Control de Accesos:** Implementar la lógica de permisos basada en roles (`Administrador`, `Técnico`, `Cliente`) tanto en los endpoints de la API como en la navegación del frontend.
4. **Módulo de Legajos Base:** Desarrollar los ciclos de alta y modificación para Clientes y Vehículos, aplicando reglas de validación locales (DNI, CUIT y formatos de patentes de Argentina).
5. **Ciclo Inicial de Órdenes:** Permitir el ingreso de órdenes de trabajo en la base de datos y disparar notificaciones automatizadas por correo electrónico al cliente (vía SMTP).



## 🗺️ Alcance del Desarrollo (Historias de Usuario Incluidas)

El hito agrupa un total de **39 Story Points** distribuidos estratégicamente en las siguientes funcionalidades:

*   **US-18: Entorno con Docker (5 SP)** — Configuración de contenedores unificados para Django, Angular, PostgreSQL, MongoDB y Redis.
*   **US-15: Iniciar sesión con Google (5 SP)** — Flujo de Login/Logout seguro con persistencia JWT.
*   **US-16: Control de acceso por roles (5 SP)** — Restricciones de backend (HTTP 403) y protección de rutas en el frontend mediante *Guards*.
*   **US-01: Registro de Clientes (5 SP)** — Formulario de alta y persistencia con validación estricta de campos únicos (DNI/CUIT).
*   **US-23: Modificar datos de Clientes (3 SP)** — Edición de datos de contacto bloqueando la alteración de identificadores únicos.
*   **US-02: Registro de Vehículos (5 SP)** — Alta de rodados asociados a un cliente, validando expresiones regulares de patentes locales y captura de kilometraje.
*   **US-24: Modificar datos de Vehículos (3 SP)** — Actualización del legajo del coche, inhabilitando cambios sobre la patente.
*   **US-04: Crear Orden de Trabajo y Notificar (8 SP)** — Apertura de órdenes vinculadas y configuración del motor de salida SMTP para alertas automáticas por email.

---

## ⚙️ Criterios de Calidad (DoD - Definition of Done)
Para considerar que una tarea o Issue dentro de este hito está oficialmente **Terminada (Done)**, debe cumplir con los siguientes requisitos:

*   [ ] El código compila localmente de forma limpia sin advertencias críticas.
*   [ ] Las migraciones de la base de datos se ejecutan correctamente dentro del entorno de Docker.
*   [ ] Se aplican las expresiones regulares y validaciones de negocio acordadas en los criterios de aceptación.
*   [ ] El código fue subido a una rama de funcionalidad y cuenta con un *Pull Request* aprobado por otro desarrollador (Code Review).
*   [ ] El endpoint o la interfaz fue testeada localmente simulando escenarios de error (datos duplicados, accesos no autorizados).

