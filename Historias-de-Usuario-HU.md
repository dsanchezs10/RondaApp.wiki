# Historias de Usuario

## Historia de Usuario RF-001
**Código:** RF-001  
**Descripción:** Registro único con información básica (nombre del negocio, ubicación, correo electrónico, contraseña)  
**Usuario:** Tendero  
**Funcional:** Registro  
**Rol:** @dianassanchez  

**Como** tendero,  
**Quiero** registrar una cuenta en la aplicación proporcionando con el nombre del negocio, ubicación, correo electrónico y contraseña,  
**Para** poder gestionar grupos, productos y pedidos en la plataforma.  

**Detalles:**
- **Formulario de Registro:**
  - Campos obligatorios: Nombre, Negocio, Ubicación, Correo Electrónico, Contraseña.
  - El correo electrónico debe ser único y válido.
  - La contraseña debe cumplir con los requisitos de seguridad (mínimo 8 caracteres, al menos una letra mayúscula, una letra minúscula, un número y un carácter especial).
- **Proceso de Registro:**
  - El tendero completa el formulario y envía la solicitud de registro.
  - Se envía un correo electrónico de verificación al correo proporcionado.
  - El tendero debe confirmar su cuenta a través del enlace enviado por correo.

---

## Historia de Usuario RF-002

| **Código** | **Descripción** | **Usuario** | **Funcional** | **Rol** |
|------------|-----------------|-------------|---------------|---------|
| RF-002     | Registro simple solo se registra a través del código compartido por el tendero | Cliente | Registro | @dianassanchez |

### Como cliente,
Quiero registrarme en la aplicación ingresando un código de invitación proporcionado por el tendero y mi nombre,
Para unirme al grupo del tendero y comenzar a realizar pedidos.

### Detalles:

- **Formulario de Registro:**
  - **Campo para Código de Invitación:** Debe haber un campo para ingresar el código de invitación proporcionado por el tendero.
  - **Campo para Nombre:** Debe haber un campo para ingresar mi nombre completo.

- **Proceso de Registro:**
  - **Ingreso del Código de Invitación:** Abro la aplicación y entro el código de invitación en el campo designado.
  - **Ingreso del Nombre:** Ingreso mi nombre completo en el campo correspondiente.
  - **Validación del Código:** La aplicación verifica que el código de invitación sea válido.
  - **Confirmación de Registro:** Si el código es válido, mi registro se completa automáticamente.

- **Validaciones:**
  - **Código de Invitación:** La aplicación debe validar el código y mostrar un mensaje de error si el código es inválido o ha expirado.
  - **Nombre:** Verificar que el campo del nombre no esté vacío.

- **Interfaz de Usuario:**
  - **Formulario Intuitivo:** El formulario debe ser sencillo y fácil de usar, con instrucciones claras sobre el ingreso del código de invitación y del nombre.

---

## Historia de Usuario RF-003
**Código:** RF-003  
**Descripción:** El tendero puede crear grupos, asignarles un nombre único y generar un código de invitación  
**Usuario:** Tendero  
**Funcional:** Creación y gestión de grupos  
**Rol:** @dianassanchez  

**Como** tendero,  
**Quiero** crear grupos con un nombre único y un código de invitación,  
**Para** que los clientes puedan unirse a estos grupos y participar en los pedidos.  

**Detalles:**
- **Formulario de Creación de Grupo:**
  - Campo obligatorio: Nombre del grupo.
  - La aplicación genera un código de invitación único al crear el grupo.
- **Gestión del Grupo:**
  - El tendero puede visualizar y copiar el código de invitación.
  - Puede editar el nombre del grupo y regenerar un nuevo código si es necesario.
  - El tendero también puede eliminar el grupo si ya no es necesario.

---

## Historia de Usuario RF-004
**Código:** RF-004  
**Descripción:** Los clientes pueden unirse a un grupo utilizando el código de invitación  
**Usuario:** Cliente  
**Funcional:** Creación y gestión de grupos  
**Rol:** @dianassanchez  

**Como** cliente,  
**Quiero** unirme a un grupo utilizando el código de invitación proporcionado,  
**Para** poder participar en los pedidos del grupo y ver el menú.  

**Detalles:**
- **Formulario de Unión al Grupo:**
  - Ingreso del código de invitación recibido.
  - Confirmación de la unión al grupo.
- **Validaciones:**
  - La aplicación verifica la validez del código de invitación.
  - El cliente recibe una confirmación de que se ha unido al grupo.

---

## Historia de Usuario RF-005
**Código:** RF-005  
**Descripción:** El tendero puede agregar, editar y eliminar productos de su menú, incluyendo nombre, descripción, precio  
**Usuario:** Tendero  
**Funcional:** Gestión de productos  
**Rol:** @dianassanchez  

