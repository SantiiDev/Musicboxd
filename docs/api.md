# Documentación de la API — Musicboxd

Referencia de todos los endpoints de la API REST del backend. Sale de los archivos
`backend/src/features/<feature>/<feature>.routes.ts` (qué rutas hay y qué
middlewares llevan) y `<feature>.schema.ts` (qué campos acepta cada una); si algo
de acá no coincide con el código, vale el código.

El detalle de por qué cada feature funciona como funciona está en el
[README del backend](../backend/README.md).

## Convenciones generales

| | |
|:-|:-|
| **URL base** | Local: `http://localhost:3000/api`. Producción: `https://dsw-tp.onrender.com/api` |
| **Formato** | JSON en el cuerpo de pedidos y respuestas (`Content-Type: application/json`) |
| **Autenticación** | JWT propio en el header `Authorization: Bearer <token>`. El token lo devuelven `register`, `login` y `refresh` |
| **Paginado** | `limit` y `offset` en el query string, donde el endpoint lo indica |
| **Ids** | Números enteros positivos. Un id inválido en la URL responde `400` |

### Niveles de acceso

En las tablas, la columna **Acceso** dice quién puede llamar a cada ruta:

| Acceso | Significado |
|:-|:-|
| público | Sin token |
| público\* | Sin token, pero si viene uno la respuesta se completa (por ejemplo, `liked_by_me`). Es el middleware `optionalAuth` |
| logueado | Cualquier usuario con token válido (`FREE`, `PRO` o `ADMIN`) |
| PRO / ADMIN | El rol del usuario tiene que ser uno de los indicados (`requireRole`) |
| dueño | El chequeo lo hace el service comparando el usuario del token con el dueño del recurso; si no coincide, `403` |

`requireAuth` y `optionalAuth` releen el rol y el estado del usuario en la base en
cada pedido: una cuenta suspendida o a la que un ADMIN le bajó el rol no puede
seguir operando con un token viejo.

### Códigos de estado

| Código | Cuándo |
|:-:|:-|
| `200` | Lectura o modificación correcta |
| `201` | Alta correcta (devuelve el recurso creado) |
| `204` | Baja correcta, sin cuerpo |
| `400` | El pedido no pasa la validación de Zod |
| `401` | Falta el token, es inválido o venció; o credenciales incorrectas en el login |
| `403` | El token es válido pero el rol o la propiedad del recurso no alcanzan |
| `404` | El recurso no existe (o no es visible para quien pregunta) |
| `409` | Conflicto con un dato existente: email o usuario repetido, artista o álbum duplicado, seguir dos veces a alguien, tope de aportes pendientes, baja bloqueada por datos que dependen del registro |
| `429` | Se superó el límite de intentos (login, registro, pagos) |
| `500` | Error no previsto |

### Formato de error

Todos los errores salen por un único middleware (`shared/middlewares/error-handler.ts`)
con el mismo formato:

```json
{
  "message": "Los datos enviados no son válidos.",
  "errors": [
    { "field": "email", "message": "El email no tiene un formato válido." }
  ]
}
```

`errors` solo aparece en los `400` de validación, con un elemento por campo
(`field` es la ruta del campo dentro del body, los params o el query).

### Valores cerrados

| Enum | Valores |
|:-|:-|
| Rol de usuario | `FREE`, `PRO`, `ADMIN` |
| Estado de usuario | `active`, `suspended` |
| Estado de catálogo (artista, álbum, canción) | `pending`, `approved`, `rejected` |
| Estado de reseña | `published`, `hidden`, `deleted` |
| Destino de reseña / tipo de lista | `album`, `song` |
| Estado de suscripción | `active`, `cancelled` |
| Color de perfil | `green`, `blue`, `purple`, `pink`, `orange`, `gold` |

---

## Health

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/health` | público | Verifica que la API responde y que la conexión a la base está viva |

## Autenticación — `/api/auth`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/auth/register` | público | Crea una cuenta, siempre con rol `FREE`, y devuelve el token. `201`. Límite: 5 por hora por IP |
| POST | `/api/auth/login` | público | Valida las credenciales y devuelve el token. Límite: 10 cada 15 minutos por IP |
| POST | `/api/auth/refresh` | logueado | Emite un token nuevo con el rol actualizado (por ejemplo, después de pasar a Pro) |
| GET | `/api/auth/me` | logueado | Datos del usuario dueño del token |

**Cuerpo de `register`**

| Campo | Tipo | Reglas |
|:-|:-|:-|
| `username` | string | 3 a 50 caracteres; letras, números, `.` y `_` |
| `email` | string | Email válido; se guarda en minúsculas y sin espacios |
| `password` | string | 8 a 72 caracteres |

**Cuerpo de `login`**: `email` y `password`.

**Respuesta de `register`, `login` y `refresh`**

```json
{
  "user": {
    "id_user": 1,
    "username": "admin",
    "email": "admin@musicboxd.com",
    "rol": "ADMIN",
    "registration_date": "2026-08-13T18:31:40.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

La respuesta nunca incluye el hash de la contraseña.

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@musicboxd.com","password":"Admin1234!"}'
```

## Usuarios — `/api/users`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/users` | ADMIN | Alta de una cuenta con el rol elegido. `201` |
| GET | `/api/users` | ADMIN | Listado completo de usuarios |
| GET | `/api/users/:id` | logueado | Perfil público de un usuario |
| PATCH | `/api/users/:id` | dueño o ADMIN | Modifica los datos. `rol` y `state` solo los cambia un ADMIN; banner y color solo los carga un `PRO` o `ADMIN` |
| DELETE | `/api/users/:id` | dueño o ADMIN | **Baja lógica**: deja la cuenta en `state = 'suspended'`, no borra la fila |
| PATCH | `/api/users/:id/activate` | ADMIN | Reactiva una cuenta suspendida |

**Cuerpo de `POST`**: `username`, `email`, `password` (mismas reglas que el
registro), `rol` (opcional, por defecto `FREE`) y `url_avatar` (opcional, URL
`http(s)`).

**Cuerpo de `PATCH`** (todos opcionales, al menos uno):

| Campo | Tipo | Reglas |
|:-|:-|:-|
| `username`, `email` | string | Mismas reglas que el registro |
| `rol` | enum | Solo ADMIN |
| `state` | enum | Solo ADMIN |
| `url_avatar`, `url_banner` | string | URL `http(s)` de hasta 500 caracteres; `""` la borra |
| `banner_position` | number | Entero de 0 a 100 (qué parte vertical del banner se ve) |
| `profile_color` | enum \| null | Un color de la paleta; `null` vuelve al color por defecto |

## Seguimiento, ranking y búsqueda de usuarios — `/api/users`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/users/suggestions` | público\* | Usuarios sugeridos para seguir. `limit` 1–20 (8 por defecto) |
| GET | `/api/users/ranking` | público\* | Ranking de usuarios más activos (reseñas + seguidores). `limit` 1–20 (5 por defecto) |
| GET | `/api/users/search?q=` | público\* | Busca usuarios por nombre. `q` de 1 a 50 caracteres, `limit` 1–20 |
| POST | `/api/users/:id/follow` | logueado | Empieza a seguir al usuario. `201`, devuelve los contadores |
| DELETE | `/api/users/:id/follow` | logueado | Deja de seguirlo. `204` |
| GET | `/api/users/:id/follow-stats` | público\* | Cantidad de seguidores y seguidos |
| GET | `/api/users/:id/followers` | público\* | Quiénes lo siguen. `limit` 1–50 (20), `offset` |
| GET | `/api/users/:id/following` | público\* | A quiénes sigue. `limit` 1–50 (20), `offset` |

## Artistas — `/api/artists`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/artists` | PRO / ADMIN | Alta. Un `PRO` lo crea en `pending`; un `ADMIN`, ya `approved`. `201` |
| GET | `/api/artists` | logueado | Listado del catálogo |
| GET | `/api/artists/similar` | logueado | Nombres parecidos a uno dado, para avisar antes de cargar un repetido |
| GET | `/api/artists/:id` | logueado | Ficha del artista |
| PATCH | `/api/artists/:id` | PRO / ADMIN, dueño o ADMIN | Edita nombre y biografía |
| DELETE | `/api/artists/:id` | PRO / ADMIN | Un ADMIN borra cualquiera; el autor, solo su aporte mientras siga `pending`. `204` |
| PATCH | `/api/artists/:id/approve` | ADMIN | Aprueba un aporte pendiente |
| PATCH | `/api/artists/:id/reject` | ADMIN | Rechaza un aporte pendiente |

**Cuerpo**: `name` (1 a 150 caracteres, obligatorio en el alta) y `biography`
(hasta 5000; `""` o `null` la borra).

**Filtros del listado**: `state` (solo lo elige un ADMIN), `name`,
`contributed=true|false` (aportado por un usuario o cargado por el seed),
`created_by`.

**Query de `similar`**: `name` (obligatorio) y `exclude_id` (para no compararse
consigo mismo al editar).

## Álbumes — `/api/albums`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/albums` | PRO / ADMIN | Alta, con el mismo circuito de moderación que el artista. `201` |
| GET | `/api/albums` | logueado | Listado del catálogo (panel de administración y aportes del perfil) |
| GET | `/api/albums/explore` | público | Explorador público, solo contenido aprobado, ordenado y filtrado |
| GET | `/api/albums/decades` | público | Cuántos álbumes aprobados hay por década |
| GET | `/api/albums/:id` | público | Ficha del álbum con su tracklist, géneros y calificación promedio |
| PATCH | `/api/albums/:id` | PRO / ADMIN, dueño o ADMIN | Edita los datos |
| DELETE | `/api/albums/:id` | PRO / ADMIN | ADMIN, o el autor mientras siga `pending`. `204` |
| PATCH | `/api/albums/:id/approve` | ADMIN | Aprueba un aporte pendiente |
| PATCH | `/api/albums/:id/reject` | ADMIN | Rechaza un aporte pendiente |

**Cuerpo**

| Campo | Tipo | Reglas |
|:-|:-|:-|
| `title` | string | 1 a 200 caracteres. Obligatorio en el alta |
| `id_artist` | number | Obligatorio en el alta |
| `release_year` | number \| null | Entero entre 1900 y 2100; `""` lo deja en `null` |
| `url_cover` | string \| null | URL `http(s)` de hasta 500 caracteres |
| `genre_ids` | number[] | Ids de géneros (relación N:M `GENRE_ALBUM`) |

**Filtros del listado**: `state`, `title`, `id_artist`, `contributed`, `created_by`.

**Filtros del explorador**: `sort` (`rating`, `reviews`, `trending`, `recent`,
`year`, `title`), `limit` (1–100, 100 por defecto), `offset`, `year_from`,
`year_to`, `id_genre`, `title`. Es el listado filtrado por género y/o año del
alcance mínimo.

```bash
curl "http://localhost:3000/api/albums/explore?id_genre=3&year_from=1980&year_to=1989&sort=rating&limit=12"
```

## Canciones — `/api/songs`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/songs` | PRO / ADMIN | Alta, con circuito de moderación. `201` |
| GET | `/api/songs` | logueado | Listado del catálogo |
| GET | `/api/songs/explore` | público | Explorador público, solo contenido aprobado |
| GET | `/api/songs/:id` | público | Ficha de la canción |
| PATCH | `/api/songs/:id` | PRO / ADMIN, dueño o ADMIN | Edita los datos |
| DELETE | `/api/songs/:id` | PRO / ADMIN | ADMIN, o el autor mientras siga `pending`. `204` |
| PATCH | `/api/songs/:id/approve` | ADMIN | Aprueba un aporte pendiente |
| PATCH | `/api/songs/:id/reject` | ADMIN | Rechaza un aporte pendiente |

**Cuerpo**: `song_title` (1 a 200, obligatorio en el alta), `id_album`
(obligatorio en el alta), `number_track` (entero positivo) y `duration`
(segundos, entero de 1 a 36000).

**Filtros del listado**: `state`, `title`, `id_album`, `contributed`, `created_by`.

**Filtros del explorador**: `sort` (`rating`, `reviews`, `trending`, `recent`,
`title`), `limit` (1–100), `offset`, `year_from`, `year_to` (año del álbum),
`title`.

## Géneros — `/api/genres`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/genres` | público | Listado de géneros. Filtro opcional `name` |
| GET | `/api/genres/:id` | público | Ficha del género con sus álbumes |
| POST | `/api/genres` | ADMIN | Alta. `201` |
| PATCH | `/api/genres/:id` | ADMIN | Renombra el género |
| DELETE | `/api/genres/:id` | ADMIN | Elimina el género. `204` |

**Cuerpo**: `name` (1 a 60 caracteres). Los géneros no tienen circuito de
moderación: son la taxonomía del catálogo y solo los toca un ADMIN.

## Reseñas — `/api/reviews`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/reviews` | público\* | Listado filtrado y paginado (feed de la comunidad, reseñas de un álbum, de un perfil) |
| GET | `/api/reviews/mine` | logueado | Mi reseña sobre un ítem (`id_album` o `id_song`) |
| GET | `/api/reviews/stats/me` | PRO / ADMIN | Estadísticas avanzadas propias ("Tu año en música"). `year` opcional |
| GET | `/api/reviews/stats?id_user=` | público | Histograma de calificaciones de un usuario |
| GET | `/api/reviews/:id` | público\* | Detalle de una reseña (destino del enlace de "compartir") |
| POST | `/api/reviews` | logueado | Publica una reseña. Cualquier rol, incluido `FREE`. `201` |
| PATCH | `/api/reviews/:id` | dueño | Edita la propia |
| DELETE | `/api/reviews/:id` | dueño o ADMIN | Elimina la reseña. `204` |
| PATCH | `/api/reviews/:id/hide` | ADMIN | Oculta la reseña (moderación) |
| PATCH | `/api/reviews/:id/restore` | ADMIN | Vuelve a publicarla |
| POST | `/api/reviews/:id/like` | logueado | Pone o saca el "me gusta" (interruptor) |
| GET | `/api/reviews/:id/comments` | público | Hilo de comentarios |
| POST | `/api/reviews/:id/comments` | logueado | Comenta la reseña. `201` |
| DELETE | `/api/reviews/:id/comments/:idComment` | dueño o ADMIN | Borra un comentario. `204` |

**Cuerpo de `POST`**

| Campo | Tipo | Reglas |
|:-|:-|:-|
| `rating` | number | De 0.5 a 5, de a media estrella |
| `text_review` | string \| null | Hasta 5000 caracteres; opcional |
| `id_album` / `id_song` | number | **Exactamente uno de los dos**: una reseña es de un álbum o de una canción |

`PATCH` acepta `rating` y `text_review`. Comentario: `text_comment` (1 a 1000).

**Filtros del listado**

| Parámetro | Descripción |
|:-|:-|
| `id_album`, `id_song` | Reseñas de ese ítem |
| `target` | `album` o `song` |
| `id_user` | Reseñas de un usuario (perfil público) |
| `min_rating` | Calificación mínima: el filtro por estrellas del perfil |
| `following=true` | Feed de amigos: solo reseñas de la gente que sigo (requiere token) |
| `exclude_mine=true` | Excluye las reseñas propias |
| `state` | Solo ADMIN puede pedir las ocultas |
| `limit`, `offset` | Paginado: `limit` 1–50 (10 por defecto) |

`following` no se combina con `id_user`, ni `exclude_mine` con ninguno de los dos.

```bash
curl "http://localhost:3000/api/reviews?id_user=4&min_rating=4&limit=10&offset=0"
```

## Listas personalizadas — `/api/lists`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/lists` | público\* | Listado filtrado y paginado |
| GET | `/api/lists/mine` | logueado | Mis listas |
| GET | `/api/lists/:id` | público\* | Detalle con sus ítems |
| POST | `/api/lists` | logueado (PRO / ADMIN) | Crea una lista. El service relee el rol de la base y rechaza a un `FREE` con `403`. `201` |
| PATCH | `/api/lists/:id` | dueño (PRO / ADMIN) | Edita nombre y descripción |
| DELETE | `/api/lists/:id` | dueño o ADMIN | Elimina la lista. `204` |
| POST | `/api/lists/:id/items` | dueño (PRO / ADMIN) | Agrega un ítem (`id_item`). `201` |
| DELETE | `/api/lists/:id/items/:idItem` | dueño (PRO / ADMIN) | Saca un ítem |
| POST | `/api/lists/:id/like` | logueado | Pone o saca el "me gusta" |

**Cuerpo de `POST`**: `name` (1 a 100), `description` (hasta 500, opcional),
`type` (`album` o `song`) e `item_ids` (de 1 a 50 ids, sin repetidos). El tipo
decide si los ítems son álbumes o canciones; una lista nunca mezcla los dos.

**Filtros del listado**: `genre`, `q` (texto), `id_user`, `type`, `sort`
(`recent` o `top`), `limit` (1–50, 10 por defecto), `offset`.

## Planes de membresía — `/api/plans`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/plans` | público | Los dos planes (Free y Pro) con su precio |
| GET | `/api/plans/:id` | público | Ficha de un plan |
| PATCH | `/api/plans/:id` | ADMIN | Cambia el precio del plan pago |

**Cuerpo de `PATCH`**: `amount` (mayor a cero, hasta dos decimales). El plan
gratuito no se puede modificar.

No hay alta, baja ni cambio de nombre o descripción: los dos planes los crea el
seed y el sistema depende de ellos (ver
[la decisión del equipo](minutas.md#decisiones-tomadas)).

## Suscripciones — `/api/subscriptions`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/subscriptions/mine` | logueado | Mi membresía vigente y su historial |
| GET | `/api/subscriptions` | ADMIN | Listado completo. Filtros: `id_user`, `state` |

Una suscripción no se crea ni se da de baja por la API: la crea el pago
confirmado, y la membresía Pro es un pago único que no vence.

## Pagos — `/api/payments`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| POST | `/api/payments/checkout` | logueado | Crea la preferencia de MercadoPago Checkout Pro para un plan (`id_plan`) y devuelve la URL de pago. `201` |
| POST | `/api/payments/confirm` | logueado | Confirma el pago al volver del checkout (`payment_id`) |
| POST | `/api/payments/sync` | logueado | Busca en MercadoPago un pago aprobado del usuario que no se haya registrado. Límite: 10 por minuto |
| POST | `/api/payments/webhook` | público | Aviso de MercadoPago. No confía en el cuerpo: consulta el pago a MercadoPago con el access token propio. Límite: 60 por minuto |
| GET | `/api/payments/mine` | logueado | Mi historial de pagos |
| GET | `/api/payments/stats` | ADMIN | Métricas del dashboard de administración (ingresos, ventas, conversión). `year` opcional |

El circuito completo, paso por paso, está en
[Membresías y pasarela de pago](../backend/README.md#membresías-y-pasarela-de-pago).

## Anuncios — `/api/ads`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| GET | `/api/ads/active` | logueado | Anuncios en circulación (los que ve un usuario `FREE`) |
| GET | `/api/ads` | ADMIN | Todos, activos e inactivos |
| POST | `/api/ads` | ADMIN | Alta. `201` |
| PATCH | `/api/ads/:id` | ADMIN | Edición, incluido pausar (`active: false`) |
| DELETE | `/api/ads/:id` | ADMIN | Elimina el anuncio. `204` |

**Cuerpo**: `title` (1 a 80), `url_image` (obligatoria, hasta 500),
`description` (hasta 200), `target_url` (URL `http(s)` o ruta del sitio como
`/pro`; `javascript:` y `//dominio` se rechazan) y `active` (booleano).
