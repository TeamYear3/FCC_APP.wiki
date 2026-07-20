# 3. Arquitectura del Sistema y Estructura de Carpetas

Para garantizar la escalabilidad, la mantenibilidad y el cumplimiento de los estándares exigidos por la cátedra, se ha diseñado una estructura de directorios basada en estándares profesionales de la industria. El sistema adopta un enfoque desacoplado compuesto por un backend estructurado en aplicaciones de Django tradicional (Django REST Framework) y un frontend orientado a características (Feature-Driven) en Angular.

---

## 3.1. Árbol de Directorios Oficial

```text
backend/
├── config/                      ← Configuraciones base, URLs de la API, WSGI y ASGI
│   ├── settings/
│   │   ├── base.py              ← Configuración común y compartida
│   │   ├── development.py       ← Entorno de desarrollo local
│   │   └── production.py        ← Entorno de producción / Docker Cloud
│   ├── urls.py                  ← Enrutador global de la API REST
│   ├── wsgi.py                  ← Servidor WSGI estándar
│   └── asgi.py                  ← Servidor asíncrono para Django Channels (WebSockets)
│
├── core/                        ← Recursos compartidos, middlewares y conectores globales
│   ├── permissions.py           ← Clases de permisos por rol (RBAC: Admin, Técnico, Cliente)
│   ├── pagination.py            ← Estándar de paginación para listados masivos
│   ├── exceptions.py            ← Manejador global de excepciones HTTP
│   ├── utils/                   ← Servicios utilitarios (envío SMTP, Cloudinary, etc.)
│   │   ├── email_service.py
│   │   └── cloudinary_service.py
│   └── mongo.py                 ← Cliente y conexión desacoplada a MongoDB Atlas
│
├── usuarios/                    ← Módulo funcional: Autenticación y Usuarios
│   ├── models.py                ← Modelo Usuario (AbstractUser con campo 'rol')
│   ├── serializers.py           ← Serializadores (Google OAuth, SimpleJWT, Login, Logout)
│   ├── views.py                 ← Controladores lógicos de la API (GoogleAuthView, LogoutView)
│   ├── urls.py                  ← Enrutador del módulo de autenticación
│   ├── admin.py
│   └── tests.py
│
├── clientes/                    ← Módulo funcional: Gestión de Clientes (Datos Maestros)
│   ├── models.py                ← Modelo Cliente (PostgreSQL ORM con DNI/CUIT único)
│   ├── serializers.py           ← Validaciones de formato DNI/CUIT
│   ├── views.py                 ← Vistas REST (ListCreateAPIView, RetrieveUpdateAPIView)
│   ├── urls.py                  ← Enrutador del módulo clientes
│   ├── admin.py
│   └── tests.py
│
├── vehiculos/                   ← Módulo funcional: Gestión de Vehículos (Datos Maestros)
│   ├── models.py                ← Modelo Vehiculo (patente argentina única, FK a Cliente)
│   ├── serializers.py           ← Validaciones de formato de patente
│   ├── views.py                 ← Vistas REST del módulo vehículos
│   ├── urls.py
│   ├── admin.py
│   └── tests.py
│
├── ordenes/                     ← Módulo funcional: Núcleo Operativo (Órdenes de Trabajo)
│   ├── models.py                ← Modelos OrdenTrabajo, ItemPresupuesto, EstadoOrden
│   ├── serializers.py           ← Serializadores de creación, detalle y presupuesto
│   ├── views.py                 ← Vistas REST (Crear orden, cambiar estado, presupuestar)
│   ├── signals.py               ← Disparadores nativos (post_save para mails y WebSockets)
│   ├── mongo_documents.py       ← Definición de colecciones MongoDB (auditoria_estados_ot)
│   ├── urls.py                  ← Enrutador del módulo de órdenes
│   ├── admin.py
│   └── tests.py
│
├── turnos/                      ← Módulo funcional: Agenda y Reservas del Taller
│   ├── models.py                ← Modelo Turno
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── tests.py
│
├── facturacion/                 ← Módulo funcional: Facturación Electrónica (ARCA)
│   ├── models.py                ← Modelo Factura
│   ├── serializers.py
│   ├── views.py                 ← Integración con WebServices oficiales de ARCA
│   ├── urls.py
│   └── tests.py
│
├── manage.py
├── Dockerfile
└── requirements.txt             ← Gestión de dependencias (Django, DRF, SimpleJWT, PyMongo)

frontend/
├── src/
│   ├── app/
│   │   ├── core/                ← Servicios singleton de aplicación, guards e interceptores
│   │   │   ├── auth/            ← Manejo lógico del flujo Google OAuth y JWT
│   │   │   ├── interceptors/    ← Interceptor HTTP para inyección y rotación de tokens
│   │   │   └── guards/          ← Resguardo de rutas por privilegios de usuario (RBAC)
│   │   │
│   │   ├── shared/              ← Componentes UI reutilizables, directivas y pipes custom
│   │   │   ├── components/      ← Kit modular (botones, formularios, tablas responsivas)
│   │   │   └── pipes/           ← Formateadores de moneda, fechas y patentes
│   │   │
│   │   ├── features/            ← Componentes de página orientados a requerimientos
│   │   │   ├── auth/            ← Vista de inicio de sesión
│   │   │   ├── clientes/        ← Módulo de gestión de clientes
│   │   │   ├── vehiculos/       ← Módulo de gestión de vehículos
│   │   │   ├── ordenes/         ← Módulo de órdenes de trabajo y presupuestos
│   │   │   ├── portal-cliente/  ← Portal de transparencia pública para el cliente
│   │   │   ├── facturacion/     ← Módulo de facturación electrónica
│   │   │   └── reportes/        ← Módulo de reportes y rentabilidad
│   │   │
│   │   └── layout/              ← Componentes estructurales de interfaz (Sidebar, Navbar)
│   │
│   ├── environments/            ← Gestión segura de endpoints y variables de ambiente
│   └── assets/                  ← Recursos estáticos (Guía de estilos, imágenes, iconos)

docker-compose.yml               ← Orquestación local (Django + PostgreSQL + Redis + Angular)
/              ← Recursos estáticos (Guía de estilos, imágenes, iconos)


```



