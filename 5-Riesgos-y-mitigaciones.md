# Riesgos y mitigaciones

Escala usada: **Probabilidad** y **Impacto** en Baja, Media o Alta.

| N.º | Riesgo | Prob. | Impacto | Mitigación (lo que ya existe y lo que falta) |
|---|---|---|---|---|
| R1 | **La API gratuita de Render se duerme** tras 15 minutos sin uso y la primera petición tarda cerca de 1 minuto. | Alta | Medio | La app tiene un tiempo máximo de espera de 10 segundos y muestra un error claro en lugar de quedarse cargando. Antes de una demostración se despierta la API desde el navegador. A futuro: plan de pago de Render o una consulta periódica que la mantenga activa. |
| R2 | **Dos compradores piden la última unidad al mismo tiempo** y se vende más de lo que hay. | Media | Alto | El descuento de stock usa una actualización condicional (`stock >= cantidad`) dentro de una **transacción**: solo uno gana y el otro recibe un error 409. |
| R3 | **Precios manipulados** desde el celular del cliente. | Baja | Alto | El servidor ignora precios enviados: calcula el total con los precios de la base de datos. |
| R4 | **Robo o filtración del secreto del JWT o de la contraseña del administrador.** | Baja | Alto | Los secretos están en variables de entorno (no en el código) y `.env` no se sube a Git. Las contraseñas se guardan cifradas con bcrypt. El token vence a las 8 horas. A futuro: rotación del secreto y cambio de contraseña desde la app. |
| R5 | **Usuarios sin permisos intentan acciones de administrador.** | Media | Alto | `requireAdmin` verifica firma, vigencia y rol del token en cada ruta protegida (401 y 403). |
| R6 | **Pedidos falsos o masivos** (la ruta de crear pedidos es pública a propósito). | Media | Medio | Validaciones estrictas (máximo 50 productos y 1000 unidades por producto, teléfono y nombre válidos) y verificación de stock. A futuro: límite de peticiones por dirección IP y verificación del teléfono. |
| R7 | **Límites de los planes gratuitos** (Neon: el cómputo se apaga tras unos minutos sin uso; almacenamiento limitado; Expo EAS: número limitado de compilaciones al mes). | Media | Medio | Se configuró el pool de conexiones para que se recupere cuando la base "despierta" (`idleTimeoutMillis`, `connectionTimeoutMillis`). Si el uso crece, pasar a planes de pago. |
| R8 | **Pérdida de datos** de la base de datos. | Baja | Alto | El proveedor (Neon) puede ofrecer restauración con límites en el plan gratuito. A futuro: copias de seguridad periódicas propias. |
| R9 | **Librerías con vulnerabilidades conocidas.** SonarQube Cloud reportó 11 en la API y 38 en la app (riesgos de dependencias). | Media | Medio | Quedan documentadas como mejora futura: actualizar dependencias con pruebas, porque hacerlo sin pruebas puede romper la app. |
| R10 | **Imágenes que dejan de existir** (las fotos se enlazan desde sitios externos). | Media | Bajo | La app muestra la inicial del producto si la foto no carga. A futuro: guardar las fotos en un servicio propio. |
| R11 | **Avisos de seguridad de Android** al instalar el APK fuera de Google Play (Play Protect). | Alta | Bajo | Se explica en la guía de instalación. Publicar en Google Play elimina el aviso. |
| R12 | **No hay pruebas automáticas**, por lo que un cambio puede romper algo sin que nadie lo note. | Media | Medio | Hoy se usan pruebas manuales con Postman y en el celular, y análisis de calidad con SonarQube Cloud. A futuro: pruebas unitarias con cobertura mínima del 60 % y GitHub Actions. |
| R13 | **Sin pagos en línea**, el cobro depende de la tienda. | Alta | Medio | Es una decisión de alcance. Está en el [Roadmap](7-Roadmap) como mejora prioritaria. |
