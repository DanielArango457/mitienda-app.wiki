# Diagramas

Todos los diagramas corresponden al sistema desarrollado (app móvil, API y base de datos) y están escritos en Mermaid, que GitHub dibuja automáticamente.

## 1. Diagrama de casos de uso

El **cliente** compra sin registrarse. El **administrador** gestiona el catálogo y revisa los pedidos, y para eso debe iniciar sesión.

```mermaid
flowchart LR
    cliente(["👤 Cliente<br/>(sin registro)"])
    admin(["🛠️ Administrador"])

    cu1(["Ver catálogo"])
    cu2(["Ver detalle de producto"])
    cu3(["Agregar producto al carrito"])
    cu4(["Cambiar cantidad o quitar producto"])
    cu5(["Vaciar carrito"])
    cu6(["Confirmar pedido"])
    cu9(["Crear producto"])
    cu10(["Editar producto"])
    cu11(["Eliminar producto"])
    cu12(["Ver pedidos recibidos"])
    cu7(["Validar stock y calcular total"])
    cu8(["Iniciar sesión como administrador"])

    cliente --- cu1
    cliente --- cu2
    cliente --- cu3
    cliente --- cu4
    cliente --- cu5
    cliente --- cu6
    admin --- cu1
    admin --- cu9
    admin --- cu10
    admin --- cu11
    admin --- cu12

    cu6 -. "«include»" .-> cu7
    cu9 -. "«include»" .-> cu8
    cu10 -. "«include»" .-> cu8
    cu11 -. "«include»" .-> cu8
    cu12 -. "«include»" .-> cu8
```

## 2. Diagramas de secuencia

### 2.1 Confirmar un pedido (flujo principal)

El servidor valida los datos, descuenta el stock dentro de una transacción y calcula el total con los precios de la base de datos. Si algo falla, se revierte todo.

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant A as App móvil<br/>(CheckoutScreen)
    participant API as API Express<br/>(Render)
    participant S as PedidosService
    participant R as PedidosRepository
    participant DB as PostgreSQL<br/>(Neon)

    C->>A: Escribe nombre y teléfono y toca "Confirmar pedido"
    A->>A: Valida los campos en el celular
    A->>API: POST /api/v1/pedidos<br/>{cliente, telefono, items}
    API->>S: crearPedido(body)
    S->>S: Valida cuerpo, teléfono, items y cantidades
    alt Datos inválidos
        S-->>API: AppExeption (400)
        API-->>A: {code, message}
        A-->>C: Muestra el error
    else Datos válidos
        S->>R: crear(cliente, telefono, items)
        R->>DB: BEGIN (transacción)
        loop Por cada producto del pedido
            R->>DB: SELECT producto por id
            R->>DB: UPDATE stock = stock - cantidad<br/>WHERE stock >= cantidad
        end
        alt Producto inexistente o sin stock suficiente
            R->>DB: ROLLBACK
            R-->>API: AppExeption (404 o 409)
            API-->>A: {code: STOCK_INSUFICIENTE o PRODUCTO_NO_ENCONTRADO, message}
            A-->>C: Alerta con el motivo (si es stock: botón "Ver carrito")
        else Todo disponible
            R->>R: Calcula el total con los precios de la base de datos
            R->>DB: INSERT pedido e items
            R->>DB: COMMIT
            R-->>S: pedido creado
            S-->>API: pedido
            API-->>A: 201 Created {id, total, items...}
            A->>A: Vacía el carrito
            A-->>C: Pantalla "Pedido confirmado #id"
        end
    end
```

### 2.2 Inicio de sesión del administrador y creación de un producto

```mermaid
sequenceDiagram
    autonumber
    actor Ad as Administrador
    participant A as App móvil
    participant SS as SecureStore<br/>(celular)
    participant API as API Express<br/>(Render)
    participant DB as PostgreSQL<br/>(Neon)

    Ad->>A: Ingresa correo y contraseña
    A->>API: POST /api/v1/auth/login
    API->>DB: Busca el usuario por correo
    DB-->>API: usuario con password_hash
    API->>API: bcrypt.compare(contraseña, hash)
    alt Credenciales incorrectas
        API-->>A: 401 CREDENCIALES_INVALIDAS
        A-->>Ad: Muestra el error
    else Credenciales correctas
        API->>API: Firma JWT (rol ADMIN, 8 horas)
        API-->>A: 200 {token, usuario}
        A->>SS: Guarda el token
        A-->>Ad: Abre el Panel de administrador
    end

    Ad->>A: Guarda un producto nuevo
    A->>API: POST /api/v1/productos<br/>Authorization: Bearer token
    API->>API: requireAdmin: verifica firma, vigencia y rol
    alt Token faltante, inválido o vencido
        API-->>A: 401 TOKEN_REQUERIDO o TOKEN_INVALIDO
        A->>A: Cierra la sesión y pide iniciar sesión
    else Usuario sin rol ADMIN
        API-->>A: 403 PERMISO_DENEGADO
    else Token válido
        API->>API: Valida los datos del producto
        API->>DB: INSERT producto
        DB-->>API: producto creado
        API-->>A: 201 Created {producto}
        A-->>Ad: Producto agregado al catálogo
    end
