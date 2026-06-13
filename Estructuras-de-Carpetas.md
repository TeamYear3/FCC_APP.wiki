# 3. Arquitectura del Sistema y Estructura de Carpetas

Para garantizar la escalabilidad, la mantenibilidad y el desacoplamiento total del ecosistema de **FCC App**, se ha diseñado una estructura de directorios basada en estándares profesionales de la industria. El sistema adopta un enfoque desacoplado compuesto por un backend en capas y un frontend orientado a características (*Feature-Driven*).

---

## 3.1. Árbol de Directorios Oficial

```text
backend/
├── config/                  ← Configuraciones base, URLs de la API, WSGI y ASGI
│   ├── settings/
│   │   ├── base.py          ← Configuración común y compartida
│   │   ├── development.py   ← Entorno de desarrollo local
│   │   └── production.py    ← Entorno de producción / Staging Cloud
│   ├── urls.py              ← Enrutador global de la API REST
│   └── asgi.py              ← Servidor asíncronio para Django Channels (WebSockets)
│
├── apps/                    ← Módulos funcionales del sistema (Apps de Django)
│   ├── clientes/
│   │   ├── domain/          ← Entidades de software y reglas de negocio puras
│   │   │   └── entities.py
│   │   ├── application/     ← Casos de Uso (Use Cases) del ABP
│   │   │   └── use_cases.py
│   │   ├── infrastructure/  ← Repositorios de datos, consultas al ORM y esquemas NoSQL
│   │   │   ├── mongo_documents.py ← Definición de colecciones de MongoDB
│   │   │   └── repositories.py   ← Implementación de acceso a bases de datos
│   │   ├── interfaces/      ← Controladores lógicos de la API (Serializers y Views)
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── models.py        ← Exclusivo para PostgreSQL (Django ORM transaccional)
│   │   └── tests/
│   │
│   ├── ordenes/             ← Misma estructura interna en capas
│   ├── facturacion/         ← Misma estructura interna en capas
│   ├── portal_cliente/      ← Misma estructura interna en capas
│   ├── autenticacion/       ← Misma estructura interna en capas
│   └── reportes/            ← Misma estructura interna en capas
│
├── shared/                  ← Recursos de código compartido inter-apps
│   ├── exceptions.py        ← Manejador global de excepciones HTTP
│   ├── permissions.py       ← Middlewares de control de acceso por roles (RBAC)
│   └── pagination.py        ← Estándar de paginación para listados masivos
│
├── infrastructure/          ← Adaptadores de integraciones externas globales
│   ├── arca/
│   │   └── client.py        ← Cliente SOAP/REST para WebServices oficiales de ARCA
│   ├── smtp/
│   │   └── email_service.py ← Motor transaccional para envío automatizado de correos
│   └── storage/
│       └── cloudinary.py    ← Adaptador para subida y compresión de archivos multimedia
│
├── manage.py
└── requirements/            ← Gestión de dependencias segregadas
    ├── base.txt
    ├── development.txt
    └── production.txt

frontend/
├── src/
│   ├── app/
│   │   ├── core/            ← Servicios singleton de aplicación, guards e interceptores
│   │   │   ├── auth/        ← Manejo lógico del flujo Google OAuth y JWT
│   │   │   ├── interceptors/← Interceptor HTTP para inyección y rotación de tokens
│   │   │   └── guards/      ← Resguardo de rutas por privilegios de usuario
│   │   │
│   │   ├── shared/          ← Componentes UI reutilizables, directivas y pipes custom
│   │   │   ├── components/  ← Kit modular (botones, formularios, tablas responsivas)
│   │   │   └── pipes/
│   │   │
│   │   ├── features/        ← Componentes de página orientados a requerimientos
│   │   │   ├── clientes/    
│   │   │   ├── ordenes/     
│   │   │   ├── facturacion/ 
│   │   │   ├── portal-cliente/
│   │   │   └── reportes/    
│   │   │
│   │   └── layout/          ← Componentes estructurales de interfaz (Sidebar, Navbar)
│   │
│   ├── environments/        ← Gestión segura de endpoints y variables de ambiente
│   └── assets/              ← Recursos estáticos (Guía de estilos, imágenes, iconos)


```



-----



## Justificación de Decisiones Arquitecturales
### A. Capa de Servidor (Backend - Django REST Framework)

Arquitectura Hexagonal / Limpia Aplicada a Módulos: Con el propósito de asegurar el rigor técnico exigido por la cátedra de Ingeniería de Software, cada aplicación dentro de apps/ se divide bajo el principio de separación de conceptos:  

- domain/: Mantiene las reglas de negocio aisladas de cualquier dependencia tecnológica externa o persistencia física.

- application/: Implementa la lógica secuencial pura de los Casos de Uso del sistema.

- infrastructure/: Centraliza el acceso a datos.

- interfaces/: Se encarga exclusivamente de transformar los payloads mediante serializadores y exponer las vistas REST de cara al cliente de Angular.  

- Estrategia Desacoplada para Persistencia Híbrida: Para dar cumplimiento formal a las historias de usuario (US-19 y US-20) sin comprometer el motor relacional primario, el archivo models.py en la raíz queda estrictamente limitado a las transacciones de PostgreSQL procesadas por el ORM nativo de Django. Las colecciones polimórficas de MongoDB (auditoría de logs y metadatos de adjuntos pesados) se aíslan dentro de infrastructure/mongo_documents.py, evitando quiebres en las herramientas de migración tradicionales de Django.  

- Habilitación de Canales de Comunicación Asíncronos: La incorporación de asgi.py en la raíz de configuración permite acoplar de forma limpia Django Channels y Redis. Esto posibilita la transmisión bidireccional de datos por WebSockets, asegurando que los cambios de estado en las órdenes de trabajo impacten instantáneamente en el portal del cliente sin requerir recargas de página web.  

- Segregación de Configuraciones por Entornos: Siguiendo los patrones profesionales modernos, el proyecto elimina la existencia de claves privadas incrustadas (hardcoded) distribuyendo las propiedades en base.py, development.py y production.py, consumidas de manera segura a través de utilitarios de ambiente (django-environ).  

### B. Capa de Cliente (Frontend - Angular SPA)

- Organización Basada en Características (Feature-Driven): El directorio features/ estructura el código alineándose idénticamente con los módulos del servidor. Esto simplifica las rutinas de desarrollo colaborativo de la célula técnica y permite la implementación limpia de la estrategia de Carga Perezosa (Lazy Loading) por componente, reduciendo los tiempos de procesamiento iniciales auditados por Lighthouse.  

- Módulo Core de Control Centralizado (core/): Protege la lógica transversal de la aplicación mediante la centralización de los flujos de autorización externa (Google OAuth), el control de acceso en rutas primarias (Route Guards) y el filtrado automático de cabeceras HTTP (Interceptors) encargado de adjuntar los tokens JWT y procesar la rotación de sesiones expiradas.  

- Módulo Shared para la Coherencia UX/UI (shared/): Reúne el kit básico de componentes modulares reutilizables y la paleta estilística visual establecida durante la etapa de prototipado en Figma. Esto asegura un lenguaje estético digital único y garantiza que la aplicación cumpla con las pautas de accesibilidad e integridad web fijadas por la institución.

