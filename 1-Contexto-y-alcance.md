# Contexto y alcance

## Contexto del problema

Muchos negocios pequeños de ropa, calzado y accesorios atienden a sus clientes por mensajes: el cliente pregunta qué hay, el comerciante responde con fotos, y el pedido se arma "a mano". Ese modo de trabajo tiene problemas conocidos:

- El cliente no ve en un solo lugar qué productos hay, cuánto cuestan y **cuántas unidades quedan**.
- El comerciante puede **vender algo que ya se agotó**, porque el inventario se lleva aparte.
- Los pedidos quedan dispersos en conversaciones, sin un registro ordenado.
- Atender cada consulta de forma manual consume tiempo.

**MiTienda** propone una app móvil donde el catálogo siempre está actualizado, el cliente arma su pedido solo y el sistema **descuenta el inventario automáticamente** al confirmar. El comerciante ve todos sus pedidos en un solo lugar.

## Usuario final

| Usuario | Quién es | Qué necesita |
|---|---|---|
| **Cliente (comprador)** | Cualquier persona que quiere comprar. No se registra ni inicia sesión. | Ver productos con foto y precio, saber si hay stock, armar el carrito y enviar su pedido con su nombre y teléfono. |
| **Administrador** | El dueño o encargado de la tienda. Tiene una cuenta con correo y contraseña. | Crear, editar y eliminar productos, controlar el stock y revisar los pedidos recibidos. |

## Caso de uso principal

**El cliente compra productos desde su celular.**

1. El cliente abre la app y ve el **catálogo** (puede buscar por nombre y filtrar por categoría).
2. Toca un producto para ver su **detalle** y lo agrega al **carrito**.
3. En el carrito revisa cantidades y total, y continúa con la compra.
4. En **Finalizar compra** escribe su nombre y su teléfono y confirma.
5. La API valida los datos, **verifica y descuenta el stock**, calcula el total con los precios reales y guarda el pedido.
6. La app muestra **"Pedido confirmado"** con el número de pedido y vacía el carrito.

Si algún producto ya no tiene suficiente stock, la API lo rechaza (error 409) y la app avisa al cliente, sin guardar nada.

El detalle de este flujo está en el [diagrama de secuencia](Diagramas#21-confirmar-un-pedido-flujo-principal).

## Alcance final

### Incluye

- Catálogo con foto, nombre, precio, categoría y stock; búsqueda por nombre y filtro por categoría; los productos sin stock se muestran como **Agotado**.
- Detalle de producto y carrito que se **conserva al cerrar la app**.
- Sincronización del carrito con el stock y los precios actuales cada vez que se abre.
- Pedido sin registro, con validaciones y manejo de errores (incluida la falta de conexión con la API).
- Acceso de administrador con correo y contraseña (contraseña guardada cifrada, sesión de 8 horas).
- Panel de administrador: crear, editar y eliminar productos, y ver los pedidos recibidos.
- API REST documentada, desplegada en la nube, con base de datos PostgreSQL.
- APK instalable en Android.

### No incluye (por ahora)

- Pagos en línea: el pedido se registra, pero el pago se acuerda directamente con la tienda.
- Cálculo ni gestión de envíos.
- Registro de compradores, historial de compras por cliente ni notificaciones.
- Subir fotos desde el celular: la imagen de un producto se indica con un enlace (URL).
- Versión para iPhone y publicación en tiendas de aplicaciones.
- Varios administradores o roles distintos al de administrador.

Estas mejoras están en el [Roadmap](7-Roadmap).

## Reglas de negocio

| N.º | Regla | Dónde se aplica |
|---|---|---|
| RN1 | El comprador **no necesita registrarse** para ver el catálogo ni para crear un pedido. | API y app |
| RN2 | Solo el **administrador** (token JWT con rol `ADMIN`) puede crear, editar y eliminar productos y ver los pedidos. | API (`requireAdmin`) |
| RN3 | No se puede agregar al carrito un producto agotado ni más unidades que el stock disponible. | App |
| RN4 | Un pedido exige: nombre de 2 a 100 caracteres, teléfono de 7 a 15 dígitos, de 1 a 50 productos y cantidades de 1 a 1000. | API y app |
| RN5 | El **total lo calcula el servidor** con los precios de la base de datos; el cliente nunca envía precios. | API |
| RN6 | Al confirmar, el **stock se descuenta dentro de una transacción**: si falta stock de algún producto, no se guarda el pedido ni se descuenta nada (error 409). | API |
| RN7 | El pedido conserva una **copia del nombre y del precio** de cada producto al momento de la compra. | API y base de datos |
| RN8 | La sesión del administrador **dura 8 horas**; al vencer, la app pide iniciar sesión de nuevo. | API y app |
| RN9 | El administrador no ve el carrito de compras. | App |
| RN10 | Todos los errores se responden con el formato `{ "code", "message" }` y la app los muestra de forma entendible. | API y app |
