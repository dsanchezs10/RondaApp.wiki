El diagrama de clase representa las entidades del sistema y sus relaciones, lo que ayuda a comprender cómo interactúan entre sí. En este caso, incluye entidades como Tendero, Grupo, Producto, Pedido y Cliente, que son fundamentales para la lógica del sistema.

Detalles del Proyecto:

Tendero: Representa a los usuarios que gestionan un negocio. Tiene atributos como nombre, nombreNegocio, y correo. Es el dueño de los grupos de productos y clientes.
Grupo: Es una entidad que agrupa tanto productos como clientes. Cada grupo está asociado a un tendero.
Producto: Representa los artículos disponibles en el sistema. Cada producto pertenece a un grupo.
Cliente: Representa a los consumidores finales, quienes pertenecen a un grupo.
Pedido: Es la entidad que asocia a un cliente con un producto, incluyendo detalles como cantidad, total y estado.
Relaciones:

Un Tendero puede tener múltiples Grupos.
Cada Grupo contiene varios Productos y está asociado con Clientes.
Los Pedidos están vinculados a un Cliente y contienen un Producto.

[Diagrma clase](https://github.com/dsanchezs10/RondaApp/issues/7)
