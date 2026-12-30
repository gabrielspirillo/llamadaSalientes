# Panel, avisos y Futura

## Marca por clínica (white-label)

Futura (super-admin) le puede poner a cada clínica **su nombre y su logo**, y esa
clínica ve esa marca en todo el panel. Se gestiona desde `/dashboard/futura`, en
el botón **Marca** de cada ficha.

**Migración**: `supabase/migrations/0025_tenant_branding.sql`. Columnas
`tenants.logo_url` (lo que se pinta) y `tenants.logo_path` (la key en el bucket,
necesaria para borrar el objeto anterior al reemplazarlo — sin ella cada cambio
de logo deja un huérfano público para siempre).

**Quién puede**: sólo `isSuperAdmin` (miembro del tenant de Futura). La clínica
no toca su propia marca. El gate se comprueba en el servidor en las tres vías:
`renameClinicAction`, `removeClinicLogoAction` y `POST /api/futura/branding/logo`.

**El logo lo persiste el servidor, no el cliente.** El endpoint sube el archivo
*y* escribe `logo_url`/`logo_path`; no devuelve la URL para que el navegador la
mande en un guardado aparte. Si lo hiciera, cualquiera con sesión podría escribir
una URL arbitraria en `logo_url` y el panel la pintaría.

**Nada de SVG** (`lib/branding.ts`): es HTML ejecutable y el logo se sirve desde
un bucket público y se pinta dentro del panel. Allowlist: PNG, JPG, WEBP, AVIF,
GIF, hasta 2 MB.

**La key lleva un UUID**, no un nombre fijo por clínica: los objetos se sirven con
`Cache-Control: max-age=3600`, así que reescribir la misma key dejaría el logo
viejo en el navegador hasta una hora después del cambio.

**El nombre se escribe en los dos sitios**: `tenants.name` y la organización de
Clerk (que es lo que dibuja el `OrganizationSwitcher` del sidebar). Primero la
base, después Clerk; si Clerk falla el cambio no se pierde y la acción devuelve
`warning` en vez de `error` — decir "error" ahí haría que se reintentara un
cambio que ya está hecho.

**Sin logo propio se dibuja la marca FUTURA**, no el nombre de la clínica: el
producto sigue siendo Futura y el nombre ya se lee justo debajo, en el selector
de organizaciones. Al cambiar la marca hay que invalidar el **layout**
(`revalidatePath('/dashboard', 'layout')`), no sólo la página: el sidebar y el
topbar viven ahí.

## Equipo Futura (super-admins) y clínicas archivadas

**Ser super-admin = ser miembro de la organización de Futura en Clerk**
(`isSuperAdminTenant`, `lib/modules.ts`). En `/dashboard/futura`, la tarjeta
**Equipo Futura** da acceso por correo (`addFuturaMemberAction`): si la persona
ya tiene cuenta entra al momento como `org:admin`; si no, le llega una
invitación de Clerk. Para ver el panel tiene que elegir la organización de
Futura en el selector. "Quitar" la saca de la organización; nadie se puede
quitar a sí mismo.

**Archivar** (`lib/tenants/archive.ts`) deja la clínica fuera de servicio sin
borrar nada: `tenants.status = 'archived'`. Corte de servidor en
`getCurrentTenant` (lanza `TenantArchivedError`; el layout pinta
`ArchivedClinicNotice`), así que no hay página, acción ni API de esa clínica
que funcione. Al archivar se cancelan recordatorios `SCHEDULED`, ofertas de
lista de espera y de adelanto pendientes (y sus bloqueos de reserva); y
`isTenantArchived` (caché 1 min) frena al asistente de WhatsApp, los envíos de
recordatorios y ofertas, la confirmación del día, los adelantos y las rutinas
(`listActiveTenantIds` excluye archivadas). Futura no puede "Gestionar" una
archivada: sólo restaurarla. ⚠️ La voz no se corta: el número vive en Retell y
Zadarma, hay que apagarlo allí.

**Eliminar** sólo existe para una archivada y exige escribir el nombre exacto
(se compara en el servidor). Borra la fila de `tenants` —todas las FK son
`ON DELETE CASCADE`, así que se va todo lo suyo— y después la organización de
Clerk (si Clerk falla, se avisa para borrarla a mano). La organización de
Futura no se puede archivar ni eliminar.

## Novedades del panel (pop-up de funciones nuevas)

Para contarle a la clínica una función nueva o un cambio de costumbre sin
depender de una llamada. Migración `0069_novedades_y_atendida.sql`.

- **El catálogo vive en el código** (`lib/announcements/catalog.ts`, puro, con
  tests en `tests/unit/novedades.test.ts`): id, fechas de publicación y
  caducidad, público (`all` | `care_profile`), rutas donde sale, textos y una
  ilustración opcional (`visual`, dibujada en
  `components/dashboard/announcement-center.tsx`). **Un id nunca se reutiliza**:
  es la memoria de quién ya lo vio.
