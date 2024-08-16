## Interfaz de Usuario

| Tipo de Usuario    | Descripción                                                                                                                                           |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Clientes**       | Interfaz para ver los grupos, unirse a ellos, realizar pedidos, y visualizar el historial de pedidos y su estado.                                      |
| **Administrador**  | Panel de control para gestionar pedidos, validar entregas, acceder a reportes, y recibir notificaciones en tiempo real sobre nuevos pedidos.           |

## Entidades Principales

| Entidad              | Atributos                                                                                                                                           | Descripción                                                                                              |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Usuario**          | ID de usuario, Nombre, Email, Contraseña, Rol (administrador, integrante de grupo)                                                     | Representa a cualquier persona que utiliza la aplicación, ya sea Sebastián (administrador) o un cliente. |
| **Grupo**            | ID de grupo, Nombre del grupo, Código de invitación, ID del creador                                                                                 | Agrupación de usuarios que se organizan para gestionar sus pedidos de manera conjunta.                    |
| **Pedido**           | ID de pedido, Fecha y hora, Estado del pedido (pendiente, confirmado, entregado), ID del grupo, ID del usuario que realizó el pedido                | Registro de una solicitud de productos realizada por un integrante del grupo.                             |
| **Producto**         | ID de producto, Nombre del producto, Precio                                                                                                         | Cualquier bien disponible para ser pedido, como cervezas o "mecatos".                                     |
| **Detalle de Pedido**| ID de detalle, ID de pedido, ID de producto, Cantidad, Subtotal (Cantidad * Precio)                                                                 | Relación entre un pedido específico y los productos solicitados en ese pedido.                            |