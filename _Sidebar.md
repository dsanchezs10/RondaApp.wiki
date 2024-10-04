## Modelo Conceptual

1. [Enunciado Del Proyecto](https://github.com/dsanchezs10/RondaApp/wiki/Enunciado-del-proyecto)
2. [Modelo Conceptual](https://github.com/dsanchezs10/RondaApp/wiki/Modelo-Conceptual)

----
# Historia de usuarios

- [RF01 - Registro de Tendero](#rf01---registro-de-tendero)
- [RF02 - Creación y Gestión de Grupos](#rf02---creación-y-gestión-de-grupos)
- [RF03 - Gestión de Productos](#rf03---gestión-de-productos)
- [RF04 - Realización y Gestión de Pedidos](#rf04---realización-y-gestión-de-pedidos)
- [RF05 - Notificaciones en Tiempo Real](#rf05---notificaciones-en-tiempo-real)
- [RF06 - Historial de Pedidos por Grupo](#rf06---historial-de-pedidos-por-grupo)
- [RF07 - Cálculo del Valor Total](#rf07---cálculo-del-valor-total)
- [RF08 - Control de Rondas](#rf08---control-de-rondas)
- [RC01 - Registro de Cliente](#rc01---registro-de-cliente)
- [RC02 - Visualización de Productos](#rc02---visualización-de-productos)
- [RC03 - Realización de Pedidos](#rc03---realización-de-pedidos)
- [RC04 - Notificaciones sobre el Estado del Pedido](#rc04---notificaciones-sobre-el-estado-del-pedido)
- [RC05 - Historial de Pedidos y Cálculo de Costos](#rc05---historial-de-pedidos-y-cálculo-de-costos)

---
## Tenderos

### RF01 - Registro de Tendero
**Descripción:** Como tendero, quiero poder crear una cuenta proporcionando mi información básica (nombre, nombre del negocio, ubicación, correo electrónico y contraseña) para poder acceder y gestionar mi tienda.

**Criterios de Aceptación:**
- El tendero puede registrarse a través de un formulario que solicite el nombre, nombre del negocio, ubicación, correo y contraseña.
- La contraseña debe cumplir con los requisitos de seguridad (mínimo 8 caracteres, al menos un número y una letra mayúscula).
- Se envía un correo de confirmación para verificar la cuenta del tendero.

**Sprint Asociado:** Sprint 1

### RF02 - Creación y Gestión de Grupos
**Descripción:** Como tendero, quiero crear y administrar grupos de clientes, asignándoles un nombre único y generando un código QR para que los clientes se unan, de modo que pueda gestionar los pedidos de forma organizada.

**Criterios de Aceptación:**
- El tendero puede crear un grupo y asignarle un nombre único.
- Se genera un código QR automáticamente para que los clientes puedan unirse al grupo.
- El tendero puede editar el nombre del grupo y eliminar grupos existentes.
- Los clientes pueden unirse al grupo escaneando el código QR.

**Sprint Asociado:** Sprint 1

### RF03 - Gestión de Productos
**Descripción:** Como tendero, quiero poder agregar, editar o eliminar productos con información relevante como nombre, descripción, cantidad y precio, para mantener una lista actualizada de productos.

**Criterios de Aceptación:**
- El tendero puede agregar un nuevo producto proporcionando nombre, descripción, cantidad disponible y precio.
- El tendero puede editar o eliminar productos existentes.
- El sistema permite aplicar filtros por nombre, precio y categoría para facilitar la búsqueda de productos.

**Sprint Asociado:** Sprint 2

### RF04 - Realización y Gestión de Pedidos
**Descripción:** Como tendero, quiero recibir y gestionar los pedidos de mis clientes, actualizando su estado (solicitado, pendiente, cancelado, entregado) para asegurar que cada cliente reciba su pedido a tiempo.

**Criterios de Aceptación:**
- El tendero puede ver una lista de todos los pedidos recibidos en tiempo real.
- El tendero puede actualizar el estado del pedido y este cambio debe reflejarse en la app del cliente (solicitado, pendiente, cancelado, entregado).
- El tendero puede verificar que los pedidos sean enviados correctamente al cliente.

**Sprint Asociado:** Sprint 2

### RF05 - Notificaciones en Tiempo Real
**Descripción:** Como tendero, quiero recibir notificaciones en tiempo real sobre nuevos pedidos y actualizaciones de estado, para estar informado de los eventos que ocurren en mi tienda y gestionar los pedidos rápidamente.

**Criterios de Aceptación:**
- El tendero recibe una notificación cada vez que un cliente realiza un nuevo pedido.
- El tendero recibe una notificación cuando cambia el estado de un pedido (pendiente, cancelado, entregado).
- Las notificaciones deben aparecer en menos de 5 segundos tras el evento.

**Sprint Asociado:** Sprint 3

### RF06 - Historial de Pedidos por Grupo
**Descripción:** Como tendero, quiero poder consultar el historial de pedidos realizados por cada grupo de clientes, incluyendo detalles como productos solicitados, precios y estado del pedido, para calcular el monto total que debe pagar cada cliente.

**Criterios de Aceptación:**
- El tendero puede consultar el historial de todos los pedidos realizados por un grupo.
- El historial muestra detalles como los productos solicitados, sus precios y el estado de cada pedido.
- El sistema calcula automáticamente el monto total que debe pagar cada cliente y el total acumulado del grupo.

**Sprint Asociado:** Sprint 3

### RF07 - Cálculo del Valor Total
**Descripción:** Como tendero, quiero poder calcular el total del consumo individual y grupal de los pedidos realizados, para facilitar la creación de facturas y asegurarme de que los clientes paguen el monto correspondiente.

**Criterios de Aceptación:**
- El sistema calcula automáticamente el total individual de cada cliente dentro de un grupo.
- El sistema también calcula el total acumulado de todos los pedidos del grupo.
- Los totales calculados pueden ser exportados o mostrados en una vista resumida para facilitar la facturación.

**Sprint Asociado:** Sprint 4

### RF08 - Control de Rondas
**Descripción:** Como tendero, quiero poder rastrear cuántas rondas de pedidos ha solicitado cada cliente dentro de un grupo, para llevar un control preciso de los pedidos y gestionar mejor el servicio.

**Criterios de Aceptación:**
- El tendero puede ver cuántas rondas ha solicitado cada cliente dentro de un grupo.
- La información sobre las rondas solicitadas se actualiza en tiempo real.
- El tendero puede consultar el historial de rondas de cada cliente.

**Sprint Asociado:** Sprint 4

## Clientes

### RC01 - Registro de Cliente
**Descripción:** Como cliente, quiero poder unirme a un grupo escaneando un código QR proporcionado por el tendero e ingresar un nombre para ser identificado, para poder realizar mis pedidos fácilmente.

**Criterios de Aceptación:**
- El cliente puede unirse a un grupo escaneando un código QR con su dispositivo móvil.
- El sistema solicita al cliente ingresar un nombre para identificarse en el grupo.
- El cliente no puede unirse a un grupo con un nombre que ya esté en uso en ese grupo.

**Sprint Asociado:** Sprint 1

### RC02 - Visualización de Productos
**Descripción:** Como cliente, quiero poder visualizar el menú de productos disponibles en la tienda, con información como nombre, descripción, cantidad disponible y precio, para saber qué productos puedo pedir.

**Criterios de Aceptación:**
- El cliente puede ver el menú completo de productos disponibles con nombre, descripción, cantidad y precio.
- La información de los productos debe estar actualizada, reflejando la disponibilidad actual.

**Sprint Asociado:** Sprint 2

### RC03 - Realización de Pedidos
**Descripción:** Como cliente, quiero poder seleccionar productos del menú, especificar la cantidad y enviar mi pedido al tendero, para realizar mis pedidos de manera rápida y fácil.

**Criterios de Aceptación:**
- El cliente puede seleccionar productos del menú y especificar la cantidad deseada.
- El sistema calcula automáticamente el precio total del pedido.
- El cliente puede enviar el pedido al tendero con un solo clic, y recibir confirmación de que el pedido fue enviado.

**Sprint Asociado:** Sprint 2

### RC04 - Notificaciones sobre el Estado del Pedido
**Descripción:** Como cliente, quiero recibir notificaciones automáticas sobre el estado de mi pedido (lista, pendiente, cancelado, entregado) para estar informado de cuándo mi pedido estará listo para ser recogido o entregado.

**Criterios de Aceptación:**
- El cliente recibe una notificación automática cuando cambia el estado de su pedido (pendiente, cancelado, entregado).
- Las notificaciones deben aparecer en menos de 5 segundos desde que se realiza el cambio de estado.

**Sprint Asociado:** Sprint 3

### RC05 - Historial de Pedidos y Cálculo de Costos
**Descripción:** Como cliente, quiero poder consultar el historial de mis pedidos y ver los precios de cada uno, así como el total acumulado, para llevar un control de mi consumo y saber cuánto debo pagar.

**Criterios de Aceptación:**
- El cliente puede consultar el historial de todos los pedidos que ha realizado, con detalles de los productos y precios.
- El sistema muestra el total acumulado de todos los pedidos realizados.
- El cliente puede ver el total de las rondas solicitadas dentro del grupo y saber cuánto debe pagar.

**Sprint Asociado:** Sprint 3
--
## Análisis

1. [Requerimientos](https://github.com/dsanchezs10/RondaApp/wiki/Requerimiento)
2. [Historias de Usuario](https://github.com/dsanchezs10/RondaApp/wiki/Historias-de-Usuario-HU)

---

1. [Backlog](https://github.com/dsanchezs10/RondaApp/wiki/Backlog)
2. [Sprint](https://github.com/dsanchezs10/RondaApp/wiki/Sprint-1)
3. [Daily]()
