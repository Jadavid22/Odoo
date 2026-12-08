# Odoo

# Investigación técnica: gestión de dotaciones en Odoo 19

Estoy realizando una investigación sobre cómo se gestiona actualmente el proceso de dotaciones dentro del ERP de la empresa.

Mi objetivo es comprender la implementación existente antes de proponer modificaciones o desarrollar nuevas funcionalidades.

## Instrucciones

Trabaja exclusivamente en modo de investigación y lectura.

NO modifiques archivos.
NO crees módulos.
NO ejecutes migraciones.
NO alteres configuraciones.
NO realices operaciones de escritura sobre la base de datos.

## 1. Exploración de módulos

Identifica los módulos estándar y personalizados que podrían estar relacionados con la gestión de dotaciones.

Presta especial atención a:
- Inventario (`stock`).
- Empleados (`hr`).
- Productos (`product`).
- Compras (`purchase`).

## 2. Exploración de código

Identifica:
- Archivos relevantes.
- Modelos de Odoo involucrados.
- Campos importantes.
- Relaciones entre modelos.
- Métodos que intervienen en los procesos.
- Vistas XML relacionadas.
- Acciones y menús disponibles.

## 3. Funcionamiento actual

Explica cómo se registra actualmente una posible entrega de productos a un empleado.

Si no existe una relación directa entre inventario y empleados, indícalo.

## 4. Personalizaciones

Identifica si existen desarrollos propios de la empresa relacionados con:
- Entregas a empleados.
- Asignaciones de productos.
- Dotaciones.
- Control de inventario.
- Historial de movimientos.

## 5. Informe

Presenta los resultados en una tabla con:

| Elemento | Identificación técnica | Ubicación en código | Función |

Después, describe el flujo actual del proceso y señala qué aspectos todavía no pueden confirmarse.

Distingue siempre entre funcionalidades estándar de Odoo 19 y personalizaciones de la empresa.

No propongas todavía una implementación. Primero necesito conocer la arquitectura existente.
