# Calidad y seguridad

## Análisis de calidad con SonarQube Cloud

Los dos repositorios (`mitienda-api` y `mitienda-app`) están conectados a **SonarQube Cloud**, que analiza el código de la rama `main` cada vez que se fusiona un cambio. Revisa errores (*bugs*), vulnerabilidades, puntos de seguridad a revisar (*hotspots*), código difícil de mantener (*code smells*) y duplicación.

### Resultado final

| | Quality gate | Seguridad | Fiabilidad | Mantenibilidad | Hotspots revisados | Duplicación |
|---|---|---|---|---|---|---|
| **mitienda-api** (743 líneas de código) | **Passed** | A | A | A | 100 % | 0,0 % |
| **mitienda-app** (2,8 mil líneas de código) | **Passed** | A | A | A | 100 % | 0,0 % |

(A es la mejor calificación posible. El *quality gate* es el conjunto de condiciones mínimas de calidad que debe cumplir el proyecto.)

![Resumen de proyectos en SonarQube Cloud](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/sonar-resumen.png)

![mitienda-api en SonarQube Cloud](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/sonar-api.png)

![mitienda-app en SonarQube Cloud](https://raw.githubusercontent.com/wiki/DanielArango457/mitienda-app/images/sonar-app.png)

### Problemas encontrados en el primer análisis y cómo se corrigieron

El primer análisis encontró **7 problemas** (ninguno crítico). Todos se corrigieron en ramas propias con su Pull Request.

| Proyecto | Problema | Severidad | Corrección | Rama |
|---|---|---|---|---|
| API | CORS abierto a cualquier origen (`src/server.ts`) | Media | CORS restringido por la variable `CORS_ORIGINS`; sin ella, ningún sitio web externo puede llamar a la API (la app móvil no usa CORS). | `fix/sonar-seguridad` |
| API | Express revelaba su versión con la cabecera `X-Powered-By` | Baja | `app.disable("x-powered-by")`. Se comprobó en producción que la cabecera ya no aparece. | `fix/sonar-seguridad` |
| App | 4 promesas sin manejar (`AuthContext`, `CartContext`, `CarritoScreen`) | Media | Se marcaron explícitamente con `void` donde el resultado no se espera a propósito. | `fix/sonar-confiabilidad` |
| App | Expresión regular lenta al dar formato a los precios (`utils/format.ts`) | Media | Se reescribió el formateo con un ciclo simple, con el mismo resultado visible. | `fix/sonar-confiabilidad` |

### Pendientes conocidos

- **Riesgos de dependencias:** SonarQube Cloud reporta 11 en la API y 39 en la app (librerías con vulnerabilidades conocidas). Actualizarlas sin pruebas automáticas puede romper la app, por eso se dejó como mejora futura (ver [Roadmap](7-Roadmap) y [Riesgos](5-Riesgos-y-mitigaciones), R9).
- **Cobertura de pruebas:** aún no hay pruebas automáticas; la cobertura aparece vacía.

## Medidas de seguridad implementadas

| Medida | Detalle |
|---|---|
| **Contraseñas cifradas** | Se guardan con `bcrypt`; nunca en texto plano ni se devuelven en las respuestas. |
| **Autenticación con JWT** | Token firmado con `JWT_SECRET`, con vencimiento a las 8 horas, enviado como `Authorization: Bearer`. |
| **Control de roles** | El middleware `requireAdmin` verifica firma, vigencia y rol `ADMIN` (errores 401 y 403). |
| **Token en el celular** | La app guarda el token en `expo-secure-store` (almacenamiento cifrado del dispositivo). Si la API responde 401, la app cierra la sesión sola. |
| **Validación de datos** | Todo lo que llega a la API se valida (tipos, rangos, campos permitidos). Los campos desconocidos se rechazan. |
| **Consultas seguras** | Se usa Prisma, que envía los datos como parámetros y no pegados al texto SQL. |
| **Transacciones** | La creación de un pedido y el descuento de stock se hacen juntos; si algo falla, se deshace todo. |
| **El servidor calcula el total** | La app no envía precios; no se pueden alterar desde el celular. |
| **Secretos fuera del código** | Claves y cadenas de conexión viven en variables de entorno. El archivo `.env` no se sube a Git. |
| **Cabeceras y CORS** | Se oculta `X-Powered-By` y CORS está restringido. |
| **Registro de eventos** | Winston registra los inicios de sesión, los pedidos y los errores (sin contraseñas). |
| **Manejo de errores uniforme** | Un middleware global convierte cualquier error en `{ "code", "message" }` y evita mostrar detalles internos en errores 500. |

## Buenas prácticas de Git

- Ramas por funcionalidad (`feature/…`, `fix/…`, `chore/…`, `docs/…`), por ejemplo `feature/tienda-completa`, `fix/pool-conexiones`, `fix/sonar-seguridad`, `chore/despliegue-apk` y `docs/openapi`.
- Cambios fusionados con **Pull Request** hacia `main`.
- Mensajes de commit descriptivos con **Conventional Commits** (`feat:`, `fix:`, `docs:`, `chore:`).
- Un repositorio independiente para la app y otro para la API.
