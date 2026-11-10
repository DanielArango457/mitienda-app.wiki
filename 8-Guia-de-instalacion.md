# Guía de instalación y ejecución

Hay tres formas de usar MiTienda, de la más rápida a la más completa.

1. [Probar la app instalada (APK)](#1-probar-la-app-apk) — no requiere instalar nada más.
2. [Ejecutar la API y la app en tu computador](#2-ejecutar-en-el-computador-desarrollo)
3. [Despliegue en la nube y generación del APK](#3-despliegue-en-la-nube-y-generación-del-apk)

---

## 1. Probar la app (APK)

**Requisito:** un celular Android con internet.

1. **Despierta la API.** En el navegador del celular abre `https://mitienda-api-5561.onrender.com/api/v1/productos` y espera a que aparezcan los productos (puede tardar hasta 1 minuto la primera vez).
2. Descarga el APK desde https://github.com/DanielArango457/mitienda-app/releases/tag/v1.0.0 (archivo `MiTienda-1.0.0.apk`).
3. Ábrelo desde **Descargas**. Si Android bloquea la instalación, toca **Configuración** y activa **Permitir desde esta fuente**. Si Play Protect avisa, toca **Instalar de todos modos** (es una app propia, aún no publicada en Google Play).
4. Abre **MiTienda**.

Para entrar como administrador: botón **Admin** del catálogo, con el correo `admin@mitienda.com` y la contraseña que se entrega por separado.

---

## 2. Ejecutar en el computador (desarrollo)

### Requisitos

- Node.js (se desarrolló con la versión 24) y npm.
- PostgreSQL funcionando en el puerto 5432.
- Git.
- Para la app: la aplicación **Expo Go** (SDK 57) en el celular, con el celular y el computador en la **misma red WiFi**.

### 2.1 API (`mitienda-api`)

```
git clone https://github.com/DanielArango457/mitienda-api.git
cd mitienda-api
npm install
```

Crea la base de datos en PostgreSQL:

```
CREATE DATABASE mitienda;
```

Crea un archivo `.env` en la raíz (puedes copiar `.env.example`) con estas variables:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `DATABASE_URL` | Sí | Cadena de conexión a PostgreSQL, por ejemplo `postgresql://postgres:TU_CONTRASENA@localhost:5432/mitienda` |
| `JWT_SECRET` | Sí | Texto largo y secreto para firmar los tokens. Sin él, el servidor no arranca. |
| `ADMIN_EMAIL` | Sí | Correo del administrador que crea el seed. |
| `ADMIN_PASSWORD` | Sí | Contraseña del administrador (mínimo 8 caracteres). |
| `PORT` | No | Puerto del servidor (por defecto 3000). |
| `NODE_ENV` | No | `development` o `production`. |
| `CORS_ORIGINS` | No | Orígenes web permitidos, separados por coma. Si se omite, ningún sitio web externo puede llamar a la API (la app móvil no se ve afectada). |

Para generar un `JWT_SECRET`:

```
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Crea las tablas, genera el cliente de Prisma y carga los datos iniciales (estos comandos van en orden):

```
npx prisma migrate dev --config prisma7.config.ts
npx prisma generate --config prisma7.config.ts
npm run seed
```

Arranca el servidor:

```
npm run dev
```

Comprueba que funciona abriendo `http://localhost:3000/api/v1/productos`.

### 2.2 App (`mitienda-app`)

```
git clone https://github.com/DanielArango457/mitienda-app.git
cd mitienda-app
npm install
```

La dirección de la API está en un solo archivo: `src/constants/config.ts`.

- Para usar la API en producción déjala así: `https://mitienda-api-5561.onrender.com/api/v1`
- Para usar tu API local, cámbiala por la IP de tu computador, por ejemplo `http://192.168.1.7:3000/api/v1` (la IP se consulta con `ipconfig`; sin espacios después de `http://`).

Arranca la app:

```
npx expo start
```

Escanea el código QR con **Expo Go**. Si el celular no conecta, comprueba que ambos estén en la misma red WiFi.

---

## 3. Despliegue en la nube y generación del APK

### 3.1 Base de datos (Neon)

1. Crea un proyecto en https://neon.com y copia la cadena de conexión (*connection string*) de la rama de producción.
2. Esa cadena será la variable `DATABASE_URL` en Render.

### 3.2 API (Render)

1. En https://render.com crea un **Web Service** conectado al repositorio `mitienda-api` (rama `main`).
2. Configuración:

| Campo | Valor |
|---|---|
| Runtime | Node |
| Region | Ohio (US East) |
| Build Command | `npm install --include=dev && npm run build:prod` |
| Start Command | `npm start` |
| Instance Type | Free |

3. Variables de entorno: `DATABASE_URL`, `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` y `NODE_ENV=production`. No definas `PORT`: Render lo asigna.

`npm run build:prod` genera el cliente de Prisma, aplica las migraciones, compila el proyecto y ejecuta el seed (que solo agrega productos si la tabla está vacía y crea el administrador si no existe).

4. Cada vez que se fusiona un cambio en `main`, Render vuelve a desplegar solo (*Auto-Deploy*).

### 3.3 APK (Expo EAS Build)

Requisitos: cuenta gratuita de Expo y Node.js.

```
npm install -g eas-cli
eas login
eas build:configure
eas build --platform android --profile preview
```

- El perfil `preview` genera un **APK** instalable directamente en un celular.
- El perfil `production` genera un **AAB**, el formato que exige Google Play.
- Al terminar, el comando muestra un enlace y un código QR para descargar el APK.
- El identificador de la app es `com.danielarango.mitienda` (archivo `app.json`).

> Antes de generar el APK, `API_URL` en `src/constants/config.ts` debe apuntar a la API de producción, porque el APK lleva esa dirección dentro.

---

## Problemas frecuentes

| Problema | Causa y solución |
|---|---|
| La app dice "No pudimos cargar los productos" | La API está dormida o sin conexión. Abre `https://mitienda-api-5561.onrender.com/api/v1/productos` en el navegador, espera a que responda y toca **Reintentar**. |
| El servidor local no arranca y pide `JWT_SECRET` | Falta esa variable en el archivo `.env`. |
| `npx expo start` pregunta si iniciar sesión | Elige **Proceed anonymously** o ejecuta `npx expo start --offline`. |
| El celular no encuentra el servidor de Expo | El celular y el computador no están en la misma WiFi, o la IP de `src/constants/config.ts` cambió. |
