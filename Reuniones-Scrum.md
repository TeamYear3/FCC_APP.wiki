# 📅 Reuniones Scrum

Registro de las reuniones y ceremonias realizadas durante los sprints del proyecto.


## Sprint 0: Kick-off y Planificación Inicial (22/05 a 24/05)

### Sprint Planning
*   **Fecha:** 19/05/2026
*   **Participantes:** Quinteros Karina, Aerosa Ignacio, Zarate Laura. (Se deja constancia de la participacion de Carolina Caucino solo en la materia Gestion de Proyecto).
*   **Temas tratados:**
    *   Definición del negocio: Sistema Integral para la Gestión de Talleres Mecánicos (FCC App).
    *   Selección del stack tecnológico (Django backend, Angular frontend, PostgreSQL y MongoDB).
    *   Creación del Product Backlog inicial y priorización de requerimientos con la metodología MoSCoW en Google Sheets.
    *   Definición preliminar de criterios de calidad (Definition of Done).
*   **Decisiones:**
    *   Adoptar la metodología Scrum.
    *   Asignar la configuración del backend base y modelos de datos a Ignacio Aerosa.
    *   Asignar el maquetado del frontend y las vistas de navegación a Laura Zarate y Karina Quinteros.
    *   Realizar el seguimiento del día a día de forma asíncrona mediante el grupo de WhatsApp.

### Sprint Review
*   **Fecha:** 28/05/2026
*   **Participantes:** Quinteros Karina, Aerosa Ignacio, Zarate Laura.
*   **Resultado:** Propuesta del plan de proyecto, alcance inicial, matriz de riesgos y plan de comunicaciones presentados y aprobados con éxito para la defensa de la EA2.
*   **Observaciones:** Se requiere empezar la codificación de la infraestructura base (Docker) inmediatamente al iniciar el Sprint 1.

### Retrospectiva
*   **Fecha:** 30/05/2026
*   **Participantes:** Quinteros Karina, Aerosa Ignacio, Zarate Laura.
*   **¿Qué funcionó bien?:** Excelente sintonía en la definición del alcance y el diseño conceptual de la arquitectura de datos.
*   **¿Qué mejorar?:** Coordinar de forma más ágil las llamadas semanales; la comunicación mediante WhatsApp ayudó a suplir la falta de reuniones presenciales.

---

## Sprint 1: Infraestructura y Legajos Base (02/06 a 12/06)

### Sprint Planning
*   **Fecha:** 01/06/2026
*   **Participantes:** Quinteros Karina, Aerosa Ignacio, Zarate Laura.
*   **Temas tratados:**
    *   Establecimiento del entorno local mediante Docker Compose.
    *   Implementación de Google OAuth2 y SimpleJWT para la seguridad.
    *   Desarrollo de los ABM/legajos de Clientes y Vehículos en backend y frontend.
    *   Configuración del motor de salida SMTP (Mailtrap) para correos automáticos al ingresar una Orden de Trabajo.
*   **Decisiones:**
    *   Unificar las historias US-18, US-15, US-16, US-01, US-23, US-02, US-24 y US-04 en el alcance de este sprint (total de 39 Story Points).
    *   Karina Q. se enfoca en Docker, autenticación y endpoints REST. Laura Z. e Ignacio. asumen las vistas Angular de Clientes y Vehículos.

### Daily Scrum (WhatsApp)
*   **Fecha:** Seguimiento diario asíncrono (01/06/2026 al 14/06/2026).
*   **Participantes:** Quinteros Karina, Aerosa Igancio, Zarate Laura.
*   **Resumen de Avances:**
    *   *Semana 1:* Sincronización y despliegue del docker-compose. Se inicializó Django y la base de datos PostgreSQL. Se estructuró la app Angular y las rutas principales.
    *   *Semana 2:* Se integró Google OAuth2 y se finalizaron los endpoints de clientes/vehículos. Se implementó la validación estricta de DNI/CUIT (inmutables en edición) y de patentes argentinas. Se probó con éxito el envío de emails automáticos de bienvenida.
