## Mapa conceptual
![Diagrama](https://drive.google.com/uc?export=view&id=1OieQJhpVr5gcWd-Tw7l7clRTiW65866C)

## Interfaz de Usuario

| Tipo de Usuario    | Descripción                                                                                                                                           |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Clientes**       | Interfaz para ver los grupos, unirse a ellos, realizar pedidos, y visualizar el historial de pedidos y su estado.                                      |
| **Administrador**  | Panel de control para gestionar pedidos, validar entregas, acceder a reportes, y recibir notificaciones en tiempo real sobre nuevos pedidos.           |

| **Concepto**              | **Descripción**                                                                                         | **Relación con la Aplicación**            |
|---------------------------|---------------------------------------------------------------------------------------------------------|-------------------------------------------|
| **Tendero**               | El dueño del negocio que administra los grupos, productos y pedidos.                                     | Administra la creación de grupos, gestión de productos, y recepción de pedidos. |
| **Cliente**               | Usuario que realiza pedidos en el grupo al que pertenece.                                               | Selecciona productos y envía pedidos al tendero.                                  |
| **Grupos**                | Conjuntos de clientes que realizan pedidos juntos.                                                       | El tendero crea y gestiona grupos; los clientes se unen mediante un código de invitación. |
| **Productos**             | Artículos disponibles para ser pedidos, como bebidas y aperitivos.                                       | Los tenderos agregan, editan y eliminan productos; los clientes seleccionan productos para pedir. |
| **Pedidos**               | Solicitudes de productos realizadas por los clientes.                                                   | Los clientes envían pedidos y el tendero los recibe y gestiona.                    |
| **Notificaciones**        | Alertas enviadas a los usuarios sobre el estado de los pedidos.                                          | Notificaciones al tendero sobre nuevos pedidos y al cliente cuando el pedido está listo. |
| **Historial de Pedidos**  | Registro detallado de todos los pedidos realizados por el grupo.                                         | Permite al tendero y a los clientes consultar el historial de pedidos.              |
| **Valor Total**           | Cálculo del costo total de los pedidos, tanto individual como acumulado del grupo.                        | La aplicación calcula y muestra los totales de consumo y genera facturas.          |
| **Control de Rondas**     | Seguimiento de las rondas de pedidos realizadas por cada miembro del grupo.                             | Ayuda a distribuir los gastos equitativamente entre los miembros del grupo.        |
