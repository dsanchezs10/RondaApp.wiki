## Modelo conceptual

![Diagrama](https://www.planttext.com/api/plantuml/png/dLJ1Rjim3BtxAuXSccv9iLsD8IYm06k1jIYs_e0YCnu7MGmeES0sx8Dst3VqnqRPLcS7yL3i4jaK-VmU7yFh48t4jd751MnnJnx1cG1MVp30GSXREXYdpvOzX3Q0YKAxDdA0Rz0y_OfSSIYAL13W4Ns5ml2Z05XxRdQ29NpM0bzt4QpP4ez3xOwiqPWV1osB84yZFefIUlfjHk7NLj381saFl9n-xRA4BfoIJ2rO6taGhbeRJpDNK66mGeSnYPKgnuxfLe_6ECNBzGaIAueZHAfAkFKHQvGL_2VyaQdge1qrvC-3ZzAEA3SK8WiPzw1qr8IbNd_KsBl-VPFIF4VQQuVbliKZznVBGtUeekxCe3-pYUyTeNvlpiGNczDwae2zEvOhglcSE-gWe--gT-0so0vPo_2-MO4rFb9bj9_3tT2LpMMMqkDPsf7S3y9JsvSD-c2-ZeTZghWZCwytKR_rHxNyP53pQDqHQfMgx3jNvXPE_Rf3t_xrAEjwgPdFP7Fb7DypyvR29nCtmki-qAFjqNunDopguzP4VAG6-zePKxh-pDcIBb7NIyMJlwnnjdL67ZaQbrIE25t09tHTatNVQ0Dbl8oAl5mMRnUmNiFYpTNLgyNWNGbf5SoaF7UiX5e9ARmf-h9fNXxy4g8-uDcSeLib37DRvABX_X-PnRMoIvls3m00)

# Modelo Conceptual

## Clases y sus Roles

| Clase    | Descripción                                                                                 | Métodos / Funciones Principales                                                                                                                                  |
|----------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Tendero** | Representa al usuario que administra los grupos y productos.                              | - `crearGrupo(nombre: String): Grupo` <br> - `agregarProducto(nombre: String, descripcion: String, precio: Decimal): Producto` <br> - `editarProducto(id: Integer, nombre: String, descripcion: String, precio: Decimal): void` <br> - `eliminarProducto(id: Integer): void` <br> - `verHistorialPedidos(): List<Pedido>` <br> - `notificarNuevoPedido(pedido: Pedido): void` |
| **Cliente** | Representa al usuario que se une a grupos y realiza pedidos.                              | - `unirseGrupo(codigo: String): Grupo` <br> - `realizarPedido(productos: List<Producto>, cantidades: List<Integer>): Pedido` <br> - `recibirNotificacion(mensaje: String): void`                                                                                 |
| **Grupo**   | Representa un grupo al que pueden unirse los clientes.                                     | - `agregarMiembro(cliente: Cliente): void` <br> - `verMenu(): List<Producto>` <br> - `verHistorialPedidos(): List<Pedido>`                                                                                         |
| **Producto** | Representa los productos que pueden ser gestionados por el tendero y seleccionados por los clientes. |                                                                                                                                                                |
| **Pedido**   | Representa un pedido realizado por un cliente en un grupo.                                  | - `calcularTotal(): Decimal`                                                                                                                                  |

