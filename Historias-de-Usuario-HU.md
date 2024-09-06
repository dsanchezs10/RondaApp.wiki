## Historia de Usuario RF-001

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

## Historia de Usuario RF-002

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

## Historia de Usuario RF-003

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

## Historia de Usuario RF-005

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

## Historia de Usuario RF-006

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
  - **Descripción del Producto:** Verificar que el texto ingresado sea relevante y se aplique correctamente en la búsqueda.
  - **Rango de Precio:** Validar que el rango de precios esté correctamente definido y sea lógico (mínimo ≤ máximo).

---

## Historia de Usuario RF-007

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-007     | El cliente selecciona productos del menú del grupo, especifica cantidades y revisa un resumen del pedido antes de enviarlo | Cliente | Realización de pedidos | @dianassanchez |

**Como** cliente,  
**Quiero** seleccionar productos del menú del grupo, especificar las cantidades deseadas y revisar un resumen del pedido antes de enviarlo,  
**Para** asegurarme de que mi pedido sea correcto y conforme a mis necesidades.

**Detalles:**

- **Interfaz de Selección:**
  - **Listado de Productos:** Visualizar todos los productos disponibles en el menú del grupo.
  - **Selección de Productos:** Marcar los productos que deseo y especificar la cantidad para cada uno.

- **Resumen del Pedido:**
  - **Revisión del Pedido:** Ver un resumen completo del pedido que incluya los productos seleccionados, cantidades, precios individuales y total parcial.
  - **Confirmación del Pedido:** Opción para revisar y confirmar el pedido antes de enviarlo.

- **Validaciones:**
  - **Selección Mínima:** Validar que al menos un producto haya sido seleccionado antes de permitir el envío del pedido.
  - **Total Parcial:** Mostrar el total parcial del pedido y los precios individuales de los productos para asegurar la transparencia.

- **Interfaz de Usuario:**
  - **Formulario de Selección:** Debe ser fácil de usar, con campos claros para seleccionar productos y especificar cantidades.
  - **Resumen Detallado:** Debe proporcionar una vista completa del pedido con todos los detalles necesarios antes de la confirmación final.

---

## Historia de Usuario RF-008

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-008     | El cliente envía el pedido al tendero y notifica al tendero con detalles del pedido | Cliente | Realización de pedidos | @dianassanchez |

**Como** cliente,  
**Quiero** enviar mi pedido al tendero,  
**Para** que mi solicitud sea procesada y gestionada, y que el tendero reciba una notificación con los detalles del pedido.

**Detalles:**

- **Proceso de Envío del Pedido:**
  - **Confirmación y Envío:** El cliente revisa el resumen del pedido y hace clic en el botón para enviar el pedido.
  - **Notificación al Cliente:** El cliente recibe una notificación de confirmación indicando que el pedido ha sido enviado con éxito.

- **Notificación al Tendero:**
  - **Contenido de la Notificación:** El tendero recibe una notificación en la aplicación que incluye:
    - Nombre del grupo que realizó el pedido.
    - Nombre del cliente que realizó el pedido.
    - Detalles de los productos y cantidades solicitadas.
    - Total del pedido.
  - **Acciones Disponibles:** El tendero puede revisar los detalles del pedido desde la notificación.

---

## Historia de Usuario RF-009

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-009     | Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido | Tendero | Notificaciones | @dianassanchez |

**Como** tendero,  
**Quiero** recibir notificaciones en tiempo real sobre nuevos pedidos,  
**Para** gestionar y procesar los pedidos de manera oportuna.

**Detalles:**

- **Sistema de Notificación:**
  - **Notificación instantánea** con detalles del nuevo pedido, incluyendo el nombre del grupo y el cliente que realizó el pedido.
  - **Al abrir la notificación,** se muestra una lista de productos solicitados.
  - **Opciones para marcar el pedido** como "Recibido" o "Enviado".
  - **Al seleccionar "Enviado",** el pedido se marca como despachado al cliente y se actualiza el estado del pedido.

---

## Historia de Usuario RF-010

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-010     | Notificaciones y visualización del estado del pedido al cliente cuando su pedido esté listo | Cliente | Notificaciones y seguimiento del estado del pedido | @dianassanchez |

**Como** cliente,  
**Quiero** recibir notificaciones cuando mi pedido esté listo y poder ver el estado del pedido,  
**Para** saber cuándo recoger o recibir mi pedido y seguir el progreso del mismo.

**Detalles:**

- **Sistema de Notificación:**
  - **Notificación al cliente** indicando que el pedido está listo.
  - **Instrucciones claras** para recoger o recibir el pedido, si es necesario.

- **Visualización del Estado del Pedido:**
  - **El cliente puede ver** el estado actual del pedido (e.g., "En preparación", "Listo para recoger", "Enviado").
  - **Se proporciona una sección** en la aplicación donde el cliente puede consultar el estado de todos sus pedidos actuales y pasados.

- **Interfaz de Usuario:**
  - **Notificación visible** y accesible desde la pantalla principal de la aplicación.
  - **Sección de "Mis Pedidos"** con información detallada sobre el estado y la historia de cada pedido.

---

## Historia de Usuario RF-011

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-011     | Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo | Tendero, Cliente | Historial de Pedidos del Grupo | @dianassanchez |

**Como** tendero o miembro del grupo,  
**Quiero** consultar un historial detallado de todos los pedidos realizados por el grupo,  
**Para** revisar y analizar la información de pedidos pasados, incluyendo los detalles de los pedidos y el estado de cada uno.

**Detalles:**

- **Historial Detallado:**
  - **Mostrar la fecha y hora** del pedido.
  - **Incluir una lista completa** de productos con sus precios.
  - **Mostrar el nombre del miembro** que realizó el pedido.
  - **Indicar el estado actual** del pedido (Pendiente, Enviado, Entregado).

- **Interfaz:**
  - **Mostrar el historial de pedidos** en una vista clara y organizada.
  - **Incluir filtros** para buscar por fecha, estado, o nombre del miembro.
  - **Permitir la búsqueda** por palabra clave en la descripción del producto.

##Historia de Usuario RF-012

Título: Control de Rondas de Pedidos por Integrante del Grupo

Como tendero o miembro del grupo,
Quiero poder ver cuántas rondas de pedidos ha solicitado cada integrante del grupo,
Para que pueda hacer un seguimiento del número de pedidos realizados y gestionar de manera efectiva la distribución y el control de las solicitudes de pedidos.

Criterios de Aceptación:

Registro de Rondas:

La aplicación debe registrar cada ronda de pedidos realizada por los miembros del grupo de forma precisa.
Visualización de Rondas:

El tendero debe tener acceso a una vista consolidada del número de rondas de pedidos realizadas por cada miembro del grupo.
Los miembros del grupo deben poder ver el historial de sus propias rondas de pedidos.
Detalles y Filtros:

La información debe incluir detalles como la fecha del pedido y la cantidad de productos solicitados.
Debe haber opciones para filtrar y buscar rondas de pedidos por miembro, fecha y estado.
Notificaciones:

Se deben enviar notificaciones relevantes sobre el historial de rondas de pedidos a los usuarios cuando se produzcan cambios importantes