*   **Impedimentos:** Dificultad inicial para configurar el venv en Windows dentro del contenedor; se solucionó trabajando de forma híbrida (base de datos en Docker y servidor en entorno virtual local). Ignacio informó al equipo que por exceso de tareas en su trabajo formal no podía realizar aportes de código en este sprint.

### Sprint Review
*   **Fecha:** 14/06/2026
*   **Participantes:** Quinteros Karina, Aerosa Igancio, Zarate Laura.
*   **Resultado:** MVP base del sistema 100% funcional. Despliegue con Docker correcto, login social activo, alta de clientes/vehículos operando e integración SMTP verificada.
*   **Observaciones:** Se aprueba el incremento del producto y se marca como aprobado por la cátedra para la EA3.

### Retrospectiva
*   **Fecha:** 14/06/2026
*   **Participantes:** Quinteros Karina, Aerosa Igancio, Zarate Laura.
*   **¿Qué funcionó bien?:** Cumplimiento total del alcance a pesar de contar con 3 miembros activos. El uso de commits progresivos y pruebas unitarias automáticas previno fallos.
*   **¿Qué mejorar?:** Documentar las decisiones técnicas en la wiki a medida que ocurren para no acumular deuda documental.

---

## Sprint 2: Operaciones, Presupuestos, Turnos y Facturación (Junio - Agosto 2026)
### Sprint Planning
*   **Fecha:** 15/06/2026
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian  (se incorpora al equipo de desarrollo en este sprint), Aerosa Ignacio (comunica que por situaciones laborales no estaba teniendo tiempo para dedicarle al desarrollo y decide rendir libre las materias).
*   **Temas tratados:**
    *   Reorganización del equipo ante la incorporación de Cristian Vargas.
    *   Diseño del modelo de presupuestos (mano de obra y repuestos) y cálculo automático de totales.
    *   Lógica y máquina de estados de las OTs con signals y notificaciones WebSocket en tiempo real.
    *   Agenda de turnos para clientes utilizando FullCalendar en Angular con validación de sobre-cupo.
    *   Integración fiscal con el WebService oficial de ARCA para facturación electrónica.
*   **Decisiones:**
    *   **Modificación del Flujo de Trabajo del Administrador:** Se decide optimizar y reestructurar el flujo operativo desde el perfil administrador para mejorar la carga de legajos y asignaciones de OTs.
    *   **Cierre de Tareas de todos los Perfiles:** Se acuerda de manera unánime realizar y completar todas las tareas pendientes correspondientes a los perfiles de Técnico y de Cliente durante este sprint, con el fin de consolidar el MVP funcional.
    *   **Reserva del Sprint 3 para Estabilización:** Se decide dejar el Sprint 3 libre de nuevos requerimientos funcionales planificados, destinándolo exclusivamente a tareas de debugging, testing intensivo, resolución de deuda técnica y creación de nuevos tickets correctivos que surjan de las pruebas.
    *   *Adelanto de Historias:* Adelantar las historias US-21 (kilometraje avanzado) y US-22 (calendario de turnos) para acelerar la madurez de la UI.
    *   *Asignación de TODOs:* Cristian Vargas y los compañeros asignados se encargarán de finalizar las tareas en TODO del Kanban (Facturación ARCA, flujos visuales y recuperación de contraseñas) antes del cierre del sprint.

### Daily Scrum (WhatsApp)
*   **Fecha:** Seguimiento diario asíncrono y alineación técnica los sábados.
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian.
*   **Resumen de Avances:**
    *   *Fase 1 (Presupuestos y Turnos):* Cristian V. inició la configuración del WebService de ARCA. Laura Z. diseñó las pantallas de carga de presupuestos en Angular.
    *   *Fase 2 (Estados y Calendario):* Karina Q. desarrolló la máquina de estados en el backend y configuró signals WebSockets. Laura Z. integró el calendario FullCalendar y resolvió el bug de tipos en TypeScript. Karina Q. implementó el buscador transversal.
    *   *Fase 3 (Tareas en TODO):* Cristian V. y los compañeros asignados trabajan activamente en la facturación electrónica ARCA, el flujo visual del administrador y el flujo de recuperación de claves.


