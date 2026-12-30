# Agenda, huecos y confirmación del día

## Módulo Agenda (core, sin gate de `enabled_modules`)

Sección `/dashboard/agenda` (label "Agenda"). La agenda de los profesionales
pasa a ser de la plataforma: hasta aquí vivía en GoHighLevel y el panel sólo
leía una réplica (`appointments_cache`).

**Migración**: `supabase/migrations/0026_agenda_profesionales.sql`. Tablas
`professionals`, `professional_treatments`, `professional_shifts`,
`professional_time_off`, `agenda_appointments` y `clinical_notes`.

**La duración la pone el tratamiento; la rejilla, sólo dónde empieza la cita.**
`professionals.slot_granularity_minutes` es NULL por defecto (migración 0027) y
eso significa *automático*: el paso es la duración de la cita, así que el día se
encadena solo (con 45 min: 9:00, 9:45, 10:30…). Un valor explícito (15, 20, 30,
60) sólo sirve para lo único que aportaba: encajar citas cortas en los ratos que
dejan las largas, a costa de ofrecer el doble de opciones por teléfono. El
descanso entre citas (`buffer_minutes`) es cosa aparte y **0 es válido y es el
defecto**: una cita pegada a la siguiente.

**Convenciones que no se negocian**:
- Días de la semana **ISO** (1 = lunes … 7 = domingo), igual que `lib/tasks/tz.ts`.
- El horario de trabajo son **minutos desde medianoche en hora local** de la
  clínica (`start_minute`/`end_minute`): "los martes de 9 a 14" es una hora de
  pared y tiene que seguir siendo las 9 después del cambio de horario. Las citas
  y los bloqueos sí son instantes (`timestamptz`).
- El panel manda **día + minuto locales**, no un instante: convierte el servidor
  con la timezone de la clínica (`resolveStart` en `lib/agenda/service.ts`). Si
  convirtiera el navegador, quien agenda desde otra zona crearía la cita corrida.

**Piezas**:

| Fichero | Qué resuelve |
|---|---|
| `lib/agenda/availability.ts` | Motor de huecos. Puro: franjas + citas + bloqueos + rejilla, colchón, antelación mínima/máxima. Con tests unitarios (DST incluido). |
| `lib/agenda/queries.ts` | Lecturas: profesionales, calendario por rango, disponibilidad, pacientes y ficha. |
| `lib/agenda/service.ts` | Escrituras con validación: alta de profesional, horario, bloqueos, citas, notas. |
| `lib/agenda/auth.ts` + `access.ts` | Quién puede qué. `access.ts` va aparte para que `lib/tasks/auth.ts` lo use sin ciclo. |
| `lib/agenda/agent.ts` + `voice.ts` | Lo que ven y hacen los agentes virtuales. |
| `lib/agenda/view.ts` | Modelo de vista del calendario (el servidor sitúa cada cita en su día y minuto locales). |

**Alta del profesional: asistente por pasos** (`components/agenda/professional-dialog.tsx`).
Cinco pantallas cortas en vez de un formulario de dieciséis campos con scroll:
quién · acceso · qué hace · horario · huecos. Al **editar** sólo salen tres
(quién, acceso, huecos): los tratamientos y el horario tienen su propio editor
en la ficha, y repetirlos daría dos sitios donde cambiar lo mismo.
- **Del equipo, no a mano**: un desplegable trae a los miembros del panel con
  nombre, email y teléfono (`lib/agenda/team.ts`, que cruza Clerk con la app).
  Elegir a alguien rellena la ficha *y* vincula su usuario — que es lo que hace
  que luego vea su propia agenda. A quien ya es profesional se le marca y no se
  puede elegir dos veces.
- **Tratamientos desde el propio modal**: se marcan los del catálogo y, si la
  clínica no tiene ninguno, se dan de alta ahí mismo con su duración
  (`createTreatmentQuickAction`). Quedan en el catálogo de la clínica, así que
  los agentes virtuales pasan a conocerlos.