```

## 3. Diagrama entidad-relación

Corresponde al esquema de Prisma (`prisma/schema.prisma`). `pedido_items` guarda una copia del nombre y del precio al momento de la compra, así los pedidos antiguos no cambian si el producto se edita o se elimina.

```mermaid
erDiagram
    PRODUCTOS ||--o{ PEDIDO_ITEMS : "aparece en (producto_id, SET NULL al eliminar)"
    PEDIDOS ||--|{ PEDIDO_ITEMS : "contiene (pedido_id, CASCADE al eliminar)"

    PRODUCTOS {
        int id PK "autoincremental"
        string nombre
        int precio "COP, sin decimales"
        string categoria
        int stock
        string imagen "URL, opcional"
    }

    PEDIDOS {
        int id PK "autoincremental"
        string cliente
        string telefono
        int total "calculado por el servidor"
        datetime creado_en
    }

    PEDIDO_ITEMS {
        int id PK "autoincremental"
        int pedido_id FK
        int producto_id FK "opcional, null si se elimina el producto"
        string nombre "copia al momento de la compra"
        int precio "copia al momento de la compra"
        int cantidad
    }

    USUARIOS {
        int id PK "autoincremental"
        string email UK
        string nombre
        string password_hash "bcrypt"
        string rol "ADMIN por defecto"
        datetime creado_en
    }
```

## 4. Diagrama de componentes

```mermaid
flowchart LR
    subgraph movil["📱 App móvil · React Native + Expo (TypeScript)"]
        direction TB
        pantallas["Pantallas<br/>Catálogo · Detalle · Carrito · Checkout<br/>Pedido confirmado · Admin"]
        nav["Navegación<br/>React Navigation"]
        ctx["Contextos<br/>AuthContext · CartContext"]
        serv["Servicios<br/>Axios · productos · pedidos · auth"]
        local[("Almacenamiento local<br/>AsyncStorage · SecureStore")]
        pantallas --> nav
        pantallas --> ctx
        pantallas --> serv
        ctx --> local
    end

    subgraph backend["☁️ API REST · Node.js + Express 5 (TypeScript) · Render"]
        direction TB
        mw["Middlewares<br/>CORS · JSON · requireAdmin (JWT) · errores"]
        rutas["Rutas /api/v1<br/>productos · auth · pedidos"]
        ctrl["Controladores"]
        svc["Servicios<br/>validaciones y reglas de negocio"]
        repo["Repositorios<br/>Prisma ORM + adaptador pg"]
        di["Awilix · inyección de dependencias"]
        log["Winston · registro de eventos"]
        mw --> rutas --> ctrl --> svc --> repo
        di -.-> ctrl
        svc -.-> log
    end

    subgraph datos["🗄️ Base de datos · Neon"]
        direction TB
        tablas[("PostgreSQL<br/>productos · pedidos<br/>pedido_items · usuarios")]
    end

    movil -- "HTTPS · JSON<br/>Bearer JWT" --> backend
    backend -- "SQL<br/>(Prisma)" --> datos
```

## 5. Diagrama de arquitectura (infraestructura en la nube)

```mermaid
flowchart LR
    dev["👩‍💻 Desarrollador<br/>VS Code · Git"]

    subgraph github["GitHub"]
        repoapi["Repositorio mitienda-api"]
        repoapp["Repositorio mitienda-app<br/>+ Release v1.0.0 (APK)"]
    end

    sonar["SonarQube Cloud<br/>análisis de calidad"]
    render["Render<br/>Web Service (API)"]
    neon[("Neon<br/>PostgreSQL")]
    eas["Expo EAS Build<br/>genera el APK"]
    celular["📱 Celular Android<br/>app MiTienda (APK)"]

    dev -- "push · Pull Request" --> repoapi
    dev -- "push · Pull Request" --> repoapp
    repoapi -- "Auto-Deploy al fusionar en main" --> render
    repoapi -. "análisis automático" .-> sonar
    repoapp -. "análisis automático" .-> sonar
    dev -- "eas build" --> eas
    repoapp -. "código fuente" .-> eas
    eas -- "APK" --> celular
    celular -- "HTTPS · JSON" --> render
    render -- "SQL (Prisma)" --> neon
```