### Sprint Review
*   **Fecha:** 31/08/2026
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian, Full Check Car (Leonel - Cliente), Prof. Ramiro Ceballos, Prof. María Florencia García Zavia.
*   **Resultado:** **Evidencia 4 (Sprint 2) APROBADA**. Se cumplieron los 4 puntos del sprint y se superaron ampliamente los mínimos del proyecto: 45 endpoints API, 20 vistas navegables, 17 modelos de datos. Implementación exitosa del proceso de negocio complejo: *Orden de Trabajo con máquina de estados, ítems, historial y adjuntos*.
*   **Observaciones y Feedback Recibido:**
    *   **Feedback Docente (Prof. Ramiro Ceballos):** Aprobó la evidencia destacando el alto esfuerzo por persona. Señaló 2 tareas mandatorias para el Sprint 3: 1) Justificar documentalmente la persistencia de datos en MongoDB (actualmente en `docker-compose.yml` pero sin uso activo); 2) Retirar del control de versiones (`git`) los archivos de test/configuración con `SECRET_KEY`.
    *   **Feedback Docente (Prof. Florencia García Zavia):** Destacó el planteo en Figma alineado a los requerimientos funcionales. Recordó clarificar la diferencia técnica entre wireframes de baja fidelidad (estructurales, sin color) y los prototipos de alta fidelidad presentados.
    *   **Feedback Cliente (Full Check Car - Leonel):**
        *   **Perfil Mobile-First:** Confirmó que su operación en el taller es 100% mediante teléfono celular (no utiliza PC fija).
        *   **Reordenamiento del Dashboard:** Solicitó priorizar en la pantalla inicial las órdenes de trabajo en desarrollo y urgentes (según su complejidad) en sustitución del panel de facturación.
        *   **Datos de Vehículos:** Solicitó agregar los campos obligatorios `Número de Chasis` (crucial para pedir repuestos) y `Tipo de Combustible` (Nafta, Diésel, GNC).
        *   **Creación Rápida On-the-Fly:** Solicitó incluir botones directos para registrar *"Nuevo Cliente"* y *"Nuevo Vehículo"* dentro del flujo de la Orden de Trabajo.
        *   **Flexibilidad en Pagos:** Permitir cerrar órdenes como **"Cobradas"** e indicar el medio de pago (efectivo, transferencia, tarjeta) de forma independiente a la emisión obligatoria de factura fiscal AFIP.
        *   **Evidencias y Checklist:** Requirió soporte para subir **fotos como evidencia** a las órdenes y desarrollar un **checklist interactivo con autocompletado/sugerencias** para tareas frecuentes.

### Retrospectiva
*   **Fecha:** 31/08/2026
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian.
*   **¿Qué funcionó bien?:** Excelente capacidad de adaptación y trabajo en equipo para alcanzar un MVP muy robusto (45 endpoints, 20 vistas). Validación directa y muy positiva con el cliente en la demo en vivo.
*   **¿Qué mejorar?:** Reforzar las prácticas de seguridad y sanitización de repositorios (no subir credenciales a Git). Mantener la documentación técnica de arquitectura (MongoDB y Figma) al día y priorizar el diseño responsivo *Mobile-First* en cada componente frontend.


## Sprint 3: Estabilización, Refactor y Mejoras de Usabilidad Móvil (Septiembre 2026)

### Sprint Planning
*   **Fecha:** 01/09/2026
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian.
*   **Temas tratados:**
    *   Cumplimiento de correcciones mandatorias fijadas por la cátedra para la Evidencia 4 (Sanitización de Git y justificación NoSQL).
    *   Implementación de las mejoras de usabilidad móvil y requerimientos solicitados por el cliente (*Full Check Car*).
    *   Mantener la premisa de usar el Sprint 3 para testing intensivo, corrección de deuda técnica y estabilización general del MVP.
