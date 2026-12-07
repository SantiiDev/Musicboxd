# Deploy y credenciales — Musicboxd

Dónde está publicada la aplicación, cómo está armado el deploy y con qué
cuentas se puede probar.

## La aplicación publicada

| | URL |
|:-|:-|
| **Aplicación web** (frontend) | <https://musicboxd-sepia.vercel.app> |
| **API REST** (backend) | <https://dsw-tp.onrender.com/api> |
| **Health check de la API** | <https://dsw-tp.onrender.com/api/health> |

> **La primera visita puede tardar.** El backend corre en el plan gratuito de
> Render, que apaga el servicio después de un rato sin pedidos. El primer pedido
> lo vuelve a levantar y puede demorar hasta un minuto; mientras tanto el sitio
> muestra los mensajes de carga. Conviene abrir primero el health check y esperar
> a que responda.

## Credenciales de prueba

> **Las credenciales de producción no están en el repositorio.** El repositorio
> es público: con la contraseña del administrador, cualquiera podría entrar al
> panel `/admin` del sitio publicado, ver los emails de los usuarios y los pagos,
> cambiar roles y modificar el catálogo. Por eso **se entregan a la cátedra por
> privado**, junto con la entrega del TP.

| Rol | Cómo se obtiene | Qué se puede probar |
|:-|:-|:-|
| `ADMIN` | Credenciales entregadas por privado a la cátedra | Panel `/admin`: métricas, usuarios, moderación de aportes, géneros, planes y anuncios |
| `FREE` | Desde "Registrarse", en la propia aplicación | Ve los anuncios, puede reseñar, comentar y dar "me gusta" |
| `PRO` | Una cuenta `FREE` a la que el `ADMIN` le cambia el rol desde `/admin` → **Usuarios** | Aportar catálogo, armar listas, estadísticas avanzadas y personalización de perfil |

**El pago en producción es real.** El sitio publicado usa el checkout real de
MercadoPago (`MERCADOPAGO_SANDBOX=false`): pagar en `/pro` cobra dinero de
verdad, y ahí **no sirven** el usuario comprador ni las tarjetas de prueba. Para
probar una cuenta `PRO` sin pagar, el `ADMIN` le cambia el rol. El circuito de
pago con tarjetas de prueba se puede ver corriendo el proyecto en local, donde
el checkout es el de sandbox (ver
[Configurar MercadoPago para probarlo](../backend/README.md#configurar-mercadopago-para-probarlo)).

> El usuario `admin` / `Admin1234!` que figura en el
> [README del proyecto](../README.md#credenciales-del-administrador) es el valor
> por defecto del seed para **desarrollo local** y no sirve en producción. Con
> `NODE_ENV=production`, el seed se niega a crear el admin si
> `SEED_ADMIN_PASSWORD` no está definida, justamente para que la contraseña por
> defecto no termine en un sitio público.

## Cómo está armado

```mermaid
flowchart LR
    U[Navegador] -->|HTTPS| V[Vercel<br/>frontend estático]
    U -->|HTTPS + JWT| R[Render<br/>API Express]
    R -->|TLS| D[(MySQL 8<br/>servicio cloud gestionado)]
    R -->|fetch| MP[MercadoPago<br/>Checkout Pro]
    MP -->|webhook| R
```

Son tres servicios separados, como en desarrollo: la base **no es embebida** en
ninguno de los dos entornos, y lo único que cambia entre local y producción es
el `.env`.

### Frontend en Vercel

- Root Directory `frontend`, build `npm run build`, salida `dist`.
- Variables cargadas en el panel de Vercel: `VITE_API_URL`
  (`https://dsw-tp.onrender.com/api`), `VITE_WEB3FORMS_URL` y
  `VITE_WEB3FORMS_ACCESS_KEY`. Viajan dentro del build, así que cambiarlas exige
  volver a deployar.
- [`frontend/vercel.json`](../frontend/vercel.json) reescribe todas las rutas a
  `index.html` (si no, recargar en `/albums` o volver de MercadoPago a
  `/pro/return` daría 404) y agrega las cabeceras de seguridad. El detalle está
  en la sección [Deploy](../frontend/README.md#deploy) del README del frontend.

### Backend en Render

- Root Directory `backend`. Se compila con `npm run build` (TypeScript a
  `dist/`) y arranca con `npm start`, que corre `dist/server.js`.
- Variables de entorno (las mismas del
  [`.env.example`](../backend/.env.example)), con estos valores distintos a los
  de desarrollo:

| Variable | Valor en producción |
|:-|:-|
| `NODE_ENV` | `production` (exige un `JWT_SECRET` aleatorio de 32 caracteres o más) |
| `CORS_ORIGIN` | `https://musicboxd-sepia.vercel.app` |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Los del servicio MySQL cloud |
| `DB_SSL` / `DB_SSL_CA` | `true` y el certificado CA del proveedor |
| `DB_SYNC` | `false`: las tablas ya están creadas, el arranque no las toca |
| `MERCADOPAGO_ACCESS_TOKEN` | Access token **de producción** (`APP_USR-...`) de la aplicación de MercadoPago |
| `MERCADOPAGO_SANDBOX` | `false`: abre el checkout real, que cobra de verdad |
| `MERCADOPAGO_BACK_URL` | `https://musicboxd-sepia.vercel.app/pro/return` |
| `MERCADOPAGO_NOTIFICATION_URL` | `https://dsw-tp.onrender.com/api/payments/webhook` |
| `SEED_ADMIN_PASSWORD` | Una contraseña propia, distinta de la de ejemplo |

Con la API pública, el webhook de MercadoPago sí llega (en local no), así que la
membresía se activa aunque el usuario cierre la pestaña antes de volver al sitio.

### Base de datos

MySQL 8 en un servicio cloud gestionado, con conexión cifrada: `sequelize.ts`
arma `dialectOptions.ssl` con el CA cuando `DB_SSL=true`. Ver
[Pasaje a producción](../backend/README.md#pasaje-a-producción).

La carga inicial se hizo una sola vez, apuntando el `.env` local a la base cloud:

```bash
cd backend
npm run seed          # planes, catálogo, admin y anuncios
```

El seed es idempotente y no sale a internet: lee los JSON versionados en
`backend/src/seed/data/`. El seed de ventas de demostración
(`npm run seed:demo-sales`) es solo para la defensa y se borra con
`npm run seed:demo-sales -- --clean`.

## Volver a deployar

- Los dos servicios se publican desde `main`, la rama de la versión entregada.
  Una corrección sigue el camino de siempre (rama → PR a `develop`) y después un
  PR `develop` → `main`, como los PR #33, #35 y #36.
- Si la corrección cambia el modelo de datos hay que aplicar el cambio en la base
  cloud antes de publicar: con `DB_SYNC=false` el arranque no toca las tablas.
- Si cambia el dominio de la API, hay que actualizar `VITE_API_URL` en Vercel y
  el `connect-src` de la CSP en `vercel.json`; si cambia el del frontend,
  `CORS_ORIGIN` y `MERCADOPAGO_BACK_URL` en Render y el
  `Access-Control-Allow-Origin` de `vercel.json`.
