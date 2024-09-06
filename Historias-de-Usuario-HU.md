# Historia de Usuario RF-001

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-001     | Registro único con información básica (nombre del negocio, ubicación, correo electrónico, contraseña) | Tendero | Registro | @dianassanchez |

**Como** tendero,  
**Quiero** registrar una cuenta en la aplicación proporcionando el nombre de mi negocio, ubicación, correo electrónico y una contraseña,  
**Para** poder gestionar grupos, productos y pedidos en la plataforma de manera efectiva.

**Detalles:**

- **Formulario de Registro:**
  - **Campos Obligatorios:**
    - Nombre del Negocio
    - Ubicación
    - Correo Electrónico
    - Contraseña
  - **Validaciones de Contraseña:** La contraseña debe cumplir con los siguientes requisitos de seguridad:
    - Mínimo de 8 caracteres.
    - Al menos una letra mayúscula.
    - Al menos una letra minúscula.
    - Al menos un número.
    - Al menos un carácter especial (por ejemplo, @, #, $).

- **Proceso de Registro:**
  - El tendero completa el formulario de registro con la información requerida.
  - Al enviar el formulario, la aplicación envía automáticamente un correo electrónico de verificación al correo electrónico proporcionado.
  - El tendero debe confirmar su dirección de correo electrónico haciendo clic en el enlace de verificación enviado.

- **Confirmación y Acceso:**
  - Una vez verificado el correo electrónico, el tendero puede iniciar sesión en la aplicación con sus credenciales.
  - El sistema proporciona una confirmación de registro exitoso y guía al tendero a su panel de gestión.

---

# Historia de Usuario RF-002

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-002     | Registro simple solo se registra a través del código compartido por el tendero | Cliente | Registro | @dianassanchez |

**Como** cliente,  
**Quiero** registrarme en la aplicación escaneando un código de invitación proporcionado por el tendero y luego ingresando mi nombre,  
**Para** unirme al grupo del tendero y comenzar a realizar pedidos.

**Detalles:**

- **Opción de Escanear Código de Invitación:**
  - **Descripción:** La aplicación debe permitir abrir la cámara del dispositivo para escanear el código de invitación.
  - **Validación:** La aplicación debe validar el código escaneado y verificar que sea válido y esté activo.

- **Campo para Nombre:**
  - **Descripción:** Después de escanear el código, debe haber un campo para ingresar mi nombre completo.
  - **Validación:** El campo del nombre debe ser obligatorio y no puede estar vacío.

- **Proceso de Registro:**
  - **Descarga y Apertura de la Aplicación:** Abro la aplicación en mi dispositivo.
  - **Escaneo del Código de Invitación:** Utilizo la opción de escaneo para capturar el código proporcionado por el tendero.
  - **Ingreso del Nombre:** Ingreso mi nombre completo en el campo correspondiente.
  - **Validación del Código:** La aplicación verifica el código de invitación. Si el código es válido, el registro se completa automáticamente.
  - **Confirmación de Registro:** El registro se completa sin necesidad de confirmación adicional por correo electrónico.

- **Interfaz de Usuario:**
  - **Formulario de Registro Simple:** La interfaz debe ser intuitiva, con opciones claras para escanear el código y para ingresar el nombre.
  - **Mensajes de Error:** Debe mostrar mensajes claros si el código de invitación es inválido, si el campo del nombre está vacío, o si hay algún problema con el escaneo del código.

---

# Historia de Usuario RF-003

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-003     | El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación en formato QR | Tendero | Creación y gestión de grupos | @dianassanchez |

**Como** tendero,  
**Quiero** crear grupos con un nombre único y generar un código de invitación en formato QR,  
**Para** que los clientes puedan unirse a estos grupos fácilmente escaneando el código y participar en los pedidos.

**Detalles:**

- **Formulario de Creación de Grupo:**
  - **Campo obligatorio:** Nombre del grupo.
  - **Generación Automática:** La aplicación genera un código de invitación único en formato QR al crear el grupo.

- **Gestión del Grupo:**
  - **Visualización y Copia:** El tendero puede visualizar el código QR y copiar el código de invitación si es necesario.
  - **Edición del Grupo:** Puede editar el nombre del grupo y regenerar un nuevo código QR si es necesario.
  - **Eliminación del Grupo:** El tendero también puede eliminar el grupo si ya no es necesario.

- **Requisitos:**
  - **Formulario para Crear un Grupo:** Debe permitir al tendero ingresar un nombre único para el grupo.
  - **Generación Automática del Código QR:** La aplicación debe generar automáticamente un código de invitación en formato QR que los clientes puedan escanear para unirse al grupo.
  - **Gestión del Código QR:** Opción para visualizar, copiar y regenerar el código QR asociado al grupo.
  - **Opción para eliminar el grupo y desactivar el código QR.**

---

# Historia de Usuario RF-005

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-005     | El tendero puede agregar, editar y eliminar productos de su menú, y compartir la lista completa de productos con los grupos que ha creado | Tendero | Gestión de productos | @dianassanchez |

**Como** tendero,  
**Quiero** gestionar los productos en mi menú agregando, editando o eliminando productos, y compartir la lista completa de productos con los grupos que he creado,  
**Para** asegurarme de que los productos estén actualizados y disponibles para todos los miembros de los grupos relevantes.

**Detalles:**

- **Gestión de Productos:**
  - **Agregar Producto:** Ingresar nombre, descripción y precio del producto.
  - **Editar Producto:** Modificar nombre, descripción y precio de un producto existente.
  - **Eliminar Producto:** Eliminar un producto del menú.

- **Compartición de la Lista de Productos:**
  - **Seleccionar Grupos:** Elegir los grupos a los que se desea compartir la lista completa de productos.
  - **Actualizar Grupos:** La lista de productos se actualiza en los menús de los grupos seleccionados.
  - **Confirmación:** Confirmar que la lista se ha compartido correctamente con los grupos seleccionados.

- **Validaciones:**
  - **Agregar Producto:** Verificar que el nombre y la descripción no estén vacíos, y que el precio sea un valor numérico positivo.
  - **Editar Producto:** Validar que los cambios sean correctos y completos.
  - **Eliminar Producto:** Confirmar la eliminación del producto antes de proceder.
  - **Compartición:** Asegurarse de que la lista de productos se actualice correctamente en todos los grupos seleccionados.

- **Interfaz de Usuario:**
  - **Formulario de Gestión de Productos:** Formularios claros y sencillos para agregar, editar y eliminar productos.
  - **Opciones de Compartición:** Interfaz para seleccionar grupos y confirmar la actualización de la lista de productos en esos grupos.

---

# Historia de Usuario RF-006

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-006     | Filtro para facilitar la búsqueda de productos en el menú del tendero | Tendero | Gestión de productos | @dianassanchez |

**Como** tendero,  
**Quiero** utilizar filtros para buscar productos en mi menú de manera efectiva,  
**Para** encontrar y gestionar productos de manera más rápida y precisa.

**Detalles:**

- **Opciones de Filtro:**
  - **Filtrar por Nombre del Producto:** Campo para ingresar texto y buscar productos cuyo nombre coincida con el criterio.
  - **Filtrar por Descripción del Producto:** Campo para ingresar texto y buscar productos basados en su descripción.
  - **Filtrar por Rango de Precio:** Campos para ingresar un rango de precios (mínimo y máximo) y buscar productos dentro de ese rango.

- **Interfaz:**
  - **Actualización en Tiempo Real:** Los resultados de la búsqueda se actualizan dinámicamente a medida que se aplican o modifican los filtros.
  - **Restablecimiento de Filtros:** Opción para restablecer todos los filtros aplicados y mostrar la lista completa de productos.
  - **Visualización de Resultados:** Resultados de la búsqueda claramente listados con la opción de ver detalles adicionales del producto.

- **Validaciones:**
  - **Nombre del Producto:** Asegurarse de que el campo de búsqueda no esté vacío y sea sensible a las coincidencias parciales.
  - **Descripción del Producto:** Validar que la búsqueda en la descripción sea correcta y eficiente.
  - **Rango de Precio:** Verificar que el rango de precios sea numérico y que el valor mínimo sea menor que el valor máximo.

- **Interacción del Usuario:**
  - **Filtros Aplicables:** Facilitar la selección y combinación de filtros para obtener los resultados deseados.
  - **Actualización y Restablecimiento:** Proporcionar opciones claras para aplicar y restablecer filtros de búsqueda.

---

# Historia de Usuario RF-007

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-007     | Los clientes pueden seleccionar productos del menú del grupo, especificar cantidades y revisar un resumen del pedido antes de enviarlo | Cliente | Realización de pedidos | @dianassanchez |

**Como** cliente,  
**Quiero** seleccionar productos del menú del grupo, especificar las cantidades deseadas y revisar un resumen del pedido antes de enviarlo,  
**Para** asegurarme de que mi pedido sea correcto y completo antes de confirmarlo.

**Detalles:**

- **Selección de Productos:**
  - **Menú del Grupo:** Mostrar el menú de productos disponibles para el grupo.
  - **Cantidad:** Permitir seleccionar la cantidad de cada producto deseado.

- **Resumen del Pedido:**
  - **Visualización:** Mostrar un resumen detallado del pedido con los productos seleccionados, cantidades y precios.
  - **Edición:** Opción para modificar las cantidades o eliminar productos antes de finalizar el pedido.

- **Proceso de Envío:**
  - **Confirmación:** Opción para confirmar el pedido después de revisar el resumen.
  - **Notificación:** El cliente recibe una notificación de confirmación del pedido y el tendero recibe una notificación de nuevo pedido.

---

# Historia de Usuario RF-008

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-008     | Notificación al tendero cuando el cliente envía un pedido, con detalles del grupo, productos y nombre del cliente | Tendero | Notificaciones de pedidos | @dianassanchez |

**Como** tendero,  
**Quiero** recibir una notificación cuando un cliente envíe un pedido,  
**Para** poder ver los detalles del pedido, incluyendo el grupo al que pertenece, los productos solicitados y el nombre del cliente.

**Detalles:**

- **Notificación en Tiempo Real:**
  - **Contenido:** Incluir detalles del grupo, productos solicitados y nombre del cliente en la notificación.
  - **Opciones:** Opción para marcar el pedido como 'Recibido' o 'Enviado'.

- **Acciones en Notificación:**
  - **Marcar como Recibido:** Cambia el estado del pedido a 'Recibido'.
  - **Marcar como Enviado:** Cambia el estado del pedido a 'Enviado' y notifica al cliente sobre el estado del pedido.

---

# Historia de Usuario RF-010

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-010     | El cliente puede ver el estado del pedido y recibir una notificación cuando esté listo | Cliente | Seguimiento de pedidos | @dianassanchez |

**Como** cliente,  
**Quiero** ver el estado de mi pedido y recibir una notificación cuando esté listo,  
**Para** saber cuándo puedo recoger o recibir mi pedido.

**Detalles:**

- **Visualización del Estado:**
  - **Estado del Pedido:** Mostrar el estado actual del pedido (por ejemplo, 'En proceso', 'Listo para recoger', 'Enviado') en la interfaz del cliente.

- **Notificación de Pedido Listo:**
  - **Envío de Notificación:** Enviar una notificación al cliente cuando el pedido esté listo para recoger o recibir.
  - **Contenido de la Notificación:** Incluir detalles sobre el estado del pedido y cualquier instrucción adicional si es necesario.

---

# Historia de Usuario RF-011

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-011     | El tendero y los miembros del grupo pueden visualizar un historial detallado de todos los pedidos realizados por el grupo | Tendero y Miembros del Grupo | Historial de pedidos | @dianassanchez |

**Como** tendero y miembros del grupo,  
**Queremos** visualizar un historial detallado de todos los pedidos realizados por el grupo,  
**Para** revisar la información de pedidos pasados, incluyendo fecha, productos, nombres de los clientes y estado de los pedidos.

**Detalles:**

- **Visualización del Historial:**
  - **Detalles:** Mostrar la fecha, productos, nombres de los clientes y estado de los pedidos en una lista detallada.
  - **Filtros:** Opciones para filtrar y buscar en el historial por fecha, estado del pedido, o nombre del cliente.

- **Interfaz de Usuario:**
  - **Lista de Pedidos:** Presentar el historial en un formato claro y accesible.
  - **Opciones de Búsqueda:** Facilitar la búsqueda y filtrado para navegar por el historial de manera efectiva.

---

# Historia de Usuario RF-012

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-012    | La aplicación identifica el número de rondas de pedidos solicitadas por cada integrante del grupo | Tendero y Miembros del Grupo | Seguimiento de pedidos | @dianassanchez |

**Como** tendero y miembros del grupo,  
**Queremos** ver cuántas rondas de pedidos ha realizado cada integrante del grupo,  
**Para** tener un seguimiento claro del historial de pedidos de cada miembro.

**Detalles:**

- **Número de Rondas de Pedidos:**
  - **Visualización:** Mostrar el número total de rondas de pedidos realizadas por cada miembro del grupo.
  - **Desglose:** Proporcionar detalles de cada ronda de pedido, incluyendo fecha y productos solicitados.

- **Interfaz de Usuario:**
  - **Reporte de Rondas de Pedidos:** Presentar la información de manera clara y ordenada.
  - **Opciones de Filtro y Búsqueda:** Facilitar la búsqueda y filtrado por miembro del grupo o fecha de pedido.