*   **Decisiones:**
    *   **Seguridad:** Purgar del control de versiones los archivos de test con `SECRET_KEY` y migrar todas las claves sensibles a variables de entorno (`.env`).
    *   **Persistencia MongoDB:** Definir la estrategia de persistencia NoSQL para registros no estructurados/auditoría e integrarla en la documentación.
    *   **Dashboard & Mobile-First:** Reestructurar el dashboard principal para destacar órdenes activas/urgentes y optimizar la responsividad móvil general.
    *   **Legajos & Flujo OT:** Agregar campos `Chasis` y `Combustible` en vehículos, habilitar botones de alta rápida de clientes/vehículos desde la OT, y flexibilizar el estado "Cobrado" independientemente de la facturación AFIP.
    *   **UX Avanzada:** Implementar sugerencias predictivas en el checklist de trabajos y subida de fotografías desde la cámara móvil.

### Daily Scrum (WhatsApp)
*   **Fecha:** Seguimiento diario asíncrono y alineación técnica los sábados.
*   **Participantes:** Quinteros Karina, Zarate Laura, Vargas Cristian.
*   **Resumen de Avances:** Fecha: Seguimiento diario asíncrono y alineación técnica los sábados.
Participantes: Quinteros Karina, Zarate Laura, Vargas Cristian.
Resumen de Avances:
    *   Fase 1 (Seguridad, Sanitización y Persistencia NoSQL): Laura Z. purgó del control de versiones los archivos de prueba con claves expuestas (SECRET_KEY) y migró todas las variables sensibles al archivo .env. Cristian V. estructuró la capa de persistencia NoSQL en MongoDB para la auditoría de eventos y lectura de datos técnicos no estructurados.
    *   Fase 2 (Usabilidad Móvil, Legajos y Admisión OT): Laura Z. optimizó la responsividad mobile del Dashboard principal y rediseñó el formulario de admisión de OTs (incorporando campos Chasis/Combustible y modales de alta rápida in-situ). Karina Q. ajustó la máquina de estados para flexibilizar la transición a "Cobrado" e integró sugerencias predictivas en la carga de diagnósticos.
    *   Fase 3 (Testing Intensivo y Corrección de Deuda Técnica): Karina Q. confeccionó el Plan de Pruebas y la planilla de Test Cases manuales para la Evidencia de V&V. Cristian V. refactorizó consultas ORM en Django para eliminar peticiones N+1 y normalizó los campos vacíos de chasis. Laura Z. implementó el componente FieldErrorComponent para la presentación estandarizada de errores de validación en formularios.


### Sprint Review
*   **Fecha:**  Septiembre 2026 (Fin de Sprint 3)
*   **Participantes:** Leonel (Cliente / Product Owner), Laura (Full Stack Dev / Scrum Master)
*   **Resultado:** Incremento de software del Sprint 3 demostrado y aprobado en sus funcionalidades principales de negocio (Admisión de vehículos, Órdenes de trabajo, Agenda de turnos y Registro de clientes), con una observación técnica registrada en la admisión de OTs para su corrección prioritaria.
Observaciones: Durante la prueba del sistema en dispositivo móvil (Android / Chrome), Leonel reportó que al escribir la falla del vehículo en el campo "Descripción del Problema / Falla Fielmente Reportada", el teclado no registraba los caracteres ingresados y el contador permanecía congelado en 0/2000 caracteres. Al no reconocer los 5 caracteres mínimos obligatorios, el formulario quedaba en estado inválido y bloqueaba la confirmación de la Orden de Trabajo. Se diagnosticó la causa raíz (buffering de composición de Angular Forms en teclados predictivos de dispositivos móviles) y se registró el ticket de corrección TK217 para su solución inmediata.

### Retrospectiva

*   **Fecha:** Septiembre 2026 (Fin de Sprint 3)
*   **Participantes:** Laura (Full Stack Dev / Scrum Master), Karina (QA Frontend / UX), Cristian (QA Backend / API)

