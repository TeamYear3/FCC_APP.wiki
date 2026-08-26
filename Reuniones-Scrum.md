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

## Sprint 2: Operaciones, Presupuestos, Turnos y Facturación (Junio - Agosto 2026 - Sprint en Curso)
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
*   **Fecha:** (Pendiente al cierre del Sprint 2)
*   **Participantes:** (Pendiente)
*   **Resultado:** (Pendiente)
*   **Observaciones:** (Pendiente)

### Retrospectiva
*   **Fecha:** (Pendiente al cierre del Sprint 2)
*   **Participantes:** (Pendiente)
*   **¿Qué funcionó bien?:** (Pendiente)
*   **¿Qué mejorar?:** (Pendiente)

---

## Sprint 3: (Futuro Sprint - Pendiente de Planificación)

### Sprint Planning
*   **Fecha:** Pendiente
*   **Participantes:** Pendiente
*   **Temas tratados:** Pendiente
*   **Decisiones:** Pendiente

### Daily Scrum
*   **Fecha:** Pendiente
*   **Participantes:** Pendiente
*   **Resumen de Avances:** Pendiente

### Sprint Review
*   **Fecha:** Pendiente
*   **Participantes:** Pendiente
*   **Resultado:** Pendiente
*   **Observaciones:** Pendiente

### Retrospectiva
*   **Fecha:** Pendiente
*   **Participantes:** Pendiente
*   **¿Qué funcionó bien?:** Pendiente
*   **¿Qué mejorar?:** Pendiente

---

## Sprint 4: (Futuro Sprint - Pendiente de Planificación)

### Sprint Planning
...

---

## Sprint 5: (Futuro Sprint - Pendiente de Planificación)

### Sprint Planning
...
