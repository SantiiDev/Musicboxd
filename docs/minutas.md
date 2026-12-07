# Minutas de reunión y avance

> Cada avance, decisión y minuta de este archivo cita su evidencia en el
> repositorio (commits, pull requests y documentación), así que se puede
> verificar una por una.

## Metodología y cadencia

- **Metodología**: Scrum adaptado a un equipo de tres integrantes.
- **Iteraciones**: dos semanas. Cada iteración cierra con las features de su
  alcance mergeadas a `develop`.
- **Sincronización**: una reunión semanal por videollamada, más coordinación
  diaria asincrónica por el grupo de mensajería del equipo.
- **Tablero**: GitHub Projects sobre el repositorio, volcado a
  [tracking.md](tracking.md).
- **Revisión**: ningún integrante mergea su propio pull request; los revisa y
  mergea Santino Gallo.

## Formato de una minuta

```markdown
### <Fecha> — <Título de la reunión>

**Participantes:** ...
**Duración:** ...

**Temas tratados**
- ...

**Decisiones**
- ...

**Tareas asignadas**
| Tarea | Responsable | Issue |
|:-|:-|:-|

**Pendientes para la próxima**
- ...
```

## Registro de avances

Cada fila tiene su evidencia en el repositorio. El detalle de los pull requests
está en [tracking.md](tracking.md).

