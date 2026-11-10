# Pantallas y flujo de navegación

La app tiene **8 pantallas**, navegadas con *React Navigation* (pila de pantallas). Las imágenes de esta página son capturas de la app instalada en un celular Android (APK v1.0.0).

## Flujo principal de navegación

```mermaid
flowchart LR
    cat["Catálogo<br/>(pantalla inicial)"]
    det["Detalle del producto"]
    car["Carrito"]
    chk["Finalizar compra<br/>(Checkout)"]
    ok["Pedido confirmado"]
    alog["Acceso administrador"]
    pan["Panel de administrador"]
    ped["Pedidos recibidos"]

    cat -- "toca un producto" --> det
    det -- "Agregar al carrito → Ver carrito" --> car
    cat -- "botón Carrito" --> car
    car -- "Continuar con la compra" --> chk
    chk -- "Confirmar pedido (201)" --> ok
    chk -. "Stock insuficiente (409) → Ver carrito" .-> car
    ok -- "Volver al catálogo" --> cat

    cat -- "botón Admin" --> alog
    alog -- "login correcto" --> pan
    cat -- "botón Panel (sesión activa)" --> pan
    pan -- "Ver pedidos recibidos" --> ped
```

- Los compradores recorren el camino de arriba (Catálogo → Detalle → Carrito → Checkout → Pedido confirmado) **sin iniciar sesión**.
- El administrador entra por el botón **Admin** del catálogo. Si tiene sesión activa, el botón dice **Panel**. Al entrar como administrador **no se muestra el carrito**.
- En **Pedido confirmado** no hay botón de volver: se regresa al catálogo con el botón de la pantalla, así no se puede reenviar el mismo pedido por error.

## Pantallas

### 1. Catálogo
Lista de productos con foto, nombre, categoría y precio. Tiene búsqueda por nombre y filtro por categoría. Los productos sin stock se ven atenuados con la etiqueta **Agotado**. Si la API no responde, muestra un mensaje de error con opción de reintentar (no se queda cargando).

![Catálogo](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/01-catalogo.png)

### 2. Detalle del producto
Foto grande, nombre, precio, categoría y unidades disponibles. Permite elegir cantidad y agregar al carrito, sin pasar del stock.

![Detalle del producto](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/02-detalle.png)

### 3. Carrito
Lista de productos con cantidades (+/−), botón **Quitar**, subtotal y total. Al abrirlo se sincroniza con el stock y los precios actuales y, si algo cambió, avisa con un mensaje azul. Tiene **Continuar con la compra** y **Vaciar carrito**.

![Carrito](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/03-carrito.png)

### 4. Finalizar compra (Checkout)
Formulario con nombre y teléfono, con validación en pantalla. Al confirmar se envía el pedido a la API. Protege contra doble toque y muestra una alerta si falta stock.

![Finalizar compra](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/04-checkout.png)

### 5. Pedido confirmado
Muestra el número de pedido y el total. El carrito queda vacío.

![Pedido confirmado](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/05-pedido-confirmado.png)

### 6. Acceso administrador
Formulario de correo y contraseña. Muestra el error de la API si las credenciales son incorrectas.

![Acceso administrador](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/06-admin-login.png)

### 7. Panel de administrador
Lista de productos con acciones para **crear, editar y eliminar**. Los campos de precio y stock solo aceptan números y la imagen se indica con una URL. Tiene el acceso a **Ver pedidos recibidos**.

![Panel de administrador](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/07-panel-admin.png)

### 8. Pedidos recibidos
Lista de los pedidos (del más reciente al más antiguo) con cliente, teléfono, total y los productos de cada uno.

![Pedidos recibidos](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/08-pedidos-recibidos.png)

## Decisiones de diseño

- **Color y botones:** un color principal azul (`#2563EB`) para las acciones, con botones de color y bordes redondeados para que se reconozcan fácilmente.
- **Imágenes con respaldo:** si una foto no carga, se muestra la inicial del producto en lugar de un espacio vacío.
- **Errores claros:** los mensajes de error de la API se traducen a textos que el comprador entiende.
- **Zonas seguras:** el carrito y las pantallas de administración respetan los bordes del celular (barra de navegación inferior), para que los botones no queden tapados.
