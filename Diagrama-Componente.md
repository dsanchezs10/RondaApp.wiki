Este diagrama muestra cómo los componentes principales del sistema interactúan entre sí. Esto incluye controladores (Controllers), servicios (Services) y la base de datos. Cada componente tiene funciones específicas y colabora para ejecutar la lógica del negocio.

1. Controladores: Reciben solicitudes HTTP y las procesan. En este casos TenderoControlador maneja las operaciones relacionadas con los tenderos.
1. Servicios: Implementan la lógica del negocio. Ejemplo: ProductoServicio gestiona las operaciones relacionadas con los productos.
1. Repositorio: Es la capa de acceso a la base de datos, utilizada por los servicios.
1. Base de Datos (PostgreSQL Render ): Almacena toda la información estructurada, como los datos de los tenderos, productos, pedidos, cliente.

