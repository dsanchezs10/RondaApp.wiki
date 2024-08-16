## Mapa conceptual
![diagrama](https://drive.google.com/file/d/1OieQJhpVr5gcWd-Tw7l7clRTiW65866C/view?usp=sharing)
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

## Funcionalidades Principales

| Funcionalidad          | Descripción                                                                                                                                       |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Gestión de Usuarios** | Registro y autenticación de usuarios. Creación y administración de grupos. Gestión de roles dentro de la aplicación (administrador, miembro).     |
| **Gestión de Pedidos**  | Creación de pedidos, validación y confirmación, notificaciones en tiempo real, y seguimiento del estado de cada pedido.                           |
| **Historial y Reportes**| Mantenimiento de un historial de pedidos y productos. Generación de reportes para facilitar el proceso de pago al final de la sesión.             |
| **Cálculo de Pagos**    | Cálculo del total acumulado de cada integrante del grupo y desglose de responsabilidades de pago al final de la sesión.                          |