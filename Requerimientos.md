
# Requerimientos Funcionales

## Requerimiento RF-001

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-001     | Registro único con información básica (nombre del negocio, ubicación, correo electrónico, contraseña) | Tendero | Registro | @dianassanchez |

**Requisitos:**

- **Formulario de Registro:**
  - Debe haber un formulario de registro con campos obligatorios para:
    - Nombre del Negocio
    - Ubicación
    - Correo Electrónico
    - Contraseña
  - La contraseña debe cumplir con los siguientes requisitos de seguridad:
    - Mínimo de 8 caracteres.
    - Al menos una letra mayúscula.
    - Al menos una letra minúscula.
    - Al menos un número.
    - Al menos un carácter especial.

- **Proceso de Registro:**
  - El tendero completa y envía el formulario de registro.
  - La aplicación debe enviar un correo electrónico de verificación a la dirección proporcionada.
  - El tendero debe verificar su dirección de correo electrónico mediante un enlace de confirmación.
  - Una vez confirmado, el tendero puede acceder a la aplicación con sus credenciales.

- **Confirmación y Acceso:**
  - La aplicación debe proporcionar una confirmación de registro exitoso.
  - Debe ofrecer una guía para acceder al panel de gestión tras la confirmación del correo electrónico.

---

## Requerimiento RF-002

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-002     | Registro simple a través del código de invitación generado por el tendero | Cliente | Registro | @dianassanchez |

**Requisitos:**

- **Opción de Escanear Código de Invitación:**
  - Descripción: Debe haber una opción en la aplicación para abrir la cámara del dispositivo y escanear el código de invitación generado por el tendero.
  - Validación: La aplicación debe interpretar correctamente el código escaneado y verificar su validez.

- **Campo para Nombre:**
  - Descripción: Debe haber un campo para ingresar el nombre completo del cliente después de escanear el código.
  - Validación: El campo del nombre debe ser obligatorio y no puede estar vacío.

- **Proceso de Registro:**
  - Descarga y Apertura de la Aplicación: El cliente descarga la aplicación y la abre.
  - Escaneo del Código de Invitación: El cliente utiliza la opción para abrir la cámara y escanear el código de invitación.
  - Ingreso del Nombre: El cliente proporciona su nombre completo en el campo correspondiente.
  - Validación del Código: La aplicación valida el código de invitación. Si es válido, se completa el registro automáticamente.
  - Confirmación de Registro: No se requiere una confirmación adicional por correo electrónico; el registro se completa en el momento en que el código es validado correctamente.

- **Interfaz de Usuario:**
  - Formulario de Registro Simple: La interfaz debe incluir una opción clara para escanear el código y un campo para ingresar el nombre.
  - Mensajes de Error: Mostrar mensajes de error claros si el código de invitación es inválido, si el campo del nombre está vacío o si ocurre algún problema durante el escaneo.

---

## Requerimiento RF-003

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-003     | El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación en formato QR | Tendero | Creación y gestión de grupos | @dianassanchez |

**Requisitos:**

- **Formulario para Crear un Grupo:**
  - Descripción: Debe haber un formulario para que el tendero ingrese el nombre del grupo.
  - Validación: El nombre del grupo debe ser único y no puede estar vacío.

- **Generación Automática de Código QR:**
  - Descripción: Al crear el grupo, la aplicación debe generar automáticamente un código de invitación en formato QR.
  - Validación: El código QR debe ser único y asociado correctamente al grupo.

- **Gestión del Código QR:**
  - Descripción: El tendero debe poder visualizar, copiar y regenerar el código QR.
  - Validación: La aplicación debe permitir la eliminación del grupo y la desactivación del código QR.

---

## Requerimiento RF-005

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-005     | El tendero puede agregar, editar y eliminar productos de su menú, y compartir la lista completa de productos con los grupos creados | Tendero | Gestión de productos | @dianassanchez |

**Requisitos:**

- **Formulario para Agregar Producto:**
  - Descripción: Campo para ingresar nombre, descripción y precio del producto.
  - Validación: Asegurar que el nombre y la descripción no estén vacíos, y que el precio sea un valor numérico positivo.

- **Formulario para Editar Producto:**
  - Descripción: Campos prellenados con la información actual del producto para modificar nombre, descripción y precio.
  - Validación: Verificar que los datos editados sean correctos y completos.

- **Formulario para Eliminar Producto:**
  - Descripción: Opción para eliminar un producto con confirmación previa para evitar eliminaciones accidentales.

- **Módulo de Compartición de Lista de Productos:**
  - Descripción: Opción para seleccionar grupos con los que compartir la lista completa de productos.
  - Validación: Confirmar que la lista de productos se actualice correctamente en los menús de los grupos seleccionados.

