# API REST

La API está desarrollada con **Node.js, Express 5 y TypeScript**, con una arquitectura por capas:

`Ruta → Controlador → Servicio → Repositorio → Prisma → PostgreSQL`

- **Base URL (producción):** `https://mitienda-api-5561.onrender.com/api/v1`
- **Base URL (local):** `http://localhost:3000/api/v1`
- **Formato:** JSON.
- **Especificación completa (OpenAPI 3.0):** [`docs/openapi.yaml`](https://github.com/DanielArango457/mitienda-api/blob/main/docs/openapi.yaml)

> En producción, la primera petición puede tardar hasta 1 minuto si el servicio estaba dormido (plan gratuito de Render).

## Cómo ver la documentación interactiva

**Opción A: Swagger Editor**

1. Entra a https://editor.swagger.io
2. Menú **File → Import URL**.
3. Pega: `https://raw.githubusercontent.com/DanielArango457/mitienda-api/main/docs/openapi.yaml`
4. A la derecha aparece la documentación; se puede probar cada endpoint con **Try it out**.

**Opción B: Postman**

1. En Postman toca **Import**.
2. Elige **Link** y pega la misma dirección anterior.
3. Postman crea la colección con todos los endpoints.

## Autenticación y roles

- Los compradores **no inician sesión**: consultar productos y crear pedidos es público.
- El administrador inicia sesión en `POST /auth/login` y recibe un **token JWT** que dura 8 horas.
- Las rutas de administración exigen la cabecera:

```
Authorization: Bearer <token>
```

- Las contraseñas se guardan **cifradas con bcrypt**. Nunca se guardan ni se devuelven en texto plano.

## Endpoints

| Método | Ruta | Acceso | Descripción | Respuestas |
|---|---|---|---|---|
| GET | `/productos` | Público | Lista todos los productos | 200 |
| GET | `/productos/{id}` | Público | Obtiene un producto | 200, 400, 404 |
| POST | `/productos` | Administrador | Crea un producto | 201, 400, 401, 403 |
| PUT | `/productos/{id}` | Administrador | Actualiza campos de un producto | 200, 400, 401, 403, 404 |
| DELETE | `/productos/{id}` | Administrador | Elimina un producto | 204, 400, 401, 403, 404 |
| POST | `/auth/login` | Público | Inicia sesión y devuelve el token | 200, 400, 401 |
| POST | `/pedidos` | Público | Crea un pedido (valida y descuenta stock) | 201, 400, 404, 409 |
| GET | `/pedidos` | Administrador | Lista los pedidos recibidos | 200, 401, 403 |

## Ejemplos

**Crear un pedido** (`POST /pedidos`, sin token):

```json
{
  "cliente": "Ana Gómez",
  "telefono": "300 123 4567",
  "items": [
    { "productoId": 1, "cantidad": 2 },
    { "productoId": 7, "cantidad": 1 }
  ]
}
```

Respuesta `201 Created`: el pedido con su `id`, el `total` calculado por el servidor y sus `items`.

**Iniciar sesión** (`POST /auth/login`):

```json
{ "email": "admin@mitienda.com", "password": "********" }
```

Respuesta `200 OK`: `{ "token": "...", "usuario": { "id", "nombre", "email", "rol" } }`.

## Formato de errores

Todos los errores responden así:

```json
{ "code": "STOCK_INSUFICIENTE", "message": "No hay suficiente stock de 'Mochila urbana' (disponible: 2)" }
```

| Código HTTP | Códigos de error |
|---|---|
| 400 | `ID_INVALIDO`, `CUERPO_INVALIDO`, `CUERPO_VACIO`, `CAMPO_NO_PERMITIDO`, `JSON_INVALIDO`, `NOMBRE_INVALIDO`, `CATEGORIA_INVALIDO`, `PRECIO_INVALIDO`, `STOCK_INVALIDO`, `IMAGEN_INVALIDO`, `EMAIL_INVALIDO`, `PASSWORD_INVALIDO`, `CLIENTE_INVALIDO`, `TELEFONO_INVALIDO`, `ITEMS_INVALIDO`, `PEDIDO_VACIO`, `ITEM_INVALIDO`, `CANTIDAD_INVALIDA`, `TOTAL_INVALIDO` |
| 401 | `CREDENCIALES_INVALIDAS`, `TOKEN_REQUERIDO`, `TOKEN_INVALIDO` |
| 403 | `PERMISO_DENEGADO` |
| 404 | `PRODUCTO_NO_ENCONTRADO`, `RUTA_NO_ENCONTRADA` |
| 409 | `STOCK_INSUFICIENTE` |
| 500 | `INTERNAL_SERVER_ERROR` |

## Validaciones principales

- **Productos:** `nombre` y `categoria` son texto no vacío; `precio` y `stock` son enteros de 0 a 2147483647; `imagen` es opcional y debe ser una URL `http://` o `https://` de hasta 500 caracteres. No se aceptan campos desconocidos (incluido `id`).
- **Pedidos:** `cliente` de 2 a 100 caracteres; `telefono` de 7 a 15 dígitos (admite `+`, espacios y guiones); de 1 a 50 productos con cantidad de 1 a 1000. Si un producto se repite, las cantidades se suman.

## Pruebas rápidas desde la terminal

```
curl https://mitienda-api-5561.onrender.com/api/v1/productos
```

Debe devolver la lista de 12 productos en formato JSON.