- El profesional se crea primero y después se le aplican tratamientos y
  horario. Si algo de eso falla no se tira el alta: se avisa de qué quedó
  pendiente para rematarlo en su ficha.

**Quitar a un profesional** (`deleteProfessional` / `previewProfessionalDeletion`):
`agenda_appointments` y `clinical_notes` cuelgan con ON DELETE CASCADE, así que
borrar a alguien con historial se llevaría por delante la historia clínica de
sus pacientes. Por eso el diálogo pregunta primero qué arrastra:
- Sin citas ni notas (un alta equivocada) → se borra y no queda rastro.
- Con historia → **baja lógica**: desaparece del calendario y de lo que ofrecen
  los agentes, su historia sigue en la ficha de cada paciente, y se puede
  reactivar. El borrado duro se rechaza en el servicio, no sólo en la UI.

**Quitar a un paciente o contacto** (`RemovePatientButton` en Agenda →
Pacientes, en la ficha y en el contacto de WhatsApp; lógica en
`lib/patients/removal.ts`). Sólo admin. Se puede quitar a cualquiera, tenga o
no historia: el diálogo enseña antes lo que se va (citas, notas, cobros,
consentimientos, mensajes) y, con historia, pide escribir BORRAR. Los
recordatorios pendientes de sus citas se cancelan. **Las facturas emitidas no
se borran nunca** (documentos legales numerados): quedan en Finanzas sin
paciente enlazado.

**Roles**:
- `admin` de la clínica y Futura: configuran profesionales, horarios,
  tratamientos y bloqueos. Futura entra impersonando y `getCurrentTenant` ya
  devuelve la clínica gestionada, así que puede tocar la agenda de cualquiera.
- `operator` (recepción): ve todas las agendas y crea/mueve/cancela citas.
- `viewer`: mira.
- **Profesional con `panel_access = 'AGENDA_ONLY'`**: su agenda, sus pacientes y
  sus notas. Nada más. El cierre es de servidor en tres capas: el layout del
  panel redirige a `/dashboard/agenda` (el pathname llega por la cabecera
  `x-pathname` que pone el middleware), `requireTaskRole` rechaza cualquier
  escritura del resto del panel, y las acciones de agenda comprueban que el
  profesional es suyo (`assertProfessionalInScope`).

**El rol sale de Clerk cuando no hay fila local.** `tenant_memberships` es una
caché que llena un webhook; si ese webhook no corrió, el administrador quedaba
degradado a operador y no podía ni abrir la configuración de su propia agenda.

**Solapamiento**: cada escritura de cita toma un `pg_advisory_xact_lock` por
profesional. Sin él, la recepcionista y el agente de voz leen la agenda libre a
la vez y el paciente se encuentra a otro en el sillón.

**Los agentes virtuales ven la agenda.** `lib/retell/tools.ts` (voz, saliente y
WhatsApp comparten dispatcher) consulta primero la agenda interna y sólo cae a
GoHighLevel si la clínica no tiene ningún profesional con la agenda encendida:
`agendaCheckAvailability`/`agendaBookAppointment` devuelven `null` y el flujo de
siempre continúa. Novedades para el agente: `list_professionals`,
`professional_name` en `check_availability` y `professional_id` en
`book_appointment` (lo devuelve `check_availability` entre corchetes, igual que
el `start_time`). El prompt de WhatsApp y las variables de Retell incluyen la
lista de profesionales (`{{professionals}}`); si la clínica no usa la agenda
interna va vacía, para que el agente no se invente nombres.

**Las tools de Retell NO están en este repo: viven en el LLM de cada agente,
dentro de Retell.** Que la app sepa responder `list_professionals` no sirve de
nada si el LLM no la tiene declarada — nunca la va a llamar. Por eso hay un
script que las reconcilia contra la API de Retell:

```
tsx --import ./worker/preload.ts scripts/retell/sync-agenda-tools.ts          # aplica
tsx --import ./worker/preload.ts scripts/retell/sync-agenda-tools.ts --check  # sólo comprueba (código 1 si falta algo)
```