---

## Requerimiento RF-006

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-006     | Filtro para facilitar la búsqueda de productos en el menú del tendero | Tendero | Gestión de productos | @dianassanchez |

**Requisitos:**

- **Campos de Filtro:**
  - **Filtro por Nombre del Producto:**
    - Descripción: Campo de texto para ingresar el nombre del producto.
    - Validación: El campo debe permitir coincidencias parciales y ser sensible a mayúsculas y minúsculas.
  - **Filtro por Descripción del Producto:**
    - Descripción: Campo de texto para ingresar términos de la descripción del producto.
    - Validación: El campo debe permitir coincidencias parciales y ser sensible a mayúsculas y minúsculas.
  - **Filtro por Rango de Precio:**
    - Descripción: Campos para ingresar el precio mínimo y máximo.
    - Validación: Asegurarse de que el precio mínimo no sea mayor que el precio máximo y que ambos sean valores numéricos positivos.

- **Actualización en Tiempo Real:**
  - Descripción: Los resultados deben actualizarse automáticamente a medida que se aplican o cambian los filtros.
  - Validación: Verificar que los resultados reflejen los filtros aplicados sin necesidad de recargar la página.

- **Opción para Restablecer Filtros:**
  - Descripción: Un botón para eliminar todos los filtros aplicados y volver a mostrar la lista completa de productos.
  - Validación: Asegurarse de que el botón restablezca todos los campos de filtro y actualice la lista de productos.

- **Visualización de Resultados:**
  - Descripción: Los productos filtrados deben mostrarse de manera clara y ordenada, con la opción de ver detalles adicionales.
  - Validación: Asegurarse de que la visualización sea intuitiva y que los detalles del producto sean accesibles desde los resultados filtrados.

---

## Requerimiento RF-007

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-007     | El cliente selecciona productos del menú del grupo, especifica cantidades y revisa un resumen del pedido antes de enviarlo | Cliente | Realización de pedidos | @dianassanchez |

**Requisitos:**

- **Listado de Productos:**
  - Descripción: Mostrar una lista de productos disponibles en el menú del grupo.
  - Opciones: Permitir al cliente seleccionar productos y especificar cantidades para cada uno.

- **Resumen del Pedido:**
  - Descripción: Mostrar un resumen del pedido antes de enviarlo.
  - Detalles: Incluir la lista de productos seleccionados, cantidades, precios individuales y total parcial del pedido.

- **Validaciones:**
  - **Selección Mínima:** Asegurarse de que el cliente seleccione al menos un producto antes de proceder.
  - **Total Parcial:** Mostrar claramente el total parcial del pedido y los precios de los productos seleccionados.

- **Interfaz de Usuario:**
  - **Formulario de Selección:** Listado claro de productos con campos para especificar cantidades.
  - **Resumen del Pedido:** Interfaz intuitiva para revisar el pedido antes de enviarlo, con detalles claros sobre los productos y costos.

---

## Requerimiento RF-008

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-008     | El cliente envía el pedido al tendero y se notifica al tendero con los detalles del pedido | Cliente | Realización de pedidos | @dianassanchez |

**Requisitos:**

- **Botón para Enviar el Pedido:**
  - Descripción: Debe haber un botón en la interfaz del cliente para confirmar y enviar el pedido.
  - Validación: Asegurarse de que todos los productos seleccionados y las cantidades sean correctas antes del envío.

- **Confirmación de Envío del Pedido:**
  - Descripción: El cliente recibe una confirmación de que el pedido ha sido enviado con éxito.
  - Interfaz: Mensaje de confirmación en la aplicación.

- **Notificación al Tendero:**
  - **Contenido:**
    - Nombre del grupo que realizó el pedido.
    - Nombre del cliente que hizo la solicitud.
    - Lista de productos solicitados y cantidades.
    - Total del pedido.
  - **Interfaz:**
    - Notificación en la aplicación con opciones para revisar detalles completos del pedido.

---

## Requerimiento RF-009

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-009     | Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido | Tendero | Notificaciones | @dianassanchez |

**Requisitos:**

- **Sistema de Notificación:**
  - Notificación instantánea con detalles del nuevo pedido.
  - Información incluida: nombre del grupo, nombre del cliente, y lista de productos solicitados.
  - Al abrir la notificación, debe mostrar una vista detallada del pedido con:
    - **Opciones para Marcar el Pedido:**
      - Marcar el pedido como "Recibido".
      - Marcar el pedido como "Enviado" (despachar el pedido al cliente).
    - **Opción de Observaciones:**
      - Campo para agregar observaciones sobre productos no disponibles.
      - Las observaciones deben ser visibles para el cliente en el estado del pedido.
      - Permitir al tendero ingresar detalles como alternativas disponibles o razones de falta del producto.
    - **Actualización del estado del pedido** en el sistema al seleccionar "Enviado".

