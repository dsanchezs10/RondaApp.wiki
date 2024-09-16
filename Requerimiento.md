## Funcionalidades para Tenderos
El tendero es el encargado de gestionar la tienda o cantina, y con la ayuda de RondaApp, puede organizar y controlar los pedidos de los clientes de manera efectiva. Su rol incluye la creación y gestión de grupos de clientes, administración de productos, manejo de pedidos, y recepción de notificaciones sobre el estado de los pedidos.

| Código | Descripción                                                                                                            |
|--------|------------------------------------------------------------------------------------------------------------------------|
| RF01   | **Registro de Tendero**: Crear una cuenta proporcionando información básica como nombre del tendero, nombre del negocio, ubicación, correo electrónico y contraseña. |
| RF02   | **Creación y Gestión de Grupos**: Crear y administrar grupos de clientes, asignarles un nombre y generar un código QR para que los clientes se unan. |
| RF03   | **Gestión de Productos**: Agregar, editar o eliminar productos con nombre, descripción y cantidad. Aplicar filtros para facilitar la búsqueda de productos. |
| RF04   | **Realización de Pedidos**: Recibir y gestionar pedidos, actualizar el estado (solicitado, pendiente, cancelado, entregado) y verificar que los pedidos sean enviados correctamente. |
| RF05   | **Notificaciones**: Recibir notificaciones en tiempo real sobre nuevos pedidos y actualizaciones de estado. |
| RF06   | **Historial de Pedidos del Grupo**: Consultar el historial de pedidos por grupo, incluyendo detalles como productos, precios y estados de los pedidos. Calcular el monto total que debe pagar cada cliente y el total acumulado del grupo. |
| RF07   | **Cálculo del Valor Total**: Calcular el total del consumo individual y grupal para facilitar la facturación. |
| RF08   | **Control de Rondas**: Rastrear cuántas rondas de pedidos ha solicitado cada cliente. |

## Funcionalidades para Clientes
 El cliente es el usuario que realiza pedidos en la tienda. Con RondaApp, el cliente puede unirse a un grupo, visualizar el menú de productos, realizar pedidos, y recibir notificaciones sobre el estado de sus pedidos. La aplicación también le permite consultar el historial de sus pedidos y calcular el total a pagar

| Código | Descripción                                                                                                            |
|--------|------------------------------------------------------------------------------------------------------------------------|
| RC01   | **Registro de Cliente**: Unirse a un grupo escaneando un código QR proporcionado por el tendero e ingresar un nombre para ser identificado. |
| RC02   | **Visualización y Gestión de Productos**: Ver el menú de productos con nombre y descripción, y agregar productos al pedido especificando la cantidad deseada. |
| RC03   | **Realización de Pedidos**: Seleccionar productos, agregar cantidad y enviar el pedido al tendero. La aplicación calcula el precio total del pedido realizado. |
| RC04   | **Notificaciones sobre el Estado del Pedido**: Recibir notificaciones sobre el estado del pedido (lista, pendiente, cancelado). |
| RC05   | **Historial de Pedidos y Cálculo de Costos**: Consultar el historial de pedidos, incluyendo precios y el total de todos los pedidos. Ver el precio total del grupo y calcular el monto a pagar por cada cliente, así como cuántas rondas de pedidos ha solicitado cada integrante del grupo. |