- **Lo que hizo cada persona** va en `announcement_views` (tenant, usuario,
  aviso): «Entendido» = `DISMISSED`, no vuelve; «Recordar más tarde» o cerrarlo
  = `SNOOZED` durante `SNOOZE_HOURS` (3 h).
- `AnnouncementCenter` (montado en el layout, nunca para Futura ni
  impersonando) pide `GET /api/announcements` 2,5 s después de cargar, fuera
  del camino crítico, y enseña uno cada vez, sólo en su ruta, nunca encima de
  otro diálogo. La API devuelve lista vacía si algo falla: un aviso no puede
  estorbar el trabajo.
- Primer aviso (10/11/2026, Respinens): **«Marca cada sesión como Atendida»**.
  La `0069` añade `COMPLETED` a los `visibleStatuses` de las clínicas con
  estados propios: sin ese botón, Raquel pulsaba «Agendada» al terminar cada
  sesión (lo destapó la auditoría de `updateAppointmentAction`) y la cita
  confirmada volvía a Agendada. `inactivePatients` sigue contando como visita
  toda cita pasada no anulada ni faltada en esas clínicas: su historia
  anterior no lleva COMPLETED.

## Tarjetas de arriba del panel (clínica con agenda propia, 14/11/2026)

`components/dashboard/pulse-tiles.tsx`, datos en `getAgendaPulse` y reglas
puras en `lib/data/analytics/value-model.ts` (tests `panel-valor`). Cuatro:
**Citas hoy** (anillo de confirmadas y la siguiente hora), **Recuperado este
mes** (ofertas de hueco aceptadas × lo cobrado en esa cita, o el precio del
tratamiento, o el precio medio de la clínica; barras de 8 semanas), **Horas
ahorradas este mes** y **Citas del asistente** (de cada 10 citas, cuántas dio;
mensajes respondidos y % de noche o fin de semana). Sustituyeron a Ocupación y
Faltas y anulaciones (la tendencia de faltas sigue en el gráfico de abajo).
- ⚠️ **Las horas son una ESTIMACIÓN y la tarjeta lo dice** («estimado», con
  los minutos por tarea en el `title`): `MINUTES_PER` (1,5 min por respuesta,
  3 por cita dada, 2 por recordatorio del día, 3 por oferta de hueco). Lo
  medido son los conteos. Los recordatorios del día y las ofertas salen como
  `HUMAN`, así que no se cuentan dos veces con las respuestas (`AGENT`).
- Todo se anima una vez al entrar y sólo con `transform`/`opacity`.
- **Bloques de abajo** (`business-blocks.tsx`, datos en
  `lib/data/analytics/business-pulse.ts`, reglas puras en `month-model.ts`, tests
  `panel-mes`): **Tu mes** (anillos tipo Apple Watch: sesiones y familias nuevas
  frente al mes pasado entero, y agenda llena de los próximos 7 días),
  **Ingresos del mes** (línea acumulada frente al mes pasado; sesión = cita
  pasada no anulada ni faltada, a lo cobrado o al precio de su tratamiento, o
  al precio medio) y **Familias atendidas** (distintas este mes, nuevas y las
  que ya venían). Sustituyen a Faltas por semana, Citas por semana y Top
  tratamientos en las clínicas con agenda propia. La comparación es siempre
  con el MISMO punto del mes anterior (el 14 contra el 14).
- ⚠️ Se descartó «familias con próxima cita»: en Respinens (reservan por
  episodio) daba un 12 % y desmotivaba sin decir nada útil.
- **Bloque «Hoy» sin citas**: tira de los 7 días siguientes (`WeekStrip` en
  `today-board.tsx`, `buildWeekStrip`): cápsula llena según lo reservado sobre
  el horario (días especiales incluidos), primera hora y horas libres.
- **Son los de TODAS las clínicas y los del «Ver ejemplo»** (14/11/2026): el
  bloque «Hoy», las cuatro tarjetas y los tres bloques ya no dependen de
  `tenantHasAgenda`; una clínica sin agenda propia los ve a cero. El ejemplo
  sale de `lib/data/analytics/demo-pulse.ts` (fijo, sin base). Las tarjetas y
  gráficos de antes (no-show 90 días, Top tratamientos…) sólo quedan de
  respaldo si fallan las consultas.
- Los trazos de anillos y líneas usan `pathLength="100"` + `.ring-fill`
  (globals.css), una sola vez. Importes con `AnimatedNumber grouping`
  ("5.040 €": en es-ES las 4 cifras no llevan punto por defecto).

## Centro de avisos: la campana (14/11/2026)