---

## Requerimiento RF-010

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-010     | Notificaciones al cliente cuando su pedido esté listo y la posibilidad de visualizar el estado del pedido | Cliente | Notificaciones y seguimiento del estado del pedido | @dianassanchez |

**Requisitos:**

- **Notificación de Pedido Listo:**
  - El cliente recibe una notificación cuando el pedido está listo.
  - La notificación incluye instrucciones para recoger o recibir el pedido, si es necesario.

- **Visualización del Estado del Pedido:**
  - El cliente puede consultar el estado del pedido a través de una sección dedicada en la aplicación.
  - La sección de "Mis Pedidos" muestra el estado actual del pedido y el historial de pedidos anteriores.

- **Interfaz de Usuario:**
  - Notificación visible y accesible desde la pantalla principal de la aplicación.
  - Sección de "Mis Pedidos" con información detallada sobre el estado y la historia de cada pedido.

---

## Requerimiento RF-011

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-011     | Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo | Tendero, Cliente | Historial de Pedidos del Grupo | @dianassanchez |

**Requisitos:**

- **Visualización del Historial:**
  - Mostrar un historial de pedidos que incluya:
    - Fecha y hora del pedido.
    - Lista completa de productos con precios.
    - Nombre del miembro que realizó el pedido.
    - Estado del pedido.

- **Filtros y Búsqueda:**
  - Implementar filtros para buscar por fecha, estado, o nombre del miembro.
  - Incluir una opción de búsqueda por palabra clave en la descripción del producto.

---

## Requerimiento RF-012

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-012     | La aplicación debe identificar y mostrar cuántas rondas de pedidos ha solicitado cada integrante del grupo. | Tendero, Cliente | Control de Rondas | @dianassanchez |

**Requisitos:**

- **Registro de Rondas de Pedidos:**
  - **Descripción:** La aplicación debe registrar cada ronda de pedidos realizada por cada miembro del grupo.
  - **Validación:** Cada ronda de pedidos debe estar correctamente asociada al miembro del grupo que la realizó.

- **Visualización de Rondas:**
  - **Descripción:** La aplicación debe proporcionar una interfaz para que tanto el tendero como los miembros del grupo puedan visualizar el número de rondas de pedidos realizadas por cada integrante.
  - **Interfaz:**
    - **Para el Tendero:** Un panel de control accesible desde el perfil del tendero o un módulo de gestión, mostrando un resumen del número de rondas realizadas por cada miembro del grupo.
    - **Para los Miembros del Grupo:** Una sección dentro de la interfaz de usuario donde cada miembro pueda ver el historial de sus propias rondas de pedidos.

- **Detalles de Rondas:**
  - **Descripción:** Mostrar detalles relevantes para cada ronda de pedidos, incluyendo la fecha del pedido y la cantidad de productos solicitados.
  - **Validación:** Los detalles deben ser precisos y actualizados en tiempo real.

- **Filtros y Búsqueda:**
  - **Descripción:** Implementar filtros y opciones de búsqueda para facilitar la consulta del historial de rondas de pedidos.
  - **Filtros Disponibles:**
    - Por miembro del grupo.
    - Por fecha de pedido.
    - Por estado del pedido.
  - **Validación:** Asegurarse de que los filtros y la búsqueda proporcionen resultados precisos sin necesidad de recargar la página.

- **Notificaciones:**
  - **Descripción:** Enviar notificaciones al tendero y a los miembros del grupo si hay cambios importantes en el historial de pedidos o si se alcanza un límite de rondas de pedidos.
  - **Interfaz:** Las notificaciones deben ser visibles en la aplicación y contener toda la información relevante sobre las rondas de pedidos.
  - **Validación:** Las notificaciones deben ser claras, oportunas y reflejar la información actualizada sobre las rondas de pedidos.

- **Interfaz de Usuario:**
  - **Para el Tendero:**
    - **Panel de Control:** Una vista consolidada del historial de pedidos de todos los miembros del grupo, mostrando el número de rondas realizadas por cada uno.
    - **Accesibilidad:** Desde el panel de gestión del tendero, debe ser fácil acceder a los detalles de cada ronda y realizar acciones relacionadas con la gestión de pedidos.
  - **Para los Miembros del Grupo:**
    - **Perfil del Usuario:** Una sección en el perfil del miembro que muestre el número total de rondas de pedidos solicitadas y permita ver detalles adicionales.
    - **Visualización Clara:** La interfaz debe ser intuitiva y permitir a los miembros del grupo consultar fácilmente su historial de pedidos.