*   **¿Que funcionó bien?:**
Cumplimiento al 100% del plan de desarrollo funcional del CRUD completo y la máquina de estados para la gestión de Órdenes de Trabajo.
Fluidez y agilidad en la comunicación asincrónica con el cliente a través del canal de WhatsApp.
Elaboración inicial y estructuración del Plan de Pruebas y la planilla de Test Cases manuales según los lineamientos de la materia.

*   **¿Que mejorar?:**
Validar previamente los formularios interactivos en viewports y teclados móviles reales (Gboard / Android) antes de las entregas al cliente para evitar bloqueos por buffering de composición.
Reforzar la estandarización del manejo de errores en frontend y backend para evitar exponer excepciones en código crudo o páginas HTML 500.
Transicionar de la ejecución de pruebas manuales hacia la automatización por capas (Backend DRF, API Newman y E2E Playwright) y la evaluación formal de accesibilidad (WCAG 2.2 AA) durante el Sprint 4.
---

## Sprint 4: Automatización de Pruebas, Accesibilidad WCAG 2.2 y Portal Cliente (Octubre 2026)

### Sprint Planning
*   **Fecha:** 01/10/2026
*   **Participantes:**  Quinteros Karina (Scrum Master), Vargas Cristian (Product Manager), Zarate Laura (Lead Developer).
*   **Temas tratados:**
    *   Corrección de la falla crítica reportada por el cliente en el Sprint Review (bloqueo de captura de caracteres en la descripción de OT desde teclados móviles - TK217).
    *   Transición del testing manual hacia la Automatización de Pruebas por capas (Backend DRF, API Postman/Newman y E2E Playwright con Page Object Model) según los requerimientos de la cátedra de V&V.
    *   Evaluación y adecuación formal de Accesibilidad Web Nivel AA bajo la norma WCAG 2.2 (axe-core y meta de puntaje ≥ 90 en Lighthouse).
    *   Desarrollo y despliegue del flujo completo del Portal Cliente (reserva online de turnos, consulta de historial de vehículos, aprobación/rechazo de presupuestos, descarga de comprobantes en PDF y notificaciones por correo).

*   **Decisiones:**
    *   Fix Móvil Prioritario (TK217): Desactivar el buffering de composición en Angular Forms ({ provide: COMPOSITION_BUFFER_MODE, useValue: false }) y añadir eventos (input) en el textarea de admisión de OT para garantizar la sincronización inmediata de caracteres en teclados predictivos móviles.
    *   Automatización Backend & API (AUT-BE-01 / AUT-API-01): Desarrollar una suite de 12+ pruebas de integración en Django REST Framework (APITestCase) bajo el patrón AAA sobre PostgreSQL de prueba (TK213), y exportar la colección Postman v2.1 para ejecución automatizada en consola vía Newman CLI (TK214).
    *   Automatización E2E Frontend (AUT-E2E-01): Implementar Playwright utilizando la arquitectura Page Object Model (POM) para automatizar en navegador real los 3 flujos críticos del sistema (Login parametrizado, Admisión de OTs y Reserva de turnos), incorporando atributos data-testid en los componentes de Angular (TK215).
    *   Accesibilidad Web (ACC-01): Erradicar violaciones de impacto Critical/Serious mediante axe-core, alcanzar un puntaje de 90 o superior en Lighthouse y garantizar el recorrido 100% por teclado, contraste 4.5:1, etiquetas ARIA y compatibilidad con lectores de pantalla (NVDA) (TK216).
    *   Portal Cliente & Facturación PDF (US-15 a US-22): Habilitar la solapa del cliente para la reserva online de citas, visualización de avance técnico con evidencias fotográficas, aprobación multicanal de presupuestos, descarga de comprobantes oficiales en PDF y notificaciones por email SMTP (TK201 a TK212).

### Daily Scrum (WhatsApp)
*   **Fecha:**  Seguimiento diario asíncrono y alineación técnica los sábados.
*   **Participantes:**  Quinteros Karina, Zarate Laura, Vargas Cristian.
*   **Resumen de Avances:** (En curso)

...

