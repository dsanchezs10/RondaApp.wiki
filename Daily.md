### Primer Daily - Creado por [Diana Sanchez](23 de septiembre de 2024, 9:00 PM)

**Implementación de la 1° Historia de Usuario: [HU - Tendero RF01](https://github.com/dsanchezs10/RondaApp/wiki/Hu-%E2%80%90-Tendero-RF01)**


| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|---------------------|
| He seguido los ejemplos de clase sobre la configuración del entorno de Android Studio para proyectos . | Estoy revisando los pasos de la instalación intejill con kotlin para asegurarme de que tengo todo configurado  correctamente la configuracion base datos render. | Crear carpetas para la estructura del proyecto: `controlador`, `repositorio`, `servicios`, `entidad`. |
| He creado las carpetas necesarias dentro del proyecto para organizar el código. | Estoy comenzando a definir las clases que irán en cada carpeta según la funcionalidad. | Implementar la clase `Tendero` en la carpeta `entidad` y la lógica de registro en `servicios`. |
| He configurado Postman para realizar pruebas a los servicios del backend. | Estoy realizando pruebas de las API utilizando Postman para verificar que los endpoints funcionan correctamente. | Asegurarme de que el servicio de registro esté funcionando y respondiendo correctamente a las solicitudes. |

### Segundo Daily - Creado por [Diana Sanchez] (25 de septiembre de 2024, 9:00 PM)

**Implementación de la 2° Historia de Usuario: [HU -RF02 - Creación grupo](https://github.com/dsanchezs10/RondaApp/wiki/Hu-%E2%80%90-Tendero-RF02)**

 Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|---------------------|
| He revisado la historia de usuario RF02 y comprendido todos los requisitos para la creación de grupos, incluyendo la gestión de productos. | Estoy implementando la funcionalidad para que el tendero pueda crear un grupo con un código único y un nombre. | Realizar pruebas para asegurar que el grupo se crea correctamente y que los clientes pueden unirse usando el código. |
| He definido los criterios de aceptación, incluyendo la capacidad del tendero para editar y eliminar grupos existentes. | Estoy trabajando en la lógica para agregar la lista de productos al módulo "Productos" del grupo creado, así como permitir al tendero editar y eliminar productos de esta lista. | Probar que el tendero pueda editar y eliminar productos, asegurando que los cambios se reflejen adecuadamente en el grupo. |

### Tercer Daily - Creado por [Diana sanchez] ( 7 de octubre de 2024, 6:00 PM)

**Implementación de la 3° Historia de Usuario: [HU ‐ Cliente RF01](https://github.com/dsanchezs10/RondaApp/wiki/HU-%E2%80%90-Cliente-RF01)**

 Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|---------------------|
| He revisado la historia de usuario RC01 y comprendido los requisitos para el registro de clientes. | Estoy implementando la funcionalidad que permite al cliente unirse a un grupo mediante un código proporcionado por el tendero. | Realizar pruebas para asegurar que el cliente pueda unirse correctamente al grupo y que se le pida ingresar un nombre. |
| He definido los criterios de aceptación, asegurando que el cliente pueda ver la lista de integrantes y productos después de unirse. | Estoy trabajando en la lógica para que el cliente ingrese su nombre y visualice la lista de integrantes en el módulo "Amigos". | Probar que el cliente pueda acceder a la lista de productos en el módulo "Productos". |

### RF03 - Gestión de Productos

####  Daily - Creado por [Diana Sanchez] (11 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: [RF03 ‐ Gestión de Productos](https://github.com/dsanchezs10/RondaApp/wiki/Hu-%E2%80%90-Tendero-RF03)**


| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Creé la entidad Producto con atributos necesarios como nombre, descripción, cantidad y precio. | Implementando los endpoints para agregar, editar y eliminar productos. | Probar la creación y modificación de productos para asegurar que los datos se actualizan correctamente en la base de datos. |

####  Daily - Creado por [Diana Sanchez] (13 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RF03 ‐ Gestión de Productos**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Configuré el controlador y el servicio para aplicar filtros de búsqueda de productos por nombre, precio y categoría. | Probando los filtros de búsqueda y realizando ajustes en la lógica de consulta según los resultados obtenidos. | Completar pruebas y documentar la funcionalidad de búsqueda para asegurar su precisión y rapidez. |

---

### RF04 - Realización de Pedidos

#### - Creado por [Diana Sanchez] (17 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: [RF04 ‐ Realización de Pedidos](https://github.com/dsanchezs10/RondaApp/wiki/HU-%E2%80%90-Cliente-RF03)**


| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Configuré la entidad Pedido y PedidoProducto para manejar la relación entre pedidos y productos. | Implementando la lógica para actualizar el estado de los pedidos a solicitud del tendero. | Probar los cambios de estado y verificar que se reflejan correctamente en la aplicación del cliente. |

####  Daily - Creado por [Diana Sanchez] (21 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RF04 ‐ [RF04 ‐ Realización de Pedidos](https://github.com/dsanchezs10/RondaApp/wiki/HU-%E2%80%90-Cliente-RF03)**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Terminé la lógica de actualización de estado y añadí los estados permitidos: solicitado, pendiente, cancelado, entregado. | Probando el flujo completo de realización de pedidos desde la creación hasta la entrega. | Realizar pruebas de integración para asegurar que los cambios de estado se actualizan en tiempo real. |

---

### RC02 - Visualización de Productos

####  Daily - Creado por [Diana Sanchez] (25 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RC02 ‐  [Visualización de Productos](https://github.com/dsanchezs10/RondaApp/wiki/HU-%E2%80%90-Cliente-RF02)**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Implementé el endpoint para mostrar la lista de productos disponibles para los clientes. | Configurando la vista de productos para que los clientes puedan ver detalles como nombre, descripción y precio. | Probar la vista de productos y asegurar que la información esté actualizada según la disponibilidad del inventario. |

####  Daily - Creado por [Diana Sanchez] (27 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RC02 ‐ Visualización de Productos**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Terminé la vista de productos para clientes, mostrando los detalles y disponibilidad. | Probando que los productos se muestren correctamente y que se refleje cualquier cambio en la disponibilidad. | Ajustar la lógica de actualización de productos en caso de cambios de cantidad o precio. |

---

### RC03 - Realización de Pedidos

####  Creado por [Diana Sanchez] (28 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RC03 ‐ Realización de Pedidos**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Creé el flujo para que los clientes puedan seleccionar productos y especificar la cantidad deseada para su pedido. | Configurando el cálculo automático del precio total del pedido antes de que el cliente lo confirme. | Probar el cálculo del precio total y asegurar que el cliente vea el monto final antes de enviar el pedido al tendero. |

#### Creado por [Diana Sanchez] (29 de octubre de 2024, 6:00 PM)
**Implementación de la Historia de Usuario: RC03 ‐ Realización de Pedidos**

| Lo que he hecho | Lo que estoy haciendo | Lo que planeo hacer |
|-----------------|-----------------------|----------------------|
| Terminé la funcionalidad de envío de pedidos, permitiendo al cliente confirmar y enviar el pedido al tendero. | Probando la funcionalidad completa de realización de pedidos para verificar que el tendero reciba la información correcta. | Realizar ajustes y optimizar el proceso de envío de pedidos si se detectan errores durante la prueba de la funcionalidad. |


# RC03 - Configuración de la Base de Datos en Render PostgreSQL con DBeaver

**Daily - Creado por [Diana Sanchez] (15 noviembre 2024)**    
Implementación de la Historia de Usuario: **RC03 - Configuración de Base de Datos**

| **Lo que he hecho** | **Lo que estoy haciendo** | **Lo que planeo hacer** |
|----------------------|---------------------------|--------------------------|
| Configuré la conexión en Render PostgreSQL creando la base de datos y el usuario necesarios. | Estableciendo la conexión en DBeaver para realizar pruebas iniciales de conexión de las tablas. | validacion de  tablas iniciales con su respectiva estructura en SQL según las entidades definidas en el proyecto. |

---

**Daily - Creado por [Diana Sanchez] (15 noviembre 2024)**  

| **Lo que he hecho** | **Lo que estoy haciendo** | **Lo que planeo hacer** |
|----------------------|---------------------------|--------------------------|
| Configuré exitosamente la conexión entre DBeaver y Render PostgreSQL y verifiqué que las tablas iniciales están creadas. | Realizando pruebas de inserción y consultas básicas para validar el correcto funcionamiento de la base de datos. | Optimizar las configuraciones de rendimiento, como índices, claves foráneas y restricciones para mantener la integridad de los datos. |