| Fecha | Avance | Evidencia |
|:-:|:-|:-|
| 08/07/2026 | Estructura base del monorepo: carpetas `frontend/` y `backend/` sobre el fork de la cátedra | `d3d1fb1` |
| 09/07 – 17/07 | Landing page completa: navbar, hero, secciones, CTA, footer, páginas de miembros, listas, música y Pro | `d241050` … `92b5e63` |
| 13/07/2026 | Interfaz de login y registro | `5458544` |
| 11/08/2026 | Base de datos creada y estructura del backend en capas | `93a7832` |
| 13/08/2026 | Seed del catálogo desde Deezer, en dos etapas (PR #1) | `a6c1397` |
| 13/08/2026 | Autenticación con JWT y roles + CRUD de usuario (PR #2) | `454259e`, `f488d9c` |
| 14/08 – 18/08 | Panel de administración e interfaz del perfil de usuario (PR #3 y #4) | `6b1d094`, `03571e1` |
| 21/08/2026 | Baja lógica de usuarios en lugar de borrado físico | `64984f3` |
| 22/08/2026 | CRUD de artista con circuito de propuestas (PR #7) | `d5d3ebb` |
| 22/08/2026 | CRUD de género (PR #8) | `04ec005` |
| 25/08/2026 | Ficha de género con tarjetas, filtros y paginado (PR #9) | `4db142e` |
| 27/08 – 28/08 | CRUD de álbum y canción, colas de solicitudes y explorador conectado a datos reales (PR #10) | `ad4cd77`, `b27a4fe` |
| 28/08/2026 | CRUD de reseña con likes y comentarios (PR #11) | `186f5e4` |
| 01/09/2026 | Epic de membresía completo: planes, suscripciones y pago con MercadoPago | `21da334` |
| 09/09/2026 | Documentación del proyecto (`docs/`), README del proyecto y UI de administración de planes | `fde6c23` |
| 10/09/2026 | Seguimiento entre usuarios y CUU 4 (parte 1): feed social de reseñas (PR #13) | `823532f`, `95634d3` |
| 14/09 – 16/09 | CUU 4 (parte 2): estadísticas avanzadas, buscador y seguidores funcionales, y los tests automatizados de las dos apps (PR #15) | `b83ccfb`, `84c2323`, `8466989` |
| 16/09/2026 | Ranking global de usuarios más activos (PR #16) | `4a103cf` |
| 17/09/2026 | CRUD completo de listas personalizadas, backend y frontend, con `/lists` conectada a la API (PR #17) | `5e6f1de` |
| 18/09/2026 | Correcciones sobre el CRUD de listas (PR #18) y retoques de estilos | `005e7ef`, `68cc11b` |
| 21/09/2026 | Listas de canciones (`LISTS.type` + `LIST_SONGS`) y alta de listas restringida a `PRO`/`ADMIN` (PR #19) | `d28a56e` |
| 22/09/2026 | Filtro de género y criterio real de "en tendencia" en listas, paginado del panel de administración y de las contribuciones del perfil, y corrección de la colisión de clases CSS en la home | `34a713a`, `323e3f0` |
| 22/09/2026 | La membresía Pro pasa a ser un **pago único**: se elimina el vencimiento, la renovación, el estado `expired` y la baja voluntaria, en las dos apps y en la documentación | `587ca90` |
| 24/09/2026 | Dashboard de administración con métricas de ingresos y el seed de ventas de demo (PR #20) | `5dd0458` |
| 27/09/2026 | Tope de filas del panel lateral y del ranking, `z-index` del `Select` sobre los modales y limpieza del alcance voluntario en la documentación (PR #21) | `21c9e96`, `33f6ec8`, `eec181d` |
| 28/09/2026 | Personalización de perfil Pro: banner, color de acento y badge Pro (PR #22) | `33fb859`, `1eb150c`, `2e076c2` |
| 29/09/2026 | Publicidad para usuarios Free: tabla `ADS`, CRUD de administración y panel rotativo (PR #23) | `4e971cc` |
| 29/09/2026 | Una carpeta por componente en todo el frontend (PR #24) | `81aebc2`, `ef9a908` |
| 30/09/2026 | Validación de formularios propia, sin la del navegador (PR #25) | `a801449` |
| 30/09/2026 | Los beneficios Pro dejan de prometer lo que no existe (PR #26), más dos correcciones directas a `develop` | `00246f0`, `12fdf81`, `da1b944` |
| 30/09/2026 | Ajustes de anuncios y los dos tests de la feature (PR #27) | `98da30e` |
| 30/09/2026 | Buscador en vivo y recargas sin parpadeo en el panel de administración (PR #28) | `39adb2e` |
| 03/10/2026 | Actualización de la documentación de la entrega (PR #29) | `311925f` |
| 10/10/2026 | Segunda actualización de la documentación de la entrega (PR #30) | `d022158`, `5af156e` |
| 12/10/2026 | Revisión de seguridad y de valores hardcodeados; el CRUD de Plan se acota al cambio de precio | `f2d4479` |
| 12/10/2026 | Reglas de Vercel para la SPA y merge de la entrega a `main` para producción (PR #31 y #32) | `92143b9`, `c07bcbd` |
| 12/10/2026 | Pago aprobado que no activaba la membresía: `POST /api/payments/sync` (PR #33 y #36) | `7d9b7b0`, `767e80c` |
| 12/10/2026 | Portadas fijas en los Hero de la home y de `/pro` (PR #34 y #35) | `66b7d7b` |
| 12/10 – 13/10 | Ajustes de diseño responsive, cabeceras de seguridad de Vercel, `sitemap.xml` y SEO | `fa1a76a`, `de0eb05`, `0d12521` |
| 14/10/2026 | Imagen del DER aprobado en la propuesta | `807cc6c` |
| 04/12/2026 | Documentación de la API, evidencia de ejecución de los tests y documentación del deploy | `docs/api.md`, `docs/evidencia-tests.md`, `docs/deploy.md` |

## Decisiones tomadas

Decisiones de equipo que condicionan el resto del desarrollo. Cada una está
documentada en detalle en el lugar que se indica, y hay que poder defenderlas
oralmente.

| Fecha | Decisión | Motivo | Dónde está documentada |
|:-:|:-|:-|:-|
| 11/08 | La base de datos propia es la **única fuente de verdad en runtime**: ninguna parte del sistema consulta APIs de música durante su funcionamiento | Los CRUD del catálogo tienen que ser operaciones reales sobre tablas propias, no un proxy de un servicio ajeno | [backend/README](../backend/README.md#la-base-propia-es-la-única-fuente-de-verdad) |
| 11/08 | Arquitectura en capas estricta `routes → controller → service → repository → entity` | Que cada capa tenga una sola responsabilidad y se pueda explicar en la defensa | [backend/README](../backend/README.md#arquitectura-en-capas) |
| 11/08 | `entities/` va fuera de `features/`, con todas las asociaciones en `entities/index.ts` | Las entidades de Sequelize son un grafo conectado; repartirlas por feature generaría imports circulares | [CLAUDE.md](../CLAUDE.md) |
| 13/08 | **Deezer** como origen del catálogo inicial, en lugar de Spotify | Endpoints públicos sin OAuth, géneros a nivel álbum (como los modela el DER) y términos de uso que no restringen persistir el catálogo | [propuesta](../proposal.md#origen-de-los-datos-del-catálogo) |
| 13/08 | El seed se parte en dos etapas: `seed:fetch` (baja los datos, una sola vez) y `seed` (los carga, sin internet y de forma idempotente) | Hace reproducible la carga: da siempre el mismo resultado aunque el servicio externo esté caído | [backend/README](../backend/README.md#las-dos-etapas-y-por-qué-están-separadas) |
| 13/08 | Sin columna para el id externo: la idempotencia se resuelve por clave natural | No desviarse del pasaje a tablas aprobado en la propuesta | [propuesta](../proposal.md#origen-de-los-datos-del-catálogo) |
| 13/08 | Autenticación con JWT propio + bcrypt y tres niveles de acceso (`FREE`, `PRO`, `ADMIN`) | Cumple el requisito de login propio con al menos dos niveles, y el tercero es el que habilita el circuito de moderación | [backend/README](../backend/README.md#autenticación-y-roles) |
| 21/08 | La baja de usuario es **lógica** (`state = 'suspended'`), no física | Borrar la fila se llevaba puestas las reseñas del usuario, que son contenido de la comunidad | [backend/README](../backend/README.md#reglas-de-negocio-en-el-modelo) |
| 22/08 | El contenido aportado por un `PRO` entra en estado `pending` y lo aprueba un `ADMIN` | Es lo que convierte el alta de catálogo en un caso de uso con valor de negocio y no en un formulario suelto | [propuesta](../proposal.md#alcance-mínimo) |
| 28/08 | `REVIEW_LIKES` como relación N:M y `REVIEW_COMMENTS` como entidad débil, en vez de un contador dentro de `REVIEW` | Un contador no registra *quién* reaccionó: sin ese dato no se puede impedir el doble "me gusta" ni retirarlo | [propuesta](../proposal.md#modelo) |
| 01/09 | La membresía es mensual con **renovación manual**, no débito automático | El cobro recurrente es otro producto de MercadoPago (`preapproval`) y exigiría agregar al DER una columna para el id de la suscripción externa | Reemplazada el 22/09 (ver la fila de abajo) |
| 22/09 | La membresía Pro pasa a ser un **pago único**: se paga una vez, el acceso no vence y no hay renovación ni baja voluntaria | La renovación manual era una aproximación a una suscripción con una herramienta que no es para eso: Checkout Pro es el producto de MercadoPago para pagos únicos. El pago único deja el circuito alineado con lo que la pasarela realmente hace y saca del medio el vencimiento, la renovación y el estado `expired`, que sumaban código sin sumar alcance evaluado | [backend/README](../backend/README.md#pago-único-no-suscripción-recurrente) |
| 01/09 | A MercadoPago se le habla con `fetch`, sin el SDK | Son dos llamadas y así queda a la vista qué se manda y qué se recibe | [CLAUDE.md](../CLAUDE.md) |
| 09/09 | La base de datos se mantiene en **MySQL local**, acordado con la cátedra | — | [README del proyecto](../README.md#requisitos) |
| 12/10 | El CRUD de Plan de membresía se **acota a la consulta y al cambio de precio** del plan Pro: no hay alta, baja ni cambio de nombre o descripción. El 04/12 el equipo confirmó mantenerlo así para la entrega | Los dos planes los crea el seed y el sistema depende de ellos: el pago busca el plan Pro por su nombre, `/pro` está armada para Free y Pro, y la membresía es un pago único sin variantes. Crear, renombrar o borrar un plan desde el panel rompía la venta y el historial de pagos; el precio es lo único que tiene sentido que cambie un `ADMIN` | [propuesta](../proposal.md#alcance-mínimo), [estado del alcance](estado-alcance.md#cruds), [API](api.md#planes-de-membresía--apiplans) |
| 12/10 | Deploy en tres servicios separados: frontend en **Vercel**, API en **Render** y MySQL en un servicio cloud gestionado | La base sigue sin ser embebida y entre local y producción solo cambia el `.env` | [deploy.md](deploy.md) |

## Minutas

De la más reciente a la más antigua. Cada minuta cubre una reunión o una
iteración de trabajo, y cita la evidencia en el repositorio (pull requests y
commits) de lo que se trató y decidió.

### 04/12/2026 — Cierre de la documentación de la entrega

**Participantes:** Juan Ignacio Esterri
**Evidencia:** `docs/api.md`, `docs/evidencia-tests.md`, `docs/deploy.md`

**Temas tratados**

- Revisión del alcance y la documentación contra la propuesta y contra
  [`docs.md`](../docs.md) de la cátedra.
- El CRUD de Plan de membresía figura completo en la propuesta, pero desde el
  12/10 solo permite consultar los planes y cambiar el precio del Pro.
- Faltaban la documentación de la API, la evidencia de los tests, la
  documentación del deploy y el video demo.
- Dónde publicar las credenciales de producción, siendo el repositorio público.

**Decisiones**

- El CRUD de Plan **se mantiene acotado** a la consulta y al cambio de precio, y
  se aclara la decisión en la propuesta, el estado del alcance y las decisiones
  tomadas.
- Las credenciales de producción (admin y comprador de prueba de MercadoPago)
  **no van en el repositorio**: se entregan a la cátedra por privado.

**Tareas asignadas**

| Tarea | Responsable | Estado |
|:-|:-|:-|
| Documentación de la API, evidencia de tests y documentación del deploy | Juan Ignacio Esterri | Hecho |
| Revisar la API publicada en Render, que no responde, y confirmar la contraseña del admin de producción | Santino Gallo | Pendiente |
| Enviar las credenciales de producción a la cátedra por privado | Santino Gallo | Pendiente |
| Grabar el video demo | Santiago Siena | Pendiente |
| Abrir los issues faltantes en el GitHub Project | Santino Gallo | Pendiente |

**Pendientes para la próxima**

- Traer `main` a `develop` (está 10 commits adelante) antes de mergear esta
  documentación.
- Agregar el link del video en `docs/README.md`, el estado del alcance y el
  tracking.

---

### 03/10 al 14/10/2026 — Documentación, merge a `main` y deploy

**Participantes:** Santino Gallo, Santiago Siena
**Evidencia:** PR #29 a #36, commits `f2d4479`, `92143b9`, `fa1a76a`, `de0eb05`, `0d12521`, `807cc6c`

**Temas tratados**

- Actualización de la documentación de la entrega con los PR #19 a #28.
- Publicación de la aplicación: `main` estaba 81 commits atrás de `develop`.
- Revisión de seguridad de la API y del frontend antes de exponerlos en internet.
- La pestaña "Planes" del panel permitía crear, borrar y renombrar planes, y eso
  rompía la venta de la membresía.
- Un pago aprobado no activaba la membresía si el usuario no volvía al sitio.
- Las portadas de los Hero salían de la API y en producción, sin reseñas,
  mostraban los primeros álbumes por orden alfabético.

**Decisiones**

- Se mergea `develop` a `main` (PR #31) y desde ahí `main` es la versión
  publicada; el PR #32 trae `main` de vuelta a `develop` y descarta el revert del
  PR #6.
- Deploy en tres servicios separados: frontend en Vercel, API en Render y MySQL
  en un servicio cloud gestionado. Entre local y producción solo cambia el `.env`.
- Por la revisión de seguridad: el rol y el estado del usuario se releen de la
  base en cada pedido, límite de intentos en login, registro y webhook, URLs
  restringidas a `http(s)`, y el pago controla importe y moneda.
- El CRUD de Plan se acota al cambio de precio del plan Pro.
- Se agrega `POST /api/payments/sync`, que busca en MercadoPago los pagos
  aprobados del usuario y activa la membresía.
- Las portadas de los Hero vuelven a ser imágenes fijas: son decoración, no un
  dato de negocio.
- Se agregan las cabeceras de seguridad de Vercel, el `sitemap.xml` y ajustes
  de diseño responsive.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Documentación de la entrega | Santiago Siena | PR #29 y #30 |
| Merge a `main`, deploy y revisión de seguridad | Santino Gallo | PR #31 y #32, `f2d4479` |
| Corrección del circuito de pago | Santino Gallo | PR #33 y #36 |
| Portadas fijas de los Hero | Santino Gallo | PR #34 y #35 |

**Pendientes para la próxima**

- Documentación de la API, evidencia de tests, documentación del deploy y video.
- Los commits directos a `main` dejaron a `develop` atrás.

---

### 24/09 al 30/09/2026 — Beneficios Pro y pedidos de la cátedra

**Participantes:** Santino Gallo, Juan Ignacio Esterri, Santiago Siena
**Evidencia:** PR #20 a #28

**Temas tratados**

- La propuesta compromete un dashboard de administración con métricas de
  ingresos.
- Los beneficios Pro que promete la propuesta ("sin anuncios", personalización
  de perfil) no existían en la aplicación, y la página `/pro` ofrecía cosas sin
  implementar.
- Pedidos de la cátedra: una carpeta por componente y validación de formularios
  propia, sin la del navegador.
- Problemas de interfaz: doble scroll en el panel lateral y en el ranking, y el
  `Select` quedaba detrás de los modales.

**Decisiones**

- La pestaña **Métricas** de `/admin` calcula siempre sobre los pagos reales;
  para la defensa hay un seed de ventas de demo que se borra antes del deploy.
- Personalización de perfil Pro con banner por URL, un color de acento de una
  paleta cerrada y un badge Pro, guardados en tres columnas nuevas de `USERS`.
- Se agrega la tabla `ADS` con su CRUD de `ADMIN`: es lo que le da sentido al
  beneficio "sin anuncios". El anuncio solo lo ve un `FREE`, no bloquea el sitio
  y no aparece sobre un modal abierto.
- Cada componente vive en su propia carpeta con su `.tsx`, su `.scss`, su test y
  un `index.ts`.
- Los formularios llevan `noValidate` y validan con reglas propias que copian
  los schemas de Zod, con el mensaje debajo del campo.
- `/pro` y las preguntas frecuentes listan solo los beneficios que existen.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Dashboard de métricas de ingresos | Santino Gallo | PR #20 |
| Correcciones de interfaz | Juan Ignacio Esterri | PR #21 |
| Personalización de perfil Pro | Juan Ignacio Esterri | PR #22 |
| Anuncios para usuarios Free | Santiago Siena | PR #23 y #27 |
| Una carpeta por componente | Santino Gallo | PR #24 |
| Validación de formularios propia | Santino Gallo | PR #25 |
| Beneficios Pro sin promesas falsas | Santino Gallo | PR #26 |
| Buscador en vivo en el panel de administración | Juan Ignacio Esterri | PR #28 |

**Pendientes para la próxima**

- Actualizar la documentación con los PR #19 a #28.
- Merge de la entrega a `main` y deploy.

---

### 22/09/2026 — Reparto de los entregables de aprobación

**Participantes:** Santino Gallo, Juan Ignacio Esterri, Santiago Siena

**Temas tratados**

- Revisión del alcance contra la [propuesta](../proposal.md): el alcance
  comprometido está **completo**, incluido el adicional voluntario de listas
  personalizadas de álbumes y canciones (PR #17, #18 y #19).
- Lo único que falta para la entrega es **documentación**: API, evidencia de
  tests, video demo y deploy con credenciales.
- Desbalance del historial de commits (36 / 11 / 8 al 22/09), que la cátedra
  evalúa como participación de cada integrante.
- Modelo de cobro de la membresía Pro: la renovación mensual manual agrega un
  circuito (vencimiento, reactivación) que no aporta al alcance evaluado.

**Decisiones**

- Los cuatro entregables de aprobación se reparten entre los tres integrantes,
  priorizando a quienes tienen menos commits en el historial. El detalle está en
  [tracking.md](tracking.md#pendientes-de-abrir).
- La membresía Pro pasa de **suscripción mensual con renovación manual** a un
  **pago único** con MercadoPago: se paga una vez y el acceso `PRO` no vence.
- El merge de la entrega (`develop` → `main`) sale después de cerrar esos ítems,
  y en ese pull request se describe el epic de membresía, que entró sin PR.

**Tareas asignadas**

| Tarea | Responsable | Issue |
|:-|:-|:-|
| Documentación de la API | Santiago Siena | A abrir |
| Evidencia de ejecución de los tests automáticos | Juan Ignacio Esterri | A abrir |
| Video demo de la aplicación | Santiago Siena | A abrir |
| Deploy y credenciales | Santino Gallo | A abrir |
| Membresía Pro como pago único | Santino Gallo | A abrir |
| Merge `develop` → `main` y apertura de los issues faltantes | Santino Gallo | — |

**Pendientes para la próxima**

- Crear en el GitHub Project los ocho issues que se trabajaron sin abrirlos y
  vincularlos a sus pull requests.
- Definir la plataforma de deploy.

---

### 10/09 al 21/09/2026 — Feed social, tests y listas personalizadas

**Participantes:** Santino Gallo, Juan Ignacio Esterri, Santiago Siena
**Evidencia:** PR #13 a #19

**Temas tratados**

- CUU 4 de la propuesta: feed social y estadísticas avanzadas, que necesita
  saber a quién sigue cada usuario.
- Tests automatizados que pide la cátedra para la aprobación.
- Alcance voluntario: ranking de usuarios más activos y listas personalizadas.
- `/lists` mostraba datos fijos, con portadas que salían de un servicio externo
  en runtime.

**Decisiones**

- Se agrega la relación recursiva `FOLLOWS` sobre `USERS`: el seguimiento es
  unidireccional y no necesita que la otra parte lo acepte.
- El feed de `/reviews` es público, con un toggle Comunidad / Amigos.
- Las estadísticas avanzadas ("Tu año en música") salen de
  `GET /api/reviews/stats/me`, solo para `PRO` y `ADMIN`; el service relee el
  rol de la base. Un `FREE` ve una vista previa bloqueada. Los gráficos se hacen
  en SVG propio, sin dependencias nuevas.
- Tests: un test de los schemas de Zod por integrante (`auth`, `album` y
  `review`), uno de integración del login contra MySQL con Supertest, tests de
  componente con React Testing Library y un E2E del login con Playwright.
- El ranking ordena por un puntaje que combina reseñas publicadas y seguidores.
- Las listas son siempre públicas y son de álbumes **o** de canciones: lo dice
  `LISTS.type`, y los ítems van en dos tablas intermedias, `LIST_ALBUMS` y
  `LIST_SONGS`. Armarlas es un beneficio Pro; un `FREE` las ve y les da
  "me gusta".
- Para evitar el PR #13, que juntó tres ramas encadenadas, las ramas salen de
  `develop` en paralelo.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Seguimiento entre usuarios | Santino Gallo | PR #13 |
| Feed social (CUU 4, parte 1) | Santiago Siena | PR #13 |
| Tests automatizados de las dos apps | Juan Ignacio Esterri | PR #15 |
| Estadísticas avanzadas (CUU 4, parte 2) | Santino Gallo | PR #15 |
| Ranking de usuarios más activos | Juan Ignacio Esterri | PR #16 |
| Listas personalizadas de álbumes y de canciones | Santiago Siena | PR #17, #18 y #19 |

**Pendientes para la próxima**

- Repartir los entregables de documentación de la aprobación (ver la minuta del
  22/09).

---

### 09/09/2026 — Planificación de la entrega de regularidad

**Participantes:** Santino Gallo, Juan Ignacio Esterri, Santiago Siena

**Temas tratados**

- Revisión del estado del proyecto contra el alcance comprometido en la
  [propuesta](../proposal.md), de cara a la entrega del 12/10 al 16/10.
- Faltantes de documentación detectados: no existía el directorio `docs/`, el
  `README.md` de la raíz seguía siendo el enunciado del fork y la propuesta no
  tenía los links a los pull requests.
- Estado del CRUD de Plan de membresía: completo en el backend, sin pantalla de
  administración en el frontend.

**Decisiones**

- Se crea el directorio `docs/` con este archivo, el
  [tracking](tracking.md) y el [estado del alcance](estado-alcance.md), y se lo
  enlaza desde el README del proyecto.
- El `README.md` de la raíz pasa a ser el del proyecto, con las instrucciones
  para levantarlo; el enunciado de la cátedra se conserva en
  [`docs/enunciado.md`](enunciado.md).
- Se agrega la pestaña "Planes" al panel de administración, para cerrar el CRUD
  de Plan de membresía.
- La base de datos se mantiene en MySQL local, según lo conversado con la
  cátedra.

**Tareas asignadas**

| Tarea | Responsable | Issue |
|:-|:-|:-|
| Documentación del proyecto (`docs/`, README raíz, links a los PR) | Santino Gallo | — |
| UI de administración del CRUD de Plan de membresía | Santino Gallo | A abrir |
| Reemplazar los datos fijos de `/members` y `/lists` por datos de la API | A definir | A abrir |
| CUU 4 — Feed social y estadísticas avanzadas | A definir | A abrir |

**Pendientes para la próxima**

- Repartir el CUU 4 y los tests automatizados entre los tres integrantes.
- Abrir el pull request de la entrega (`develop` → `main`) y describir ahí el
  epic de membresía, que entró sin PR.
- Definir plataforma de deploy y quién lo hace.

---

### 01/09 al 05/09/2026 — Membresía y detalle de reseña

**Participantes:** Santino Gallo, Santiago Siena
**Evidencia:** commit `21da334`, PR #12

**Temas tratados**

- CUU 2 de la propuesta: upgrade a Pro con pasarela de pago.
- La reseña necesitaba una página propia para poder compartirla.

**Decisiones**

- Pasarela: MercadoPago Checkout Pro en sandbox, con webhook de confirmación.
- A MercadoPago se le habla con `fetch`, sin el SDK: son dos llamadas y así se
  ve qué se manda.
- La membresía es mensual con renovación manual y no con débito automático,
  porque el cobro recurrente es otro producto de MercadoPago. Se reemplazó el
  22/09 por el pago único.
- La reseña tiene una página de detalle pública, que es el destino del enlace de
  "compartir".

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Epic de membresía: planes, suscripciones y pagos | Santino Gallo | `21da334` (entró sin PR) |
| Detalle de reseña y pestañas de ítems calificados | Santiago Siena | PR #12 |

**Pendientes para la próxima**

- El epic de membresía entró por un commit directo a `develop`: hay que
  describirlo en el PR de la entrega.

---

### 20/08 al 28/08/2026 — CRUDs de catálogo y reseñas

**Participantes:** Santino Gallo, Juan Ignacio Esterri, Santiago Siena
**Evidencia:** PR #6 a #11

**Temas tratados**

- CRUDs del alcance mínimo: artista, género, álbum, canción y reseña.
- Borrar un usuario eliminaba la fila y se llevaba puestas sus reseñas.
- El PR #6 se mergeó contra `main` en vez de `develop`.

**Decisiones**

- La baja de usuario es lógica (`state = 'suspended'`), con un endpoint para
  reactivarla. El merge en `main` se revierte y el cambio vuelve a entrar por
  `develop`.
- El contenido de catálogo que carga un `PRO` entra en `pending` y lo aprueba o
  rechaza un `ADMIN`.
- Los géneros no pasan por moderación: lecturas públicas y escritura solo de
  `ADMIN`.
- Una reseña apunta a un álbum o a una canción, nunca a los dos, y hay una sola
  por usuario e ítem.
- El "me gusta" se modela como relación N:M `REVIEW_LIKES` y el comentario como
  entidad débil `REVIEW_COMMENTS`, en vez de un contador.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Baja lógica de usuarios | Santino Gallo | PR #6 |
| CRUD de artista con circuito de propuestas | Juan Ignacio Esterri | PR #7 |
| CRUD de género y su ficha | Santiago Siena | PR #8 y #9 |
| CRUD de álbum y canción, colas de solicitudes y explorador | Juan Ignacio Esterri | PR #10 |
| CRUD de reseña con likes y comentarios | Santiago Siena | PR #11 |

**Pendientes para la próxima**

- CUU 2: membresía Pro con pasarela de pago.

---

### 11/08 al 19/08/2026 — Backend, catálogo inicial y autenticación

**Participantes:** Santino Gallo
**Evidencia:** commit `93a7832`, PR #1 a #4

**Temas tratados**

- Estructura del backend y creación de la base de datos.
- De dónde sale el catálogo inicial de géneros, artistas, álbumes y canciones.
- Login propio con niveles de acceso.

**Decisiones**

- Arquitectura en capas estricta: `routes → controller → service → repository →
  entity`, con `entities/` fuera de las features.
- La base propia es la única fuente de verdad en runtime: ninguna parte del
  sistema consulta APIs de música mientras funciona.
- El catálogo se carga desde **Deezer** y no desde Spotify: endpoints públicos,
  géneros a nivel álbum y términos de uso que permiten guardar los datos.
- El seed se parte en dos etapas: `seed:fetch` baja los datos una sola vez y
  `seed` los carga sin internet, de forma idempotente. No se agrega columna para
  el id externo.
- Autenticación con JWT propio y bcrypt, con tres roles: `FREE`, `PRO` y
  `ADMIN`.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Base de datos y estructura del backend | Santino Gallo | `93a7832` |
| Seed del catálogo desde Deezer | Santino Gallo | PR #1 |
| Autenticación y CRUD de usuario | Santino Gallo | PR #2 |
| Panel de administración y perfil de usuario | Santino Gallo | PR #3 y #4 |

**Pendientes para la próxima**

- Repartir los CRUDs de catálogo y reseñas por feature: artista, álbum y
  canción para Esterri; género y reseña para Siena.

---

### 08/07 al 17/07/2026 — Estructura del proyecto y landing

**Participantes:** Santino Gallo, Juan Ignacio Esterri
**Evidencia:** commits `d3d1fb1` a `92b5e63`, `5458544`

**Temas tratados**

- Arranque del desarrollo sobre el fork del repositorio de la cátedra.
- Interfaz pública de la aplicación y pantallas de acceso.

**Decisiones**

- Monorepo con las carpetas `frontend/` y `backend/`, comunicadas por una API
  REST.
- Frontend en Vite + React con TypeScript y SASS con arquitectura 7-1.
- Se corrigen las inconsistencias con las pautas del enunciado detectadas en la
  landing.

**Tareas asignadas**

| Tarea | Responsable | Evidencia |
|:-|:-|:-|
| Estructura base del monorepo y landing page | Santino Gallo | `d3d1fb1` … `92b5e63` |
| Interfaz de login y registro | Juan Ignacio Esterri | `5458544` |

**Pendientes para la próxima**

- Crear la base de datos y la estructura del backend.

---

<!--
Para agregar una minuta nueva: copiar el bloque de formato de arriba y sumarla
acá, de la más reciente a la más antigua.
-->
