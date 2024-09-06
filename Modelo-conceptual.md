## Modelo conceptual

![Diagrama](https://www.planttext.com/api/plantuml/png/dLJ1Rjim3BtxAuXSccv9iLsD8IYm06k1jIYs_e0YCnu7MGmeES0sx8Dst3VqnqRPLcS7yL3i4jaK-VmU7yFh48t4jd751MnnJnx1cG1MVp30GSXREXYdpvOzX3Q0YKAxDdA0Rz0y_OfSSIYAL13W4Ns5ml2Z05XxRdQ29NpM0bzt4QpP4ez3xOwiqPWV1osB84yZFefIUlfjHk7NLj381saFl9n-xRA4BfoIJ2rO6taGhbeRJpDNK66mGeSnYPKgnuxfLe_6ECNBzGaIAueZHAfAkFKHQvGL_2VyaQdge1qrvC-3ZzAEA3SK8WiPzw1qr8IbNd_KsBl-VPFIF4VQQuVbliKZznVBGtUeekxCe3-pYUyTeNvlpiGNczDwae2zEvOhglcSE-gWe--gT-0so0vPo_2-MO4rFb9bj9_3tT2LpMMMqkDPsf7S3y9JsvSD-c2-ZeTZghWZCwytKR_rHxNyP53pQDqHQfMgx3jNvXPE_Rf3t_xrAEjwgPdFP7Fb7DypyvR29nCtmki-qAFjqNunDopguzP4VAG6-zePKxh-pDcIBb7NIyMJlwnnjdL67ZaQbrIE25t09tHTatNVQ0Dbl8oAl5mMRnUmNiFYpTNLgyNWNGbf5SoaF7UiX5e9ARmf-h9fNXxy4g8-uDcSeLib37DRvABX_X-PnRMoIvls3m00)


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