-----



## Justificación de Decisiones Arquitecturales

### A. Capa de Servidor (Backend - Django REST Framework)

**Arquitectura Tradicional por Aplicaciones (MTV/MVC en DRF):** Con el propósito de alinearse a las convenciones estándar del framework y los requerimientos de la cátedra de Ingeniería de Software, cada módulo funcional del backend se organiza como una aplicación nativa de Django bajo la separación tradicional de componentes:

* **Modelos (`models.py`):** Define las entidades relacionales mediante el ORM nativo de Django, manteniendo la integridad de datos en PostgreSQL y aplicando restricciones de unicidad (DNI/CUIT, Patentes).
* **Serializadores (`serializers.py`):** Encargados de la deserialización, validación de datos de entrada (formatos de patentes, CUIT) y transformación de estructuras relacionales a JSON de cara a la API.
* **Vistas y Controladores (`views.py` / `urls.py`):** Implementa vistas basadas en clases de Django REST Framework (`APIView`, `ListCreateAPIView`, `ModelViewSet`) encargadas de procesar las peticiones HTTP y coordinar respuestas estándar.
* **Manejo de Efectos Secundarios (`signals.py`):** El disparador de correos automáticos y notificaciones en tiempo real se implementa de manera idiomática mediante **Señales nativas de Django (`post_save`)**, evitando acoplamientos innecesarios.
* **Estrategia Desacoplada para Persistencia Híbrida:** Para dar cumplimiento formal a las historias de usuario (US-19 y US-20) sin comprometer el motor relacional primario, el archivo `models.py` en cada app queda strictly limitado a las transacciones de PostgreSQL procesadas por el ORM. Las colecciones polimórficas de MongoDB (auditoría de logs y metadatos de adjuntos pesados) se gestionan de forma desacoplada en `mongo_documents.py` y `core/mongo.py`, evitando quiebres en las herramientas de migración tradicionales de Django.
* **Habilitación de Canales de Comunicación Asíncronos:** La incorporación de `asgi.py` en la raíz de configuración permite acoplar de forma limpia Django Channels y Redis. Esto posibilita la transmisión bidireccional de datos por WebSockets, asegurando que los cambios de estado en las órdenes de trabajo impacten instantáneamente en el portal del cliente sin requerir recargas de página web.
* **Segregación de Configuraciones por Entornos:** Siguiendo los patrones profesionales modernos, el proyecto elimina la existencia de claves privadas incrustadas (*hardcoded*) distribuyendo las propiedades en `base.py`, `development.py` y `production.py`, consumidas de manera segura a través de utilitarios de ambiente (`python-dotenv`).

### B. Capa de Cliente (Frontend - Angular SPA)

* **Organización Basada en Características (Feature-Driven):** El directorio `features/` estructura el código alineándose idénticamente con los módulos del servidor. Esto simplifica las rutinas de desarrollo colaborativo de la célula técnica y permite la implementación limpia de la estrategia de Carga Perezosa (*Lazy Loading*) por componente, reduciendo los tiempos de procesamiento iniciales auditados por Lighthouse.
* **Módulo Core de Control Centralizado (`core/`):** Protege la lógica transversal de la aplicación mediante la centralización de los flujos de autorización externa (Google OAuth), el control de acceso en rutas primarias (*Route Guards*) y el filtrado automático de cabeceras HTTP (*Interceptors*) encargado de adjuntar los tokens JWT y procesar la rotación de sesiones expiradas.
* **Módulo Shared para la Coherencia UX/UI (`shared/`):** Reúne el kit básico de componentes modulares reutilizables y la paleta estilística visual establecida durante la etapa de prototipado en Figma. Esto asegura un lenguaje estético digital único y garantiza que la aplicación cumpla con las pautas de accesibilidad e integridad web fijadas por la institución.

* **Estilizado y Sistema de Diseño con Tailwind CSS:** Se integra Tailwind CSS como framework utilitario de estilos para acelerar el desarrollo responsive, garantizar la fidelidad visual con los prototipos de Figma y mantener un lenguaje estético único (colores, espaciados y tipografías) a lo largo de todos los componentes de Angular.