Es idempotente y hay que volver a correrlo **cada vez que se da de alta una
clínica con agente propio**. Resuelve los LLM por tres vías: `retell_llm_id` de
`agent_configs`, `retell_agent_id` (preguntándole a Retell cuál es su LLM) y los
agentes por defecto de env (`RETELL_DEFAULT_AGENT_ID`,
`RETELL_OUTBOUND_DEFAULT_AGENT_ID`, `FUTURA_DEMO_RETELL_AGENT_ID`).

⚠️ **Hoy (2026-09-08) ninguna clínica tiene agente propio en la base**: las filas
de `agent_configs` no traen `retell_agent_id` ni `retell_llm_id`, así que todas
caen a los agentes por defecto de env y en producción sólo hay **dos** LLM
atendiendo a todo el mundo (`llm_daa9e8aee1f24a30f0bfff908ed9` para el inbound y
el outbound por defecto, `llm_340dc20dc9c2dd9ec11273b5a430` para la demo). Los
dos quedaron sincronizados. Si el script te dice que revisó dos LLM y no tres o
diez, no está roto: es que sigue sin haber agentes por clínica.

Las variables de los agentes por defecto (`RETELL_*_AGENT_ID`) están sólo en el
env de `cliniq-web`, no en el del worker, así que correr el script dentro del
contenedor del worker sin pasárselas revisa únicamente los agentes que sí estén
en la base.

**Idempotencia**: `agenda_appointments.dedupe_key` con único parcial por tenant.
La voz usa `call:<retellCallId>:<start>` y WhatsApp `wa:<conversationId>:<start>`,
así que un reintento de webhook no deja dos citas.

**Historia clínica**: `clinical_notes`, atada a la cita cuando la hay y siempre
al paciente (`patient_key`: id del CRM, o teléfono normalizado, o email). Una
nota marcada como privada no la ven ni el resto del equipo ni los agentes.

**Bloqueos**: un bloqueo NO cancela las citas que caigan dentro; se avisa de
cuántas hay para que la clínica decida a quién llama.

## Funcionar sin CRM: la agenda propia es la fuente

GoHighLevel es **opcional**. Una clínica sin CRM conectado tiene que poder dar
de alta pacientes, agendar, recordar, recuperar huecos y ver sus métricas. Hasta
la migración de 2026-09-08 no era así: la agenda de la plataforma era una
**isla**, y todo lo demás colgaba de un único disparador, el webhook de citas de
GoHighLevel.

**El seguro que hay que respetar**: cada vez que se toque una cita de
`agenda_appointments`, los efectos los propaga `syncAppointmentEffects()`
(`lib/agenda/sync.ts`). Es el equivalente, para las citas propias, del webhook
`/api/webhooks/ghl/appointment`: espejo en la caché, recordatorios, tareas
automáticas, avisos en `#agenda`, hueco cancelado, oferta de lista de espera y
atribución de recuperación. Se llama desde `createAppointment`,
`rescheduleAppointment` y `updateAppointment`, **fuera de la transacción** (los
efectos leen por otra conexión y necesitan ver el commit). Nunca lanza.

- **Se dispara por TRANSICIÓN, no por estado.** `updateAppointment` lee el
  estado anterior antes de escribir. Sin eso, guardar una nota en una cita ya
  cancelada repetiría la tarjeta del chat y reabriría la oferta al paciente.
- **Un id de cita puede ser de dos orígenes.** Las columnas `ghl_appointment_id`
  de `appointment_reminders`, `cancelled_slots`, `waitlist_entries` y
  compañía guardan el id venga de donde venga: los de GoHighLevel son
  alfanuméricos de ~20 caracteres y los propios son UUID. `isInternalAppointmentId`
  (`lib/agenda/appointment-ref.ts`) es el ÚNICO sitio donde se decide cuál es
  cuál. El nombre de las columnas se dejó por lo que costaría renombrarlas en
  las seis tablas que las referencian; es deuda consciente.
