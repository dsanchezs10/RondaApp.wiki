**Requerimientos Funcionales**
###  Registro
* Tendero: Registro único con información básica (nombre, negocio, ubicación, correo electrónico, contraseña). 
* Cliente: Registro simple solo se registra atravez del codigo compartido por el tendero

### Creación y gestión de grupos:
* El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación.
* Los clientes pueden unirse a un grupo utilizando el código de invitación .

### Gestión de productos:
* El tendero puede agregar, editar y eliminar productos de su menú, incluyendo nombre, descripción, precio
* Filtro para facilitar la busqueda productos .

### Realización de pedidos
* El cliente seleccionar los productos del menu grupo
* El cliente envia el pedido al tendero 

### Notificaciones:
* Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido.
* Notificaciones al cliente cuando su pedido esté listo.

### Historial de Pedidos del Grupo
* Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo (Fecha y hora de cada pedido.
Lista completa de productos con sus respectivos precios.
Nombre del miembro que realizó el pedido.
Estado del pedido (pendiente, en preparación, entregado, cancelado))

### Cálculo del Valor Total:
* La app calcula tanto el total individual de cada integrante como el valor total acumulado del grupo.

### Control de Rondas:
La aplicación identifica cuántas rondas de pedidos ha solicitado cada integrante del grupo.

# Requerimientos Funcionales

| Código | Descripción | Usuario | Funcional | Rol |
|--------|-------------|---------|-----------|-----|
| RF-001 | Registro único con información básica (nombre, negocio, ubicación, correo electrónico, contraseña) | Tendero | Registro | @dianassanchez |
| RF-002 | Registro simple solo se registra a través del código compartido por el tendero | Cliente | Registro | @dianassanchez |
| RF-003 | El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación | Tendero | Creación y gestión de grupos | @dianassanchez |
| RF-004 | Los clientes pueden unirse a un grupo utilizando el código de invitación | Cliente | Creación y gestión de grupos | @dianassanchez |
| RF-005 | El tendero puede agregar, editar y eliminar productos de su menú, incluyendo nombre, descripción, precio | Tendero | Gestión de productos | @dianassanchez |
| RF-006 | Filtro para facilitar la búsqueda de productos | Tendero | Gestión de productos | @dianassanchez |
| RF-007 | El cliente selecciona los productos del menú del grupo | Cliente | Realización de pedidos | @dianassanchez |
| RF-008 | El cliente envía el pedido al tendero | Cliente | Realización de pedidos | @dianassanchez |
| RF-009 | Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido | Tendero | Notificaciones | @dianassanchez |
| RF-010 | Notificaciones al cliente cuando su pedido esté listo | Cliente | Notificaciones | @dianassanchez |
| RF-011 | Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo (Fecha y hora de cada pedido, lista completa de productos con sus respectivos precios, nombre del miembro que realizó el pedido, estado del pedido) | Tendero, Cliente | Historial de Pedidos del Grupo | @dianassanchez |
| RF-012 | La app calcula tanto el total individual de cada integrante como el valor total acumulado del grupo | Tendero, Cliente | Cálculo del Valor Total | @dianassanchez |
| RF-013 | La aplicación identifica cuántas rondas de pedidos ha solicitado cada integrante del grupo | Tendero, Cliente | Control de Rondas | @dianassanchez |


