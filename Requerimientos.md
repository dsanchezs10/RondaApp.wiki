


## Requerimientos Funcionales

| Código | Descripción | Usuario | Funcional | Rol | Detalles y Pasos |
|--------|-------------|---------|-----------|-----|------------------|
| RF-001 | Registro único con información básica (nombre, negocio, ubicación, correo electrónico, contraseña) | Tendero | Registro | @dianassanchez | 1. Formulario de registro para tendero con campos: nombre, negocio, ubicación, correo, contraseña. <br> 2. Validaciones para correo único y contraseña segura. <br> 3. Confirmación por correo. |
## Requerimiento Funcional RF-002

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-002     | Registro simple solo se registra a través del código compartido por el tendero | Cliente | Registro | @dianassanchez |

### Requisitos:

- **Campo para Ingreso del Código de Invitación:**
  - **Descripción:** Debe haber un campo en la interfaz de registro para ingresar el código de invitación proporcionado por el tendero.
  - **Validación:** La aplicación debe verificar que el código de invitación ingresado sea válido y esté activo.

- **Campo para Nombre:**
  - **Descripción:** Debe haber un campo para ingresar el nombre completo del cliente.
  - **Validación:** El campo del nombre debe ser obligatorio y no puede estar vacío.

- **Proceso de Registro:**
  - **Ingreso del Código de Invitación:** El cliente ingresa el código de invitación en el campo designado en la aplicación.
  - **Ingreso del Nombre:** El cliente proporciona su nombre completo en el campo correspondiente.
  - **Validación del Código:** La aplicación valida el código de invitación. Si es válido, se completa el registro automáticamente.
  - **Confirmación de Registro:** No se requiere una confirmación adicional por correo electrónico; el registro se completa en el momento en que el código es validado correctamente.

- **Interfaz de Usuario:**
  - **Formulario de Registro Simple:** El formulario debe ser claro y sencillo, con instrucciones sobre cómo ingresar el código de invitación y el nombre.
  - **Mensajes de Error:** Mostrar mensajes de error claros si el código de invitación es inválido o el campo del nombre está vacío.

| RF-003 | El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación | Tendero | Creación y gestión de grupos | @dianassanchez | 1. Formulario para crear grupo con nombre único. <br> 2. Generación automática de código de invitación. <br> 3. Opción para visualizar, copiar y regenerar código. |
| RF-004 | Los clientes pueden unirse a un grupo utilizando el código de invitación | Cliente | Creación y gestión de grupos | @dianassanchez | 1. Campo para ingresar código de invitación. <br> 2. Validación del código y unión al grupo. <br> 3. Mensaje de error si el código es incorrecto. |
| RF-005 | El tendero puede agregar, editar y eliminar productos de su menú | Tendero | Gestión de productos | @dianassanchez | 1. Formularios para agregar, editar y eliminar productos. <br> 2. Validación de datos y confirmación de eliminación. |
| RF-006 | Filtro para facilitar la búsqueda de productos | Tendero | Gestión de productos | @dianassanchez | 1. Campos de filtro por nombre, descripción, y precio. <br> 2. Actualización en tiempo real de los resultados. <br> 3. Opción para restablecer filtros. |
| RF-007 | El cliente selecciona los productos del menú del grupo | Cliente | Realización de pedidos | @dianassanchez | 1. Listado de productos con opción para seleccionar y especificar cantidad. <br> 2. Resumen del pedido antes de enviar. |
| RF-008 | El cliente envía el pedido al tendero | Cliente | Realización de pedidos | @dianassanchez | 1. Botón para enviar el pedido. <br> 2. Confirmación de envío del pedido. |
| RF-009 | Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido | Tendero | Notificaciones | @dianassanchez | 1. Notificaciones instantáneas por nuevo pedido. <br> 2. Información del pedido en la notificación. |
| RF-010 | Notificaciones al cliente cuando su pedido esté listo | Cliente | Notificaciones | @dianassanchez | 1. Notificaciones cuando el pedido esté listo. <br> 2. Instrucciones para recoger o recibir el pedido. |
| RF-011 | Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo | Tendero, Cliente | Historial de Pedidos del Grupo | @dianassanchez | 1. Historial de pedidos con detalles: fecha, productos, nombre del miembro, estado. <br> 2. Filtros y búsqueda por fecha o estado. |
| RF-012 | La app calcula tanto el total individual de cada integrante como el valor total acumulado del grupo | Tendero, Cliente | Cálculo del Valor Total | @dianassanchez | 1. Cálculo del total individual y acumulado. <br> 2. Visualización del desglose de costos. <br> 3. Actualización en tiempo real. |
| RF-013 | La aplicación identifica cuántas rondas de pedidos ha solicitado cada integrante del grupo | Tendero, Cliente | Control de Rondas | @dianassanchez | 1. Registro de rondas de pedidos por miembro. <br> 2. Interfaz para visualizar el historial de rondas. <br> 3. Actualización automática. |