- **La agenda de cada profesional hace de calendario**: `prof:<professionalId>`.
  `cancelled_slots` y la atribución emparejan hueco liberado con cita nueva por
  (calendario, hora), y sin esto la métrica de recuperación era cero.
- **Estados**: la caché se escribe con `completed` / `no_show` / `cancelled` /
  `confirmed`. Son las únicas palabras que satisfacen a la vez a las métricas
  (`lib/data/analytics/global.ts`) y a los ayudantes del webhook.

**El paciente de la plataforma** vive en `whatsapp_contacts`, que pese al nombre
es la libreta de contactos: única por (tenant, teléfono), con nombre, correo y
el id del CRM cuando lo hay. `lib/patients/registry.ts` es la puerta. No se creó
una tabla `patients` aparte para no tener dos libretas que se separan al día
siguiente. La identidad CLÍNICA es otra cosa: la `patient_key` de la agenda
(`lib/agenda/patients.ts`), con prioridad `ghl:` > `tel:` > `email:` > `anon:`.
`contactRefsFor()` devuelve todas las identidades de un contacto, que es como
las fichas del panel encuentran citas de los dos orígenes.

⚠️ `patients_cache` **no la escribe nadie**. Cuatro sitios la leían y salían
vacíos incluso con CRM: los dos barridos diarios de Tareas (presupuesto sin
cita, paciente inactivo) no creaban una sola tarea. Ahora salen de la agenda
(`lib/agenda/sweeps.ts`) y los nombres de `resolveContactNames()`.

**Las tools de los agentes no necesitan CRM** (`lib/retell/tools.ts`):
`register_patient` da de alta en la plataforma, `get_patient_info` responde con
la ficha local más el resumen de la agenda y `set_lead_email` guarda el correo
en la ficha. Ninguna dice ya "el CRM no está conectado": ese mensaje hacía que
el agente considerara la herramienta fallida y derivara a recepción. El único
mensaje que queda para ese caso es "la clínica no tiene su agenda configurada",
y sólo se llega a él sin agenda **y** sin CRM.

**El teléfono del paciente no depende del LLM.** `ToolContext.patientPhone` lo
lleva desde el canal. En voz sale de `metadata.direction`: en una saliente el
paciente es `to_number`, en una entrante es `from_number` — antes se cogía
siempre `to_number` y una llamada entrante daba de alta al paciente con el
número de la propia clínica.

## Huecos que se liberan: a quién se le ofrecen (adelantos)

Cuando se cancela una cita de la agenda propia, el hueco no va directo a la
lista de espera: antes se ofrece, de una familia en una, a quien ya tiene cita
y podría adelantarla. Módulos: `lib/agenda/advance-ranking.ts` (el orden, puro,
con tests en `tests/unit/agenda-adelanto-orden.test.ts`) y
`lib/agenda/advance-offers.ts` (la oferta: reserva, WhatsApp, respuesta,
caducidad). Tabla `advance_offers` (migración `0061`).

**El orden lo fijó la clínica y no se toca a la ligera**:

**En el mismo día no se mueve a nadie** (la clínica, 6/11: "eso ya me
encargo yo en clínica"; la flecha ↑ es "avisadme si se libera algo antes" en
DÍAS). Se quitaron las dos fases del mismo día que hubo (la de ↑ y la del
"resto desde la última hora").
0. Antes que nadie, el paciente que la clínica eligió desde su ficha con
   **"Prioridad"** (`slot_priority_requests`, migración `0063`;
   `lib/agenda/priority-requests.ts` + `PrioritySlotButton`): tenga o no cita.
   Un clic, sin fechas ni motivo (la clínica lo pidió así): queda activa
   hasta que tenga la cita o se desactive (`openEnded`, tope de 60 días);
   el profesional sólo se pregunta si hay más de uno. Si acepta, se le
   CREA la cita (`source = WAITLIST`) y le llegan los mensajes de
   confirmación de la clínica (`clinicBookingMessages`). Es "la niña que
   está muy malita" de Raquel (5/11).
1. Después, los **tres días siguientes**, uno a uno: primero quien
   tiene cita a **la misma hora** que el hueco, luego la de justo antes (una
   duración por encima), luego la de justo después. Con ↑ **o sin marca**
   (la clínica, 5/11: "por norma general la gente siempre quiere
   adelantar"; sólo queda fuera "no mover"); a igual hueco, primero ↑. A esa
   familia sólo le cambia el día, no la hora, y acepta más.
2. Sin nadie, el hueco sigue su camino de siempre: lista de espera.

Quien marcó **"no mover" no entra nunca**. Sólo citas posteriores al hueco,
del mismo profesional y que quepan en él. La casilla **"Ofrecerle el primer
hueco que se libere"** (`advance_priority`, migración `0062`) es la orden "si
se libera algo hoy, a X": esa cita va la primera dentro de su fase (↑ ámbar
en el calendario).

⚠️ **El hueco se comprueba LIBRE antes de cada oferta** (`slotIsFree`: sin
cita viva ni bloqueo ajeno sobre ese rato) y otra vez al aceptar. El 5/11/2026
se ofreció a tres familias un hueco de las 18:00 que seguía ocupado: la
cancelación que disparó la oferta era de una cita solapada con otra que seguía
en pie. Una cancelación ya no equivale a "hueco libre".

**Horario de ofertas: de 08:00 a 23:00** (Raquel, 10/11). Un hueco que se
libera de noche, o una oferta que caduca a deshoras, va a `advance_offer_queue`
(migración `0066`) y lo ofrece el tick a partir de las 08:00
(`flushNightOfferQueue`; sin nadie, lista de espera). Una oferta sólo sale si
sus 20 minutos terminan antes de las 23:00 (`isOfferHour`).
**"Ofrecerle el primer hueco que se libere"** (`advance_priority`) vale para
cualquier día posterior, no sólo los tres siguientes ni la misma hora, y va
antes que la fase de "misma hora" (el 9/11 una cita marcada se quedó sin
oferta por estar a otra hora). **La marca de adelantar sobrevive al cambio de
cita**: `book_appointment` con `replaces_appointment_id` copia
`advance_preference`/nota/prioridad a la nueva, y si la familia pidió aviso
antes de reservar (`conversationWantsEarlier`) la cita nace con
`wants_earlier`. Sin cita, `request_earlier_appointment` ya no deja prometer
"te avisamos": el asistente reserva y la marca va en la reserva.

**Respuestas ambiguas (11/11)**: un «sí»/«no» suelto sólo contesta a la
oferta si después de ella nadie más les escribió (`talkedAfterOffer`; no
cuentan la oferta, su recordatorio ni los mensajes que nombran la hora del
hueco) o si citan la oferta. Ese día la familia preguntó «¿hay algo más
pronto?», el asistente le dio el lunes, contestó «No, gracias» a esa lista y
el sistema cerró la oferta de hoy como rechazada. Y si con la oferta abierta
escriben «hola» o «¿hay algo antes?» (`asksAboutSlots`), se les recuerda la
oferta (`remindOffer`) en vez de pasar al asistente, que no la conoce. El
texto ya no dice «la cita … el mañana» (`withArticle`).
**Mientras el hueco está reservado para la cadena de ofertas, el asistente no
lo ofrece a nadie** («hoy no me queda nada»): es a propósito, para no darlo
dos veces. Si la clínica lo ofrece a mano en paralelo, puede acabar con dos
familias en el mismo hueco (pasó el 11/11: dos citas a las 19:30 en nueve
minutos).

