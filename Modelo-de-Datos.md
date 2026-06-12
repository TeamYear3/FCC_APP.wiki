## Descripción

El modelo de datos representa las entidades principales del sistema FCC App y las relaciones entre clientes, vehículos, turnos, órdenes de trabajo, presupuestos, mantenimientos programados y facturación.

## Diagrama Entidad-Relación

<img width="792" height="1132" alt="BDD_FCC-App drawio" src="https://github.com/user-attachments/assets/4e0e7a70-b17e-4c70-bd57-e63a825f143e" />


## Entidades Principales

### Usuario
Gestiona la autenticación y roles del sistema.

### Cliente
Almacena información personal y fiscal.

### Vehículo
Representa los vehículos asociados a clientes.

### Turno
Gestiona las reservas para atención en el taller.

### Orden de Trabajo
Registra diagnósticos, reparaciones y estados del servicio.

### Factura
Contiene la información de facturación asociada a una orden de trabajo.

## Reglas de Negocio

- Un cliente puede poseer múltiples vehículos.
- Un vehículo puede tener múltiples órdenes de trabajo.
- Una orden de trabajo puede contener múltiples ítems de presupuesto.
- Una orden de trabajo puede generar una factura.
- Los turnos se asignan a un cliente y un vehículo.