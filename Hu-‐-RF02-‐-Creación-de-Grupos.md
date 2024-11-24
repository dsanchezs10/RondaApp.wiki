## RF02 - Creación de Grupos

**Campo** | **Descripción**
--- | ---
**Descripción** | Como tendero, quiero poder crear, administrar y organizar grupos de clientes asignándoles un nombre y un código único (apodo), de modo que los clientes puedan unirse a los grupos utilizando el código y visualizar el nombre del grupo. Esto permitirá gestionar los pedidos de forma más eficiente y organizada.
**Criterios de Aceptación** | - El tendero puede crear un grupo con los campos obligatorios: Nombre del Grupo y Código del Grupo (Apodo).
- El tendero puede editar el nombre del grupo existente.
- El tendero puede eliminar grupos, siempre y cuando no tengan pedidos activos. Si existen pedidos activos, debe mostrarse un mensaje de error indicando que no es posible eliminar el grupo.
- El tendero puede asociar productos al grupo desde el módulo "Productos".
- El tendero puede visualizar, editar y eliminar productos de la lista asignada al grupo.
- Los clientes pueden unirse a un grupo proporcionando el Código del Grupo (Apodo) y visualizar el Nombre del Grupo junto con los productos asociados.