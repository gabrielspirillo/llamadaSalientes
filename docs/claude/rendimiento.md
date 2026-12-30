# Rendimiento

## Rendimiento: lo que no hay que volver a romper

- **Nada del panel arranca en `opacity: 0` esperando a la hidratación.** El subárbol del dashboard lleva `data-instant-reveal` y se pinta visible; el reveal por scroll queda para la landing. Ese patrón hacía que el LCP real del panel fuera el fin de la hidratación.
- **Toda ruta del panel tiene `loading.tsx`.** Con rutas `force-dynamic` y sin él, el navegador se queda en la pantalla anterior durante todo el trabajo de servidor.
- **Nada de una query por fila.** El preview del inbox de WhatsApp eran 101 queries por render, refrescadas cada 8 s.
- **Las pestañas que son Server Components se resuelven por URL, no con `TabsContent`**: Radix sólo oculta con CSS, así que se ejecutan y se envían todas.
- **La auto-provisión no bloquea el render** salvo la primera vez; el resto va a `after()` o al cron del worker.
- **`recharts` y todo lo pesado entran por `next/dynamic`** (`components/dashboard/charts-lazy.tsx`). Un gráfico que importe `recharts` directo se salta el corte y mete la librería en el bundle de su ruta, aunque nadie mire esa pestaña.
- **Toda navegación da señal antes de que conteste el servidor.** Los enlaces
  del menú y las pestañas usan `NavLink` de `components/dashboard/nav-progress.tsx`,
  que pinta la barra de arriba y marca el ítem pulsado con `useLinkStatus`. Con
  todo el panel en `force-dynamic`, un `<Link>` pelado deja la pantalla idéntica
  cientos de milisegundos: se lee como que el clic no registró y la gente vuelve
  a pulsar, encolando otra navegación.
- **`experimental.staleTimes.dynamic` está en 30 en `next.config.ts`.** El
  default de Next 15 es 0 y el panel es todo dinámico: sin esto, volver a una
  sección recién visitada o pulsar «atrás» re-ejecuta el layout entero en el
  servidor. Si alguien lo quita, vuelve el «se tilda» al cambiar de sección.
- **El layout del panel es camino crítico de TODA página.** Envuelve sidebar,
  topbar y el contenido, así que hasta que termina no sale nada hacia el
  navegador, ni siquiera el `loading.tsx` de la ruta destino. Todo lo que no
  dependa de otra cosa va en la misma tanda (`Promise.all`); un `await` nuevo
  encadenado ahí se paga en cada navegación Y en cada `router.refresh()`.
- **Lo que se pide más de una vez por petición va en `cache()` de React**
  (`getCurrentTenant`, `resolveTenantRole`, `findProfessionalForClerkUser`,
  `internalUserIdFor`). Un gate nuevo que consulte por su cuenta vuelve a
  sumar round-trips idénticos al camino crítico.
- **Un listado nunca trae columnas que no pinta.** `listCalls` seleccionaba
  `SELECT *` y arrastraba `transcript_enc` —la transcripción entera, cifrada—
  en el listado de 100 filas sólo para tirarla.
- **Un contador es `COUNT(*)`**, no traer las filas y medir el array.
- **El escalonado de listas (`.stagger`) está capado a 300 ms en el CSS.** El
  tope vive en `animation-delay: min(...)` de `globals.css`, no en cada lista:
  la mitad de los usos a mano no capaban el índice y el elemento 14 aparecía
  840 ms tarde. Eso es contenido real retrasado, no decoración.
- **Nada que sondee corre con la pestaña en segundo plano.** Todo `setInterval`
  del panel comprueba `document.visibilityState`.

## Fluidez en Safari (17/11/2026, «se queda congelada»)

Raquel trabaja en Safari en un MacBook Air. Lo que se quitó y no debe volver:
- **`filter` en animaciones**: `rise` animaba `blur(6px)` en ~20 tarjetas a la
  vez y, con `both`, les dejaba un `filter` puesto para siempre. Las entradas
  van sólo con `transform`/`opacity` y relleno `backwards` (`fade-up`, `rise`,
  `.stagger`, `.rise-stagger`): con `both` cada fila quedaba como capa.
- **Manchas difuminadas animadas** (`blur-3xl` + `animate-drift/float`): ahora
  son `radial-gradient` estáticos.
- **Barras de desplazamiento propias en Safari**: van dentro de
  `@supports not (hanging-punctuation: first)` (sólo Safari lo soporta), así
  que Safari usa las nativas del Mac.
- **Prefetch al montar**: `NavLink` prefetcha al pasar el ratón o enfocar,
  nunca al aparecer (el menú y las pestañas lanzaban ~20 renders del layout en
  el servidor de golpe). Las filas de listas largas (Pacientes, WhatsApp) van
  con `prefetch={false}`. Un `<Link>` nuevo en una lista también.
- **Un solo escritor de `document.title`**: la campana. `useNotifications`
  también lo escribía y se pisaban en cada navegación.
- El respaldo de refresco del inbox de WhatsApp pasa de 25 s a 60 s (el SSE ya
  avisa al instante) y el de Recordatorios se pausa con la pestaña oculta.

## ⚠️ El congelamiento del 17/11/2026: bucle infinito en el título de la pestaña

La causa real de «la página no responde» (Chrome y Safari, escritorio y móvil,
sobre todo al abrir la ficha): el contador de avisos del título
(`notification-center.tsx`, desplegado el 16/11 a las 22:20) es un
`MutationObserver` sobre `<head>` que escribe `document.title`. Al navegar, Next
deja el título vacío un instante; se escribía «(9+) » y el navegador lo
devuelve como «(9+)» (quita el espacio final), así que nunca coincidía y se
reescribía sin fin, colgando la pestaña (reproducido en Chromium: 5.000
vueltas en medio segundo, título «(9+)»). Ahora: lo puro en
`lib/notifications/title.ts` (`titleBase`, `withUnread`, tests en
`titulo-pestana`), sin base no se escribe nada, y un cortafuegos desconecta el
observador si escribe más de 20 veces por segundo. **Un observador que escribe
en lo que observa tiene que escribir un punto fijo exacto, o es un cuelgue.**

Después se quitó el observador del todo: el contador es un `useEffect` sobre
`[unread, pathname]` que escribe el título como mucho tres veces por cambio de
sección (al momento, a 400 ms y a 1,5 s, por si Next pone el suyo tarde) y
nunca reacciona a sus propias escrituras. Tope «9+». Probado en Chromium y
WebKit con 40 navegaciones seguidas: una escritura por navegación, cero en
reposo. ⚠️ No volver a un `MutationObserver` sobre `<head>`.

## Sin dobles recargas y pestañas al día (17/11/2026)

- ⚠️ **Una Server Action que hace `revalidatePath` ya devuelve la página actual
  recalculada** (Next: `pathWasRevalidated` → la respuesta trae el RSC). Un
  `router.refresh()` después la pide OTRA vez entera: cada clic de la hoja de
  la cita pintaba la agenda dos veces y en el móvil se trababa. Se quitaron de
  la hoja de la cita y de la ficha (nota, anamnesis, cobro, marcas, aviso
  médico, tarjeta «Hoy», datos del paciente, prioridad, consentimiento). Sólo
  hace falta `router.refresh()` tras un `fetch` a un endpoint (p. ej. subir un
  comprobante) o una acción que no revalida. `registerPaymentAction` revalida
  también la agenda (se cobra desde la hoja).
- **Pestañas viejas tras un despliegue** (`VersionWatch`, montado en el layout,
  y `GET /api/version`): Next navega sin recargar CSS ni JS, así que una
  pestaña abierta desde la mañana seguía con los fallos arreglados. El build
  lleva `NEXT_PUBLIC_BUILD_SHA` (build-arg con `github.sha` en el workflow); si
  el desplegado es otro, el siguiente enlace que se pulse hace carga completa.
  Nunca recarga por sorpresa.
- Los enlaces de la hoja de la cita a la ficha van con `NavLink` (barra de
  progreso y precarga al tocar en el móvil).
- ⚠️ **Buscadores con sugerencias en iPad** (18/11/2026, «Nueva cita»): con la
  autocorrección, el teclado del iPad deja la palabra «a medio escribir» y la
  confirma DESPUÉS del toque en la sugerencia; ese cambio tardío devolvía el
  campo a «Heloi» y borraba al paciente elegido (parecía que la app no
  respondía). El campo lleva `autoCorrect="off"` + `spellCheck={false}` y lo que
  llega en el segundo siguiente a elegir con otro texto se ignora
  (`pickedRef` en `appointment-dialog.tsx`). Un buscador nuevo con lista de
  sugerencias tiene que hacer lo mismo.
