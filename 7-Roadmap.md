# Roadmap y mejoras futuras

## Corto plazo (siguientes semanas)

| Mejora | Beneficio |
|---|---|
| **Pruebas automáticas** con cobertura mínima del 60 % (API y app) | Detectar errores antes de publicar un cambio. |
| **Integración y despliegue continuos** con GitHub Actions | Que cada cambio ejecute las pruebas y el análisis de calidad solo, y que la API se despliegue automáticamente si todo pasa. |
| **Actualizar las dependencias** con vulnerabilidades reportadas por SonarQube Cloud | Reducir los riesgos de seguridad de las librerías. |
| **Límite de peticiones** por dirección IP en la ruta pública de pedidos | Evitar pedidos masivos o falsos. |
| **Dockerfile** para la API | Ejecutar el proyecto en un contenedor igual en cualquier máquina. |

## Mediano plazo (siguientes meses)

| Mejora | Beneficio |
|---|---|
| **Estados del pedido** (pendiente, confirmado, enviado, entregado) | El comerciante gestiona cada pedido y el cliente sabe en qué va. |
| **Pagos en línea** con una pasarela de pagos | Cobrar dentro de la app con tarjeta o transferencia. |
| **Notificaciones** al comerciante cuando llega un pedido | Responder más rápido. |
| **Subir fotos desde el celular** en el panel de administrador | No depender de enlaces externos para las imágenes. |
| **Cambio y recuperación de contraseña** del administrador | Mejor seguridad y autonomía. |
| **Publicación en Google Play** (formato AAB) | Más confianza y alcance, sin avisos al instalar. |

## Largo plazo

| Mejora | Beneficio |
|---|---|
| **Varias tiendas y varios administradores** con roles | Ofrecer MiTienda como servicio a muchos comercios. |
| **Estadísticas de ventas** (productos más vendidos, ventas por día) | Ayudar al comerciante a decidir qué comprar y vender. |
| **Cálculo de envíos** y seguimiento | Completar el ciclo de compra. |
| **Versión para iPhone** | Llegar a todos los clientes. |
| **Historial de compras y cuentas opcionales** para compradores frecuentes | Recompra más fácil, manteniendo la compra sin registro como opción. |
