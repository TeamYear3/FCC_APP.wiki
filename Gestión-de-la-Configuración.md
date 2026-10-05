# Plan de Gestión de la Configuración — FCC_APP

**Proyecto:** FCC_APP — Sistema de Gestión Comercial y Operativa para Talleres Mecánicos  
**Repositorio:** [https://github.com/TeamYear3/FCC_APP](https://github.com/TeamYear3/FCC_APP)  
**Equipo:** Karina Quinteros, Cristian Vargas, Laura Zarate  
**Fecha:** Agosto 2026

---

## 1. Criterio de Versionado

El equipo adopta el estándar de **Versionado Semántico 2.0.0 (SemVer)** con la estructura `MAJOR.MINOR.PATCH` (por ejemplo, `v1.0.0`), adaptándose al ciclo de sprints del proyecto:

| Componente | Cuándo se incrementa | Ejemplo en el proyecto |
|---|---|---|
| **MAJOR** (`X.0.0`) | Cambios que rompen la compatibilidad hacia atrás. En el contexto académico, `v1.0.0` representará la entrega final del sistema completo. | `v1.0.0` — Defensa oral ante la cátedra |
| **MINOR** (`0.Y.0`) | Incorporación de nuevas funcionalidades completas y estables. Cada incremento corresponde a la finalización de un Sprint. | `v0.1.0` — Sprint 1, `v0.2.0` — Sprint 2 |
| **PATCH** (`0.0.Z`) | Corrección de errores menores, refactorizaciones de código o actualizaciones de documentación. | `v0.2.1` — Bugfix post-Sprint 2 |

---

## 2. Componentes del Producto (Elementos de Configuración)

Los artefactos que entran bajo control de la gestión de la configuración se organizan en el repositorio bajo la siguiente estructura:

| Componente | Ubicación | Descripción |
|---|---|---|
| **Código Backend** | `/backend` | API REST en Django + Django REST Framework, configuraciones del servidor, requerimientos segregados (`/backend/requirements/base.txt`, `development.txt`, `production.txt`). |
| **Código Frontend** | `/frontend` | Interfaz de usuario en Angular (módulos, componentes, servicios) con soporte de Tailwind CSS. |
| **Infraestructura** | `/docker-compose.yml`, `.env.example` | Orquestación de servicios (Django, Angular, PostgreSQL, MongoDB, Redis) y plantilla de variables de entorno. |
| **Documentación** | `/README.md`, `/CHANGELOG.md`, `/docs/` | Guía de inicio, registro de cambios y documentación técnica del proyecto. |
| **Automatización** | `/.agents` (fuera del repo) | Scripts y configuraciones del entorno de desarrollo (`kanban_helper.py` para sincronización con el tablero de GitHub y Google Sheets). |

---

## 3. Criterio de Línea Base (Baseline)

Una **Línea Base** representa un estado estable y formalmente revisado del software que sirve como punto de referencia para el desarrollo posterior. En este proyecto se establecen dos tipos:

### 3.1 Línea Base de Integración (Continua)

Se establece cada vez que una Pull Request de un desarrollador se aprueba y se fusiona en la rama `develop`. Para que esta línea base quede fijada:

- La suite completa de pruebas unitarias debe estar en verde.
- La funcionalidad debe cumplir con la Definition of Done (DoD) del equipo.

### 3.2 Línea Base de Release (Hito de Sprint)

Se establece formalmente al finalizar cada Sprint. Representa una versión completamente funcional, probada y validada del sistema. El momento de "congelación" ocurre cuando:

1. La rama `develop` se fusiona hacia `main` mediante un Pull Request de Release.
2. Se aplica una **etiqueta (tag)** en Git con el número de versión (por ejemplo, `v0.1.0-sprint1`).
3. Se registran los cambios en el archivo `CHANGELOG.md`.

---

## 4. Estrategia de Ramas (Git Flow Híbrido con Pull Requests Atómicos)

Para responder a la **restricción técnica de GitHub** (que no permite abrir más de un PR activo simultáneo hacia la misma rama base desde una misma rama de origen) y garantizar la **revisión atómica y didáctica requerida por la cátedra**, el equipo utiliza un modelo híbrido:

```
main ─────────────────────────────────────────────────────────── (producción, releases oficiales)
  │
  └── develop ────────────────────────────────────────────────── (integración continua del equipo)
        │       ▲                                ▲
        │       │ (PR atómico TK144)             │ (PR atómico TK148)
        │   ┌───┴────────────────────────────┐ ┌─┴──────────────────────────────┐
        │   │ feature/tk144-claims-jwt       │ │ feature/tk148-distribucion-perf│ (efímeras: se eliminan
        │   └───▲────────────────────────────┘ └───▲────────────────────────────┘  tras merge a develop)
        │       │                                  │
        └── cristian-vargas ───────────────────────┴──────────── (rama personal persistente de trabajo)
```

| Rama | Propósito | Tipo y Ciclo de Vida | Protección |
|---|---|---|---|
| `main` | Código estable para releases oficiales de cada Sprint. | Persistente. | Protegida contra commits directos. Solo recibe merges desde `develop`. |
| `develop` | Consolidación e integración continua de todo el equipo. | Persistente. | Protegida. Solo recibe cambios mediante Pull Requests aprobados. |
| `cristian-vargas`, `karina-quinteros`, `laura-zarate` | Ramas personales de desarrollo continuo y progreso diario. | Persistente por desarrollador. | Sin protección; cada desarrollador gestiona su rama de trabajo. |
| `feature/tk<ID>-<slug>` o `fix/tk<ID>-<slug>` | Aislamiento puntual de tickets individuales para apertura de PRs atómicos. | **Efímera / Temporal**: se crea para el PR y **se elimina obligatoriamente tras el merge exitoso**. | Protegida por compuerta de revisión (requiere aprobación). |

### 4.1 Justificación Técnica y Académica

1. **Restricción de GitHub:** GitHub imposibilita abrir múltiples PRs concurrentes desde una misma rama personal hacia `develop`. La única vía técnica que permite enviar varios tickets a revisión simultánea es originar cada PR desde una rama temporal independiente.
2. **Atomicidad y Trazabilidad Académica:** La cátedra evalúa la secuencia de trabajo y el cumplimiento de criterios de aceptación ticket por ticket. Agrupar múltiples tickets en una sola PR monolítica impide calificar el progreso individual y mezcla dominios de código no relacionados.
3. **Prevención de Bloqueos en Cadena:** Si un ticket presenta observaciones durante la revisión, el aislamiento atómico permite mergear los demás tickets aprobados sin demorar todo el sprint.

### 4.2 Ciclo de Vida de una Rama Efímera
1. **Desarrollo:** El integrante avanza en su rama personal (`<nombre-apellido>`).
2. **Creación:** Al finalizar el ticket y pasar tests locales, se crea la rama temporal (`git checkout -b feature/tk<ID>-<slug>`).
3. **Publicación y PR:** Se sube la rama y se abre el Pull Request atómico apuntando a `develop` vinculando `Closes #ID`.
4. **Revisión por Pares:** Un compañero audita el código y las pruebas.
5. **Merge y Eliminación:** Una vez aprobado el PR y fusionado en `develop`, **se borra inmediatamente la rama temporal** en GitHub y en el repositorio local.
6. **Sincronización:** Cada desarrollador actualiza su rama personal con `develop` (`git fetch origin && git merge origin/develop`).

---

## 5. Convenciones del Equipo

### 5.1 Mensajes de Commit (Conventional Commits)

El formato obligatorio es:

```
<tipo>(<alcance>): <descripción breve>
```

**Tipos permitidos:**

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(backend): desarrollar endpoint para creación de turnos` |
| `fix` | Corrección de errores | `fix(frontend): corregir validación en el formulario de login` |
| `chore` | Mantenimiento o configuración | `chore(infra): configurar docker-compose para PostgreSQL` |
| `docs` | Documentación | `docs: actualizar README con variables de entorno` |
| `refactor` | Cambios sin modificar comportamiento | `refactor(frontend): optimizar componentes de navegación` |
| `test` | Pruebas unitarias | `test(backend): agregar test para validación de patente única` |

### 5.2 Nomenclatura de Ramas

- **Ramas personales persistentes:** `nombre-apellido` (ej. `cristian-vargas`, `karina-quinteros`, `laura-zarate`).
- **Ramas temporales para Pull Requests atómicos:**
  - Nuevas funcionalidades: `feature/tk<ID>-<descripcion-corta>` (ej. `feature/tk153-integracion-ot-turno`).
  - Corrección de bugs: `fix/tk<ID>-<descripcion-corta>` (ej. `fix/tk187-fechas-locales-facturacion`).
  - Refactorizaciones o infraestructura: `refactor/tk<ID>-<descripcion-corta>` o `chore/tk<ID>-<descripcion-corta>`.
- **Ramas principales:** `main` y `develop`.

### 5.3 Proceso de Pull Request y Revisión de Código

1. **Principio de Atomicidad:** Todo Pull Request debe corresponder a un único ticket del Kanban (o un conjunto indivisible de máximo 2 tickets con co-dependencia técnica directa). Quedan prohibidos los PRs monolíticos multitema.
2. **Pruebas locales y compilación limpia:** Antes de emitir el PR, verificar que la suite de pruebas del backend pase al 100% y que `ng build` en frontend compile sin errores.
3. **Creación de la PR:** Emitir el PR desde la rama temporal atómica hacia `develop`, vinculando la directiva de cierre (`Closes #ID`) y redactando el cuerpo en primera persona sin viñetas.
4. **Revisión por pares:** Al menos otro integrante debe auditar y aprobar el PR. El autor no puede auto-aprobarse.
5. **Cero Aprobación Prematura:** Si existen conflictos de merge o fallas en tests, se marca "Request Changes". La aprobación (`APPROVE`) se otorga únicamente con el código limpio y listo para mergear.
6. **Eliminación post-merge:** Tras la fusión exitosa en `develop`, se debe ejecutar la eliminación de la rama temporal remota y local.


---

## 6. Roles y Responsabilidades

| Integrante | Rol | Responsabilidades |
|---|---|---|
| **Karina Quinteros** | Líder de Configuración (DevOps) | Administrar el repositorio central, resolver conflictos complejos de integración en `develop` y `main`, gestionar variables de entorno comunes, crear etiquetas de release al cierre de cada Sprint y mantener la orquestación con Docker Compose. |
| **Laura Zarate** | Product Manager (PM) & Scrum Master | Administrar el Product Backlog, validar criterios de aceptación en las Pull Requests, verificar la trazabilidad de requisitos hacia historias de usuario y actualizar el estado de los ítems en el Kanban y Product Backlog. |
| **Cristian Vargas** | QA Lead / Fullstack Developer | Redactar y mantener el Plan de Pruebas, implementar pruebas unitarias y de integración en backend, certificar criterios de aceptación en Pull Requests y asegurar que la suite de tests pase al 100%. |