**Como** tendero,  
**Quiero** gestionar los productos en mi menú agregando, editando o eliminando productos,  
**Para** mantener mi oferta actualizada y disponible para los clientes.  

**Detalles:**
- **Gestión de Productos:**
  - **Agregar Producto:** Ingresar nombre, descripción y precio del producto.
  - **Editar Producto:** Modificar nombre, descripción y precio de un producto existente.
  - **Eliminar Producto:** Eliminar un producto del menú.
- **Validaciones:**
  - Asegurarse de que el nombre y la descripción del producto no estén vacíos.
  - Verificar que el precio sea un valor numérico positivo.

---

## Historia de Usuario RF-006
**Código:** RF-006  
**Descripción:** Filtro para facilitar la búsqueda de productos  
**Usuario:** Tendero  
**Funcional:** Gestión de productos  
**Rol:** @dianassanchez  

**Como** tendero,  
**Quiero** utilizar filtros para buscar productos en mi menú,  
**Para** encontrar y gestionar productos de manera más eficiente.  

**Detalles:**
- **Opciones de Filtro:**
  - Filtrar por nombre del producto.
  - Filtrar por descripción del producto.
  - Filtrar por rango de precio.
- **Interfaz:**
  - Los resultados se actualizan en tiempo real a medida que se aplican los filtros.
  - Opción para restablecer todos los filtros aplicados.

---

## Historia de Usuario RF-007
**Código:** RF-007  
**Descripción:** El cliente selecciona los productos del menú del grupo  
**Usuario:** Cliente  
**Funcional:** Realización de pedidos  
**Rol:** @dianassanchez  

**Como** cliente,  
**Quiero** seleccionar productos del menú del grupo,  
**Para** realizar un pedido de los productos que deseo.  

**Detalles:**
- **Interfaz de Selección:**
  - Listado de productos con opciones para seleccionar y especificar cantidades.
  - Resumen del pedido antes de enviarlo.
- **Validaciones:**
  - Asegurarse de que el cliente seleccione al menos un producto.
  - Mostrar precios y total parcial del pedido.

---

## Historia de Usuario RF-008
**Código:** RF-008  
**Descripción:** El cliente envía el pedido al tendero  
**Usuario:** Cliente  
**Funcional:** Realización de pedidos  
**Rol:** @dianassanchez  

**Como** cliente,  
**Quiero** enviar mi pedido al tendero,  
**Para** que mi solicitud sea procesada y gestionada.  

**Detalles:**
- **Proceso de Envío del Pedido:**
  - Confirmar y enviar el pedido.
  - El cliente recibe una notificación de que el pedido ha sido enviado.
- **Notificaciones:**
  - El cliente recibe una confirmación de que el pedido ha sido enviado con éxito.

---

## Historia de Usuario RF-009
**Código:** RF-009  
**Descripción:** Notificaciones en tiempo real al tendero cuando se realiza un nuevo pedido  
**Usuario:** Tendero  
**Funcional:** Notificaciones  
**Rol:** @dianassanchez  

**Como** tendero,  
**Quiero** recibir notificaciones en tiempo real sobre nuevos pedidos,  
**Para** gestionar y procesar los pedidos de manera oportuna.  

**Detalles:**
- **Sistema de Notificación:**
  - Notificación instantánea con detalles del nuevo pedido.
  - Opción para ver los detalles completos del pedido desde la notificación.

---

## Historia de Usuario RF-010
**Código:** RF-010  
**Descripción:** Notificaciones al cliente cuando su pedido esté listo  
**Usuario:** Cliente  
**Funcional:** Notificaciones  
**Rol:** @dianassanchez  

**Como** cliente,  
**Quiero** recibir una notificación cuando mi pedido esté listo,  
**Para** saber cuándo recoger o recibir mi pedido.  

**Detalles:**
- **Sistema de Notificación:**
  - Notificación al cliente indicando que el pedido está listo.
  - Instrucciones para recoger o recibir el pedido, si es necesario.

---

## Historia de Usuario RF-011
**Código:** RF-011  
**Descripción:** Permitir al tendero y a los miembros del grupo visualizar un historial detallado de todos los pedidos realizados por el grupo  
**Usuario:** Tendero, Cliente  
**Funcional:** Historial de Pedidos del Grupo  
**Rol:** @dianassanchez  

**Como** tendero o miembro del grupo,  
**Quiero** consultar un historial detallado de todos los pedidos realizados por el grupo,  
**Para** revisar y analizar la información de pedidos pasados.  

**Detalles:**
- **Historial Detallado:**
  - Mostrar fecha y hora del pedido.
  - Lista completa de productos con precios.
  - Nombre del miembro que realizó el pedido.
  - Estado del pedido.