`components/dashboard/notification-center.tsx`, montado en `topbar.tsx`. Antes
sólo enseñaba las llamadas del agente; ahora junta lo que pide algo a alguien.
Lo puro en `lib/notifications/model.ts` (tests `avisos`), lo que lee en
`lib/notifications/feed.ts`, API `GET /api/notifications` y
`POST /api/notifications/dismiss`.

- **Fuentes**: las tarjetas del chat interno (`im_messages` con `kind = EVENT`,
  7 días) de los eventos de `EVENT_CATEGORY` (llamada perdida, sin confirmar /
  `NEEDS_CALL`, traspaso de WhatsApp, cita anulada o faltada, firma,
  cumpleaños, canal caído), las llamadas del asistente, **fichas con el mismo
  nombre** en `patients` (sólo admin) y las tareas propias de hoy o vencidas.
  Un evento nuevo que deba avisar se añade a `EVENT_CATEGORY`; los botones salen
  de las `actions` de la propia tarjeta (llamar, abrir, «Crear tarea» con
  `/api/messages/:id/to-task`).
- **Por hacer / Actividad / Menciones**: lo que pide algo (`ACTIONABLE`) va
  aparte de lo que sólo informa.
- **Descartar es por persona y se guarda** (`notification_dismissals`, migración
  `0076`; clave estable `ref`: `im:<id>`, `call:<id>`, `dup:<hash de fichas>`,
  `tasks:<día>:<n>`). El aviso de duplicados vuelve sólo si cambian las fichas.
  En móvil se descarta deslizando a la izquierda.
- **«Sin ver»** = `ref` que no está en `localStorage` (`futura.notif.seenRefs`):
  los avisos calculados (duplicados, tareas) no tienen hora real.
- Sin avisos: orbe de cristal con ondas (`.notif-ripple`, `.notif-orb`), sólo
  mientras el panel está abierto y vacío.

**Línea del día** (bloque «Hoy», `components/dashboard/day-ribbon.tsx`, cliente):
la jornada a escala sobre la rejilla de horas. Cada cita es un tramo del ancho
de su duración (`TodayItem.minutes`): hecha = menta, faltada = rosa, en curso =
se rellena por dentro con un brillo que la recorre, siguiente = borde menta,
primera visita = borde miel. El «ahora» es una píldora con la hora que avanza
sola cada 30 s (sólo con la pestaña visible) y entra deslizándose
(`.day-now`, sin `to`). Al pasar por un tramo sale su hora y nombre, y la
píldora se aparta (`group-has-[a:hover]`). En móvil, una hora sí y otra no.
Sólo transform/opacity (`.ribbon-*` en globals.css). ⚠️ **El carril de tarjetas
lleva `pb-10` + `-mb-5`**: un `overflow-x` recorta también en vertical y la
sombra de «Siguiente» salía cortada. «Revenue por canal» sólo sale ya en el respaldo sin pulso (repetía «Recuperado»).

## Uso de la plataforma (sólo Futura)

`/dashboard/futura/uso` (botón **Uso de la plataforma** en Panel Futura, gate
`isSuperAdmin`). Para saber cuánto usa cada clínica el panel, qué usa y qué no,
y a quién hay que llamar antes de que se enfríe. Migración `0064_uso_plataforma.sql`.

- **Tiempo activo, no tiempo con la pestaña abierta.** `UsageBeacon` (montado
  en el layout del panel, nunca para super-admins) late cada 60 s a
  `POST /api/usage/beat` sólo con la pestaña visible y actividad (ratón,
  teclado, scroll, toque) en los últimos 3 min. Cada latido suma 1 minuto en
  `usage_minutes` (tenant, usuario, día local de la clínica, sección).
  Dedupe en servidor: si el usuario ya sumó hace < 50 s en ese día, no suma
  (dos pestañas no cuentan doble). Sin Redis a propósito: `getRedis` reintenta
  sin fin y colgaría la petición. El endpoint siempre devuelve 204 y nunca
  lanza.
- **Sección** = prefijo de ruta (`lib/usage/sections.ts`, con tests). Rutas
  nuevas del panel caen en `other` hasta que se añadan a `RULES`.
- **Lo que HACEN** se cuenta en las tablas de cada módulo, no en `audit_logs`
  (`lib/usage/report.ts`, una consulta `union all`): citas por origen (panel /
  asistentes / recuperadas), notas, WhatsApp equipo vs asistente, tareas
  manuales, facturas, cobros, consentimientos, finanzas, chat interno,
  enseñanzas. "Trabajo automatizado" = acciones de asistentes y huecos
  recuperados sobre el total.
- **Riesgo**: `inactive` (sin uso en 7 días), `dropping` (< 50 % del período
  anterior con ≥ 1 h antes), `never`. Futura y las archivadas no cuentan.
- ⚠️ En SQL crudo con postgres-js, las fechas van como string ISO con
  `::timestamptz`, no como `Date` (revienta), y `day` como alias necesita `as`.