**Cómo va la oferta**: el hueco queda **reservado con un bloqueo** de la
agenda (`professional_time_off`, motivo "Hueco reservado…") mientras la
familia contesta: **20 minutos** (la clínica: 2 h → 45 min el 5/11 → 20 min
el 6/11), o hasta 30 min antes del hueco si es antes. El WhatsApp lo dice con
sus palabras ("Si en un plazo de 20 minutos no tenemos respuesta, se ofrecerá
a otro peque", `validityLine`). **Nunca se le ofrece a la familia que dejó el
hueco** (mismo `patient_id`/`patient_key` que la cita liberada: el 6/11 una
madre cambió del miércoles al viernes y se le ofreció su propio miércoles) y
**una respuesta que cita OTRO mensaje no contesta la oferta**
(`quotedTextFrom`/`quoteIsForOffer`: su "sí, gracias" a la confirmación de la
cita devolvió la cita al miércoles). **Aceptado para HOY** → la cita queda
`CONFIRMED` con `appointment_day_of.outcome` (así no sale el recordatorio del
día un minuto después) y el "¡Hecho!" lleva las indicaciones del guion
`dayOf.confirmed` sin su primer párrafo (`dayOfReminderTailFromScript`), en un
solo mensaje. Se manda
por el WhatsApp de la clínica con dos opciones (1 Sí / 2 No; botones en
Cloud API, numeradas en Evolution). **Sí** → se quita el bloqueo, se mueve la
cita (`rescheduleAppointment`) y el hueco que deja se ofrece al siguiente con
la misma regla. **No** o sin respuesta (`expireAdvanceOffers`, en el tick de
cada 5 min) → siguiente familia; a quien ya rechazó ese hueco no se le vuelve
a ofrecer (una oferta CANCELADA porque el hueco se ocupó entre medias no
cuenta: si vuelve a liberarse se le ofrece otra vez). La respuesta a la familia
sale ANTES de pasar al siguiente. **Respuestas que llegan tarde**: mientras la
oferta siga SENT (el plazo venció pero la revisión de cada 5 min aún no pasó)
su "sí" vale; hasta 30 min después de caducar se le contesta que el plazo
terminó, con su cita, y queda con "quiere adelantar" (antes iba al asistente,
que no sabía nada de la oferta). Si la clínica le dio el hueco a mano o le
movió la cita mientras tanto, no le llega "dejamos vuestra cita como estaba"
(`familyAlreadyHandled`). Hay una prueba de extremo a extremo contra el
entorno de QA en el scratchpad de la sesión (`qa/e2e-adelanto-v2.ts`, 13
comprobaciones: nadie en el mismo día, día siguiente misma hora, texto de los
20 min, "sí" que cita otro mensaje, aceptación, hoy → confirmada con las
indicaciones en un solo mensaje).
Cada paso deja tarjeta en `#agenda`, y el panel cuenta los huecos
ofrecidos en "Requiere atención". **La reserva (`HOLD_REASON`, en
`lib/agenda/shared.ts`) frena a los agentes, no a recepción**:
`createAppointment` desde el panel y la disponibilidad `staff` la ignoran
(el 5/11 no se pudo meter a una familia por ella). En el calendario sale en
ámbar como "Reservado: oferta enviada" y la X para quitar cualquier bloqueo
está siempre visible (antes sólo con el ratón encima, y en tablet no salía).

## Días con horario especial (13/11/2026, Respinens)

La clínica atiende de tarde y algunos días sueltos abre también por la mañana
(o sólo por la mañana, o un sábado). Se configura en **Clínica → Días con
horario especial** (`settings/special-days-card.tsx`, sólo admin/Futura:
`canManageProfessionals`); migración `0072`, tabla
`professional_special_days` (una fila por profesional y día, `ranges` jsonb en
minutos locales). Lo puro en `lib/agenda/special-days.ts` y lo que lee y
escribe en `special-days-db.ts`, con tests (`agenda-dias-especiales`,
`dias-especiales-tarjeta`).

- ⚠️ **Un día especial SUSTITUYE el horario semanal de ese día** (no se suma):
  el motor recibe sus franjas como `ShiftRule` con `date` y `shiftsForDate`
  descarta las semanales de ese día. "Esa tarde también trabaja" se guarda
  como una franja más (precargada con su horario habitual de ese día).
- Lo usan TODOS los caminos: `getAvailability` (panel y agentes),
  `createAppointment`/`rescheduleAppointment` (fuera de horario), el filtro de
  horario de la clínica de los agentes (`openForAgents`: ese día manda el
  horario especial aunque la clínica "abra de tarde" o "cierre los sábados"),
  la reserva del agente, "no abrimos" (`specialDays` en `findAgentSlots`), el
  texto del horario que reciben los asistentes de WhatsApp y voz
  (`working_hours_plain/_text` + `closed_days_text` "salvo…") y la ventana
  del calendario.
- **Agenda compacta por franjas**: en un día especial cada franja se compacta
  aparte (`segmentOf` de `compactSlots`) y lo primero que se ofrece es lo mejor
  de la mañana y lo mejor de la tarde. Sin esto, las citas de la tarde dejaban
  la mañana fuera de la ventana de 2 h. Un día normal queda igual.
- Guardar avisa de las citas ya dadas que quedan fuera del nuevo horario (no
  se tocan, como un bloqueo). Para cerrar un día entero: Bloqueos.
- **Confirmación del día para citas de mañana**: una cita que empieza antes de
  la hora de anular (12:30) recibe sólo el recordatorio de las 08:00; ni avisos
  ("te reservamos hasta las 12:30") ni anulación (`nextDayOfStep`).
- Pendiente conocido: los recordatorios genéricos (`lib/reminders/quiet-hours`)
  usan sólo el horario semanal; con Respinens no importa (usa la confirmación
  del día).

## Confirmación obligatoria del día (Respinens)

`lib/care-profile/day-of-run.ts` + `day-of.ts` (puro, con tests). Secuencia del
día de la cita: recordatorio 08:00 → aviso 09:00 → el mismo aviso otra vez por
WhatsApp a las 10:00, 11:00 y 12:00 (`dayOf.callVia = 'whatsapp'`, migración
`0067`; sin esa clave los pasos de `callAt` son tareas de llamar) → anulación
12:30 sin respuesta. Estado en `appointment_day_of`.

⚠️ **La confirmación que vale es la del MISMO día** (lo pidió la clínica: "es
sólo el recordatorio; el martes lo volverás a recibir y ése sí hay que
confirmarlo"). Hasta el 10/11 tres cosas de antes del día tapaban el
recordatorio y la cita se quedaba sin confirmar: un "1" al asistente días antes
(`answerDayOf` marcaba la respuesta y la cita Confirmada), un "Enviar
recordatorio ahora" el viernes (dejaba `reminder_sent_at` y el del día no se
reclamaba) y la respuesta del día anterior de una cita movida. Ahora:
- **Estado que no se tocó hoy = de otro día**: el tick lo reinicia
  (`resetDayOfState`) antes de mandar, y una cita Confirmada antes del día
  vuelve a Agendada hasta que conteste.
- **Confirmar antes del día no confirma**: `answerDayOf` contesta "tomamos
  nota, ese mismo día te llegará el recordatorio" y no toca nada; la tool
  `confirm_appointment` lo dice como `early`.
- Confirmada HOY desde el panel (status CONFIRMED tocado hoy) no recibe nada.
- **Pasada la hora de anular no empieza la secuencia** (`nextDayOfStep`): un
  recordatorio a las 16:00 anularía la cita cinco minutos después.
- **Va SÓLO al teléfono que dio la cita** (`dayOfRecipients`; sin teléfono en
  la cita, el titular de la ficha). Del 10 al 11/11 iba a todos los tutores y
  Raquel lo pidió fuera: «que sólo le llegue al que agendó, como antes».

Prueba de extremo a extremo contra QA en el scratchpad de la sesión
(`qa/e2e-dia-cita.ts`, 9 casos, con hora simulada de las 09:00).
