# MiTienda

**MiTienda** es una tienda virtual móvil de ropa, calzado y accesorios. El comprador ve el catálogo, arma su carrito y envía el pedido **sin crear una cuenta**. El administrador de la tienda inicia sesión para gestionar los productos y revisar los pedidos recibidos.

Proyecto final de la materia **Desarrollo de Aplicaciones en Dispositivos Móviles** (Pascual Bravo).

## Enlaces rápidos

| Qué | Dónde |
|---|---|
| App móvil (código) | https://github.com/DanielArango457/mitienda-app |
| API REST (código) | https://github.com/DanielArango457/mitienda-api |
| API en producción | https://mitienda-api-5561.onrender.com/api/v1/productos |
| APK de la app (Android) | https://github.com/DanielArango457/mitienda-app/releases/tag/v1.0.0 |
| Especificación OpenAPI | https://github.com/DanielArango457/mitienda-api/blob/main/docs/openapi.yaml |

> **Importante antes de probar:** la API vive en el plan gratuito de Render, que se "duerme" tras 15 minutos sin uso. La primera petición puede tardar cerca de 1 minuto. Abre primero el enlace de *API en producción* en el navegador y espera a que salgan los productos; después abre la app.

## Contenido de la Wiki

1. [Contexto y alcance](1-Contexto-y-alcance): problema, usuario final, caso de uso principal, alcance y reglas de negocio.
2. [API REST](2-API-REST): endpoints, autenticación, errores y cómo ver la especificación OpenAPI.
3. [Pantallas y flujo de navegación](3-Pantallas-y-flujo)
4. [Modelo de negocio y visibilidad](4-Modelo-de-negocio-y-visibilidad): monetización y estrategia de visibilidad.
5. [Riesgos y mitigaciones](5-Riesgos-y-mitigaciones)
6. [Mercado y diferenciadores](6-Mercado-y-diferenciadores): estudio de mercado y soluciones similares.
7. [Roadmap](7-Roadmap): mejoras futuras.
8. [Guía de instalación y ejecución](8-Guia-de-instalacion)
9. [Calidad y seguridad](9-Calidad-y-seguridad): análisis con SonarQube Cloud y medidas de seguridad.
10. [Diagramas](Diagramas): casos de uso, secuencia, entidad-relación, componentes y arquitectura.

## Tecnologías

| Capa | Tecnología |
|---|---|
| App móvil | React Native, Expo (SDK 57), TypeScript, React Navigation, Axios |
| API | Node.js, Express 5, TypeScript, Prisma 7, Awilix, Winston |
| Base de datos | PostgreSQL (Neon en producción) |
| Seguridad | JWT (8 horas), bcrypt, roles, validaciones |
| Despliegue | Render (API), Neon (base de datos), Expo EAS Build (APK) |
| Calidad | SonarQube Cloud |
| Control de versiones | Git y GitHub (ramas por funcionalidad, Pull Requests, Conventional Commits) |

## Usuario de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@mitienda.com` | Se entrega por separado (no se publica en el repositorio) |

Los compradores no necesitan usuario: basta con abrir la app.

## Glosario rápido

- **API REST**: el "mostrador" al que la app le pide los datos (productos, pedidos) por internet.
- **JWT (JSON Web Token)**: una "llave" temporal que recibe el administrador al iniciar sesión y que debe mostrar para las acciones restringidas.
- **APK**: el archivo que se instala en un celular Android.
- **Stock**: cuántas unidades quedan disponibles de un producto.
