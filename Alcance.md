# 📌 Alcance del Proyecto

## Alcance del MVP

El alcance definido para FCC App contempla el desarrollo de una aplicación web Full Stack desacoplada, orientada a la gestión integral de talleres mecánicos.

La solución estará compuesta por un backend basado en API REST y un canal de comunicación en tiempo real mediante WebSockets para la actualización instantánea de eventos operativos.

El sistema incluirá:

- Gestión de clientes.
- Gestión de vehículos.
- Gestión de órdenes de trabajo.
- Gestión de presupuestos.
- Portal del cliente para seguimiento de reparaciones.
- Sistema de roles y permisos.
- Facturación electrónica integrada con ARCA.
- Notificaciones en tiempo real.
- Generación de reportes administrativos.
- Persistencia híbrida utilizando bases de datos relacionales y no relacionales.

## Usuarios contemplados

- Administrador del taller.
- Técnicos mecánicos.
- Clientes del taller.

## Fuera del alcance (Out of Scope)

Las siguientes funcionalidades quedan excluidas del MVP:

- Aplicaciones móviles nativas.
- Integración con pasarelas de pago electrónicas.
- Inventario multi-sucursal.
- Integración con WhatsApp Business API.
- Funcionalidades avanzadas de Business Intelligence.

## Tecnologías principales

- Angular (Frontend)
- Django + Django REST Framework (Backend)
- PostgreSQL
- MongoDB
- Docker
- WebSockets (Django Channels)