# Evidencia de ejecución de los tests automáticos

Salida completa de las tres suites de tests del proyecto, tal como la imprimen
las herramientas, para el entregable "evidencia de ejecución de test
automáticos" de la cátedra ([`docs.md`](../docs.md)). Qué prueba cada test y por
qué está explicado en los README de cada app:
[backend](../backend/README.md#tests) y [frontend](../frontend/README.md#tests).

## Ejecución

| | |
|:-|:-|
| **Fecha** | 04/12/2026 |
| **Commit** | `807cc6c` (`main`) |
| **Entorno** | Windows 11, Node.js 24, MySQL 8 local con `npm run seed` ejecutado |
| **Herramientas** | Vitest 5 + Supertest (backend), Vitest 5 + React Testing Library (frontend), Playwright 1.63 con Chromium (E2E) |

## Resumen

| Suite | Comando | Archivos | Tests | Resultado |
|:-|:-|:-:|:-:|:-:|
| Backend: unitarios + integración | `cd backend && npm test` | 9 | 74 | ✅ 74 pasados |
| Frontend: componentes + validadores | `cd frontend && npm test` | 8 | 40 | ✅ 40 pasados |
| Frontend: end-to-end | `cd frontend && npm run test:e2e` | 1 | 2 | ✅ 2 pasados |
| **Total** | | **18** | **116** | ✅ **sin fallas** |

Cómo se cubren los requisitos de aprobación:

| Requisito de la cátedra | Test |
|:-|:-|
| Backend: 1 test automatizado por integrante | `auth.schema.test.ts` (Santino Gallo), `album.schema.test.ts` (Juan Ignacio Esterri), `review.schema.test.ts` (Santiago Siena) |
| Backend: 1 test de integración | `tests/integration/auth.test.ts`: login contra MySQL atravesando las cinco capas |
| Frontend: 1 test unitario de un componente | `SegmentedControl.test.tsx`, más otros seis componentes |
| Frontend: 1 test end-to-end | `e2e/login.spec.ts`: el login desde un navegador real |

Para reproducirlo, con MySQL levantado y el seed cargado (la primera vez, el E2E
necesita `npx playwright install chromium`):

```bash
cd backend && npm test
cd ../frontend && npm test
npm run test:e2e
```

## Backend — `npm test`

Los 8 archivos de `tests/unit` y el de integración (`tests/integration/auth.test.ts`).
Se corrió con `--reporter=verbose` para que cada caso aparezca con su nombre.

```text

 RUN  v5.0.1 ./backend

 ✓ tests/unit/payment.schema.test.ts > paymentStatsQuerySchema > acepta la query sin año: el service usa el año en curso 2ms
 ✓ tests/unit/payment.schema.test.ts > paymentStatsQuerySchema > convierte a número el año que llega como texto 0ms
 ✓ tests/unit/payment.schema.test.ts > paymentStatsQuerySchema > rechaza un año que no es un número 0ms
 ✓ tests/unit/payment.schema.test.ts > paymentStatsQuerySchema > rechaza un año con decimales 0ms
 ✓ tests/unit/payment.schema.test.ts > paymentStatsQuerySchema > rechaza un año fuera de rango 0ms
 ✓ tests/unit/auth.schema.test.ts > registerSchema > normaliza el email: le saca los espacios y lo pasa a minúsculas 3ms
 ✓ tests/unit/auth.schema.test.ts > registerSchema > rechaza un nombre de usuario con espacios 1ms
 ✓ tests/unit/auth.schema.test.ts > registerSchema > rechaza una contraseña de menos de 8 caracteres 0ms
 ✓ tests/unit/auth.schema.test.ts > loginSchema > acepta una contraseña corta 0ms
 ✓ tests/unit/auth.schema.test.ts > loginSchema > rechaza un email con formato inválido 0ms
 ✓ tests/unit/follow.schema.test.ts > rankingQuerySchema > trae cinco usuarios cuando no se pide un tope 3ms
 ✓ tests/unit/follow.schema.test.ts > rankingQuerySchema > convierte el limit del query string, que siempre llega como texto 1ms
 ✓ tests/unit/follow.schema.test.ts > rankingQuerySchema > no deja pedir más de 20 usuarios 1ms
 ✓ tests/unit/follow.schema.test.ts > rankingQuerySchema > rechaza un tope de cero 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > acepta un anuncio con lo mínimo: título e imagen 3ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > rechaza el título vacío 1ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > rechaza un título más largo que la columna 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > rechaza un anuncio sin imagen: es lo que se ve del anuncio 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > convierte la descripción vacía a null, como manda el formulario sin completar 1ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > acepta un enlace externo, que el frontend abre en otra pestaña 1ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > acepta una ruta del propio sitio, que es la del anuncio de la membresía 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > rechaza un enlace que no es ni una URL ni una ruta 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > rechaza un enlace javascript: y uno que empieza con // (dominio externo) 0ms
 ✓ tests/unit/ad.schema.test.ts > createAdSchema > convierte el enlace vacío a null: un anuncio puede ser solo gráfico 0ms
 ✓ tests/unit/ad.schema.test.ts > updateAdSchema > rechaza un PATCH sin ningún campo 1ms
 ✓ tests/unit/ad.schema.test.ts > updateAdSchema > acepta que venga solo `active`, que es lo que manda el interruptor de la tabla 0ms
 ✓ tests/unit/ad.schema.test.ts > updateAdSchema > acepta cambiar solo el título 0ms
 ✓ tests/unit/ad.schema.test.ts > updateAdSchema > sigue exigiendo el formato del enlace en una edición 0ms
 ✓ tests/unit/ad.schema.test.ts > adIdParamSchema > convierte el id de la URL, que siempre llega como texto, a número 0ms
 ✓ tests/unit/ad.schema.test.ts > adIdParamSchema > rechaza un id que no es un número 0ms
 ✓ tests/unit/ad.schema.test.ts > adIdParamSchema > rechaza un id negativo 0ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > acepta un color de la paleta 3ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > rechaza un color fuera de la paleta 0ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > acepta null para volver al color por defecto 0ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > traduce el banner vacío a null 0ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > rechaza un banner que no es una URL 1ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > rechaza URLs que no son http(s), como javascript: o data: 0ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > acepta la posición del banner en los dos extremos 1ms
 ✓ tests/unit/user.schema.test.ts > updateUserSchema — personalización Pro > rechaza una posición del banner fuera de 0 a 100 1ms
 ✓ tests/unit/album.schema.test.ts > createAlbumSchema > traduce el año vacío a null 4ms
 ✓ tests/unit/album.schema.test.ts > createAlbumSchema > rechaza un año anterior a 1900 1ms
 ✓ tests/unit/album.schema.test.ts > createAlbumSchema > acepta una portada https y rechaza una javascript: 1ms
 ✓ tests/unit/album.schema.test.ts > createAlbumSchema > exige el artista, porque la FK de ALBUMS es NOT NULL 0ms
 ✓ tests/unit/album.schema.test.ts > listAlbumsQuerySchema > interpreta ?contributed=false como false y no como true 0ms
 ✓ tests/unit/album.schema.test.ts > listAlbumsQuerySchema > interpreta ?contributed=true como true 0ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — escala de calificación > acepta una media estrella 4ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — escala de calificación > rechaza una calificación que no sea múltiplo de 0.5 1ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — escala de calificación > rechaza una calificación mayor a 5 0ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — ítem reseñado > acepta una reseña de canción 0ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — ítem reseñado > rechaza una reseña que apunte al álbum y a la canción a la vez 0ms
 ✓ tests/unit/review.schema.test.ts > createReviewSchema — ítem reseñado > rechaza una reseña que no apunte a nada 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > acepta una lista de álbumes con nombre y un ítem 3ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > acepta una lista de canciones, con el mismo campo de ítems 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > rechaza el alta si no se dice de qué es la lista 1ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > rechaza un tipo de lista que no existe 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > rechaza el nombre vacío 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > rechaza una lista sin ningún ítem 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > rechaza el alta si ni siquiera se manda la lista de ítems 0ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > descarta los ítems repetidos, que chocarían contra la PK compuesta 1ms
 ✓ tests/unit/list.schema.test.ts > createListSchema > convierte la descripción vacía a null, como manda el formulario sin completar 0ms
 ✓ tests/unit/list.schema.test.ts > updateListSchema > rechaza un PATCH sin ningún campo 1ms
 ✓ tests/unit/list.schema.test.ts > updateListSchema > acepta cambiar solo la descripción 0ms
 ✓ tests/unit/list.schema.test.ts > updateListSchema > ignora el tipo: una lista no puede cambiar de álbumes a canciones 1ms
 ✓ tests/unit/list.schema.test.ts > listListsQuerySchema — paginado > trae diez listas cuando no se pide un tope 1ms
 ✓ tests/unit/list.schema.test.ts > listListsQuerySchema — paginado > no deja pedir más de cincuenta listas por tanda 0ms
 ✓ tests/unit/list.schema.test.ts > listListsQuerySchema — paginado > rechaza un orden que no sea "recent" ni "top" 0ms
 ✓ tests/unit/list.schema.test.ts > listListsQuerySchema — paginado > sin filtro de tipo devuelve las listas de los dos tipos 0ms
stdout | tests/integration/auth.test.ts > POST /api/auth/login > devuelve el usuario y un token con las credenciales correctas
Executing (default): SELECT `id_user`, `username`, `email`, `password`, `rol`, `state`, `url_avatar`, `url_banner`, `banner_position`, `profile_color`, `registration_date`, `password` FROM `users` AS `User` WHERE `User`.`email` = 'admin@musicboxd.com' LIMIT 1;

 ✓ tests/integration/auth.test.ts > POST /api/auth/login > devuelve el usuario y un token con las credenciales correctas 277ms
stdout | tests/integration/auth.test.ts > POST /api/auth/login > nunca devuelve el hash de la contraseña
Executing (default): SELECT `id_user`, `username`, `email`, `password`, `rol`, `state`, `url_avatar`, `url_banner`, `banner_position`, `profile_color`, `registration_date`, `password` FROM `users` AS `User` WHERE `User`.`email` = 'admin@musicboxd.com' LIMIT 1;

stdout | tests/integration/auth.test.ts > POST /api/auth/login > rechaza una contraseña incorrecta con 401
Executing (default): SELECT `id_user`, `username`, `email`, `password`, `rol`, `state`, `url_avatar`, `url_banner`, `banner_position`, `profile_color`, `registration_date`, `password` FROM `users` AS `User` WHERE `User`.`email` = 'admin@musicboxd.com' LIMIT 1;

 ✓ tests/integration/auth.test.ts > POST /api/auth/login > nunca devuelve el hash de la contraseña 60ms
stdout | tests/integration/auth.test.ts > GET /api/auth/me > devuelve el perfil del dueño del token
Executing (default): SELECT `id_user`, `username`, `email`, `password`, `rol`, `state`, `url_avatar`, `url_banner`, `banner_position`, `profile_color`, `registration_date`, `password` FROM `users` AS `User` WHERE `User`.`email` = 'admin@musicboxd.com' LIMIT 1;

stdout | tests/integration/auth.test.ts > GET /api/auth/me > devuelve el perfil del dueño del token
Executing (default): SELECT `id_user`, `rol`, `state` FROM `users` AS `User` WHERE `User`.`id_user` = 3;

stdout | tests/integration/auth.test.ts > GET /api/auth/me > devuelve el perfil del dueño del token
Executing (default): SELECT `id_user`, `username`, `email`, `rol`, `state`, `url_avatar`, `url_banner`, `banner_position`, `profile_color`, `registration_date` FROM `users` AS `User` WHERE `User`.`id_user` = 3;

 ✓ tests/integration/auth.test.ts > POST /api/auth/login > rechaza una contraseña incorrecta con 401 60ms
 ✓ tests/integration/auth.test.ts > POST /api/auth/login > rechaza un email mal formado con 400 y el detalle del campo 4ms
 ✓ tests/integration/auth.test.ts > GET /api/auth/me > devuelve el perfil del dueño del token 65ms
 ✓ tests/integration/auth.test.ts > GET /api/auth/me > responde 401 si no se manda el token 2ms
 ✓ tests/integration/auth.test.ts > Rutas inexistentes > responde 404 con el formato de error de la API 2ms

 Test Files  9 passed (9)
      Tests  74 passed (74)
   Start at  14:58:33
   Duration  4.43s (import 69%, transform 22%, tests 8%, worker 1%)

```

## Frontend — `npm test`

Los 7 tests de componente y el de las reglas de validación compartidas
(`core/utils/validators.test.ts`), también con `--reporter=verbose`.

```text

 RUN  v5.0.1 ./frontend

 ✓ src/core/utils/validators.test.ts > reglas sueltas > required rechaza un campo vacío o con solo espacios 2ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > isEmail acepta un email común y rechaza uno sin dominio 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > minLength y maxLength miden sin los espacios de los extremos 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > matchesPattern aplica la regla de caracteres del nombre de usuario 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > sameAs compara el valor exacto, sin recortar 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > isNumberBetween acepta coma decimal y rechaza lo que no es número 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > isUrl acepta http y https, y rechaza texto suelto u otros protocolos 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > isIntegerBetween rechaza decimales, letras y valores fuera de rango 0ms
 ✓ src/core/utils/validators.test.ts > reglas sueltas > las reglas de formato dejan pasar el vacío: eso lo decide required 0ms
 ✓ src/core/utils/validators.test.ts > validateField > devuelve solo el primer error, en el orden de las reglas 0ms
 ✓ src/core/utils/validators.test.ts > hasErrors > ignora los campos válidos, que quedan en undefined 0ms
 ✓ src/core/components/SegmentedControl/SegmentedControl.test.tsx > SegmentedControl > renderiza un botón por cada opción 102ms
 ✓ src/core/components/SegmentedControl/SegmentedControl.test.tsx > SegmentedControl > marca como elegida solo la opción del value actual 11ms
 ✓ src/core/components/SegmentedControl/SegmentedControl.test.tsx > SegmentedControl > avisa al componente padre con el valor de la opción clickeada 8ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > se presenta como publicidad y muestra el anuncio 115ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > no deja saltar el anuncio durante los primeros cinco segundos 22ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > habilita el botón a los cinco segundos y avisa al padre al saltarlo 16ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > abre el anuncio externo en otra pestaña, sin perder la navegación 5ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > el anuncio de la membresía navega dentro del sitio y no abre pestaña 4ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > no envuelve la imagen en un enlace cuando el anuncio no tiene destino 3ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > ofrece siempre el camino a Pro, que es el motivo del anuncio 21ms
 ✓ src/features/ad/components/AdModal/AdModal.test.tsx > AdModal > no se anuncia como modal: el sitio se sigue usando con el anuncio en pantalla 4ms
 ✓ src/features/home/pages/ContactPage/ContactPage.test.tsx > ContactPage > vacío muestra los errores y no envía nada 130ms
 ✓ src/features/home/pages/ContactPage/ContactPage.test.tsx > ContactPage > con datos válidos envía y recién ahí muestra el éxito 44ms
 ✓ src/features/home/pages/ContactPage/ContactPage.test.tsx > ContactPage > si Web3Forms falla muestra el error y conserva lo escrito 28ms
 ✓ src/features/membership/components/PlanForm/PlanForm.test.tsx > PlanForm > vacío muestra el error del precio sin llamar a onSubmit 138ms
 ✓ src/features/membership/components/PlanForm/PlanForm.test.tsx > PlanForm > rechaza un precio de cero: el plan pago no puede quedar gratis 13ms
 ✓ src/features/membership/components/PlanForm/PlanForm.test.tsx > PlanForm > no muestra errores antes del primer intento de guardar 3ms
 ✓ src/features/membership/components/PlanForm/PlanForm.test.tsx > PlanForm > con un precio válido llama a onSubmit con el monto como número 12ms
 ✓ src/features/membership/components/MembershipPanel/MembershipPanel.test.tsx > MembershipPanel > muestra el plan vigente y su vigencia como permanente 71ms
 ✓ src/features/membership/components/MembershipPanel/MembershipPanel.test.tsx > MembershipPanel > avisa que el pago fue único y que el acceso no vence 11ms
 ✓ src/features/membership/components/MembershipPanel/MembershipPanel.test.tsx > MembershipPanel > no ofrece renovar ni dar de baja la membresía 17ms
 ✓ src/features/membership/components/MembershipPanel/MembershipPanel.test.tsx > MembershipPanel > no muestra fecha de vencimiento ni días restantes 6ms
 ✓ src/features/membership/components/MembershipPanel/MembershipPanel.test.tsx > MembershipPanel > invita a pasarse a Pro con un solo pago cuando no hay membresía 24ms
 ✓ src/features/user/components/CreateUserForm/CreateUserForm.test.tsx > CreateUserForm > rechaza un usuario con espacios, un email sin dominio y una contraseña corta 121ms
 ✓ src/features/user/components/CreateUserForm/CreateUserForm.test.tsx > CreateUserForm > con datos válidos llama a onSubmit con el rol elegido por defecto 23ms
 ✓ src/features/membership/components/RevenueDashboard/RevenueDashboard.test.tsx > RevenueDashboard > muestra los totales de ventas del año 79ms
 ✓ src/features/membership/components/RevenueDashboard/RevenueDashboard.test.tsx > RevenueDashboard > lista las últimas ventas con su usuario e importe 100ms
 ✓ src/features/membership/components/RevenueDashboard/RevenueDashboard.test.tsx > RevenueDashboard > aclara cuántos Pro pagaron y cuántos asignó un admin 18ms
 ✓ src/features/membership/components/RevenueDashboard/RevenueDashboard.test.tsx > RevenueDashboard > sin ventas avisa en la zona de ingresos pero sigue mostrando los usuarios 16ms

 Test Files  8 passed (8)
      Tests  40 passed (40)
   Start at  14:58:40
   Duration  6.00s (environment 55%, transform 22%, setup 18%, tests 3%, import 2%)

```

## Frontend — `npm run test:e2e`

Playwright levanta el backend y el frontend (o reutiliza los que ya estén
corriendo) y recorre el login en Chromium. Se corrió con `--reporter=list`.

```text

Running 2 tests using 1 worker

  ok 1 [chromium] › e2e\login.spec.ts:19:1 › un usuario registrado inicia sesión y la barra pasa a mostrar su cuenta (3.0s)
  ok 2 [chromium] › e2e\login.spec.ts:49:1 › con la contraseña incorrecta muestra el error y no abre la sesión (2.9s)

  2 passed (12.3s)
```
