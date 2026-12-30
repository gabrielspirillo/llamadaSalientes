# Asistentes de WhatsApp y voz

## Banco de pruebas de los asistentes

`/dashboard/agent` ("Probar el asistente"), con una pestaña por canal
(`?canal=entrante|saliente|whatsapp`). Se prueba lo que atiende al paciente, no
una maqueta.

- **Entrantes** y **salientes** son llamadas web (WebRTC) contra Retell. Van
  separadas a propósito: **son agentes distintos y prompts distintos**
  (`resolveRetellAgentId(tenantId, role)`), así que probar el entrante no dice
  nada del saliente. El saliente además pide el nombre del paciente, que es el
  `{{patient_name}}` de su saludo, y le pasa `use_case`/`campaign_name`: sin eso
  arranca sin saber a qué llama.
- **WhatsApp** llama a `runWhatsappAgent`, el MISMO orquestador que atiende a los
  pacientes: mismo prompt, mismo modelo y las mismas tools. El orquestador no
  escribe en la base (de eso se encarga el job), así que la prueba no deja runs
  ni mensajes; las **tools sí son reales** y una cita reservada en la prueba
  queda en la agenda. La conversación simulada lleva `conversationId` con
  prefijo `sim-` para que su `dedupe_key` nunca choque con una real.
- La respuesta muestra la **traza**: intent y confianza, si deriva a una
  persona, y qué consultó antes de contestar. Es lo que distingue "acertó" de
  "se lo inventó".
- Los dos endpoints (`/api/retell/web-call`, `/api/agent/whatsapp-test`) exigen
  rol `operator`: cada prueba gasta minutos de Retell o tokens del LLM.

## Entrenar al asistente (core, sin gate de `enabled_modules`)

Sección `/dashboard/entrenamiento` (label "Entrenar asistente", dentro del menú
Clínica). La clínica le enseña a su asistente de WhatsApp **conversando**, no
editando un prompt.

El problema que resuelve: cuando el asistente contestaba mal a un lead, la
clínica no tenía forma de corregirlo. Lo que sabía salía del catálogo de
tratamientos, de las FAQs y del campo `persona` de `whatsapp_agent_settings`
—un textarea suelto que nadie de una clínica iba a rellenar bien—, así que la
corrección llegaba por teléfono y alguien tocaba el prompt a mano.

**Migración**: `0038_entrenamiento_asistente.sql`. Tablas `agent_lessons` (lo
aprendido) y `agent_training_messages` (la conversación con el entrenador, que
se guarda: una clínica entrena en varios ratos, no de una sentada).

**Quien atiende no es el asistente: es un entrenador** (`lib/agent-training/coach.ts`),
un segundo LLM con su propio prompt y UNA sola herramienta,
`proponer_ensenanzas`. Traduce "es que cuando preguntan el precio suelta la
cifra y se nos van" en tarjetas concretas. Claves:
- ⚠️ **Su actitud por defecto es PROPONER, y el prompt lo dice con esas
  palabras.** La primera versión abría con un "NUNCA propongas una enseñanza que
  fije un precio, un horario o una hora libre" y cerraba con un bloque de
  prohibiciones: el modelo generalizó y contestaba "no puedo hacerlo" a casi
  todo, dejando la sección inútil. Ahora el "no puedo" está acotado a tres casos
  (diagnosticar, quitar urgencias o el paso a recepción, mentir al paciente) y lo
  de los datos concretos es un matiz, no una negativa: si le dictan un precio,
  propone igual la enseñanza de CÓMO responder y añade dónde se cambia la cifra.
- **Propone, nunca guarda.** Aplica la persona que está delante, de a una
  tarjeta, y puede editar el texto antes. Un modelo que se auto-aprueba
  instrucciones para otro modelo es la forma más rápida de que el asistente
  acabe diciendo algo que la clínica nunca dijo.
- Conoce el catálogo, las FAQs y lo ya enseñado, y **se niega a fijar precios,
  horarios o huecos** como enseñanza: eso vive en Tratamientos, en Preguntas
  frecuentes y en Datos de la clínica, y cambia. Cuando se lo piden, dice dónde
  se cambia.
- Tampoco propone quitarle el protocolo de urgencias ni el paso a recepción, ni
  que diagnostique.
- El loop es de dos vueltas: el modelo manda la llamada a la herramienta sin
  texto, así que se le devuelve el acuse y se le pide el mensaje para la persona.

**Guiones deterministas del asistente de Respinens** (`messageScripts`,
`lib/care-profile/messages.ts`; se eligen en `runWhatsappAgent` sin pasar por
el modelo): `greeting` (¿es la primera vez?) sale **siempre** que piden cita
sin decir si ya vinieron, también con niños en ficha, salvo que nombren a uno
registrado (`mentionsRegisteredChild`): el 5/11 la madre de un paciente pidió
cita para la hermana y el asistente la trató como conocida. Si la conversación
dice "primera vez" u "otro hermano", `check_availability` va con
`first_visit=true` aunque el modelo no lo pase (`conversationSaysFirstVisit`).
`infoRequest` ("quería informarme sobre las terapias / precios") responde con
el texto de la clínica (web + ofrecer cita): **nunca la lista del catálogo con
precios**; la autorrevisión (`price_list`) rechaza dos o más líneas con €.
Se decide sobre la **última línea** de la ráfaga (`lastUserLine`) y nunca si
el mensaje pide aviso, cancelar, cambiar o confirmar: el 6/11 "¿me avisáis si
se libera?" cayó al guion de la web por el "precio" del mensaje anterior.
**Hermano nuevo**: un niño dado de alta por el asistente en un teléfono que ya
tiene otro niño en ficha, o cuando la familia dice que es hermano
(`conversationSaysSibling` → `sibling_of_patient`), nace con
`sibling_mark = SIBLING` ("1ª visita (H)"): el cálculo por familia necesita
citas del hermano en la plataforma y con la historia de papel salía "1ª
visita" a secas. **El tratamiento del hermano lo elige la app**
(`pickTreatmentForChild`, `lib/agenda/treatment-pick.ts`, puro con tests):
sin historia y con un hermano que ya vino (o marca H) va la primera visita
DE HERMANO ("HERMANO PEQUEÑO - PRIMERA VISITA", que Respinens cobra distinto);
la `0065` la marcó `FIRST` porque sin `visit_kind` el asistente nunca la
elegía y reservaba la normal. **La fecha de nacimiento que escribió la familia manda**
(`birthDateFromTexts`: "15 de julio de 2026", "15/07/26"): se sobreescribe la
del modelo antes de `register_patient`; sin año en el texto sigue
rechazándose (`birthYearSaid`). **Días cerrados**: el prompt lista los días en
que la clínica no abre (`closedDaysLabel` de `clinic_settings.working_hours`,
var `closed_days_text`) y `check_availability` contesta "la clínica no abre
los sábados" en vez de "no me queda nada" (`closedWeekdays` en
`findAgentSlots`). **Hueco ocupado mientras contestaban**: `book_appointment`
lo dice ("se ha ocupado mientras tanto, hay mucha demanda") y la regla 9 del
prompt prohíbe "tienes razón"/"perdona". **Antes de decir eso se mira si la hora
ya es SUYA** (misma ficha o teléfono, mismo profesional): el 6/11 el modelo
repitió la reserva con otro formato de `start_time`, la clave de idempotencia
no coincidió y le dijo a la familia que su propia cita "se había ocupado".
**Envío duplicado en reintentos**: `send-outbound` no manda un saliente
idéntico a uno ya guardado desde que empezó la ráfaga (ese día una lista de
huecos llegó dos veces, la segunda después de reservar, y la familia volvió a
elegir). El aviso de fiebre (‼️) va sólo en la bienvenida, no pegado a cada
respuesta. **Presentación**: al primer mensaje la app pone "Hola😊, soy …" y quita el
saludo del modelo con `dropLeadingGreeting` (sólo la palabra, un nombre detrás
y sus signos; antes se comía hasta 20 caracteres: "Uedo ayudar?"). El guion
"¿es la primera vez?" no sale si el mensaje habla de una cita que ya tiene
(anular, cambiar, confirmar, "la cita que tengo"). **Respuestas al recordatorio del
día**: `parseDayOfTextReply` entiende "1. Confirmamos", "2 cambiar" y
"confirmamos".

**Hora pedida** (13/11): `check_availability` acepta `preferred_time`
("16:30"). Sin ella sólo veía los 4 huecos que elige la agenda compacta (dos
por día, pegados a citas) y, a "¿algún día sobre las 16:30?", el asistente
contestó que no había con el viernes a las 16:30 libre. Con ella, primero los
huecos a esa hora en cualquier día y luego los más cercanos
(`rankByPreferredTime`, `lib/agenda/preferred-time.ts`, con tests); la
compacta sigue filtrando. El prompt le obliga a consultar con la hora antes de
decir que a esa hora no hay.

**Autorrevisión añadida el 10/11** (`reviewFinalText`): `apology` ("tienes
razón", "perdona", "disculpa", "me he equivocado"), `search_not_done` (dijeron
"sí" a "¿te miro huecos?" y no se llamó a `check_availability`) y
`repeated_question` (la misma pregunta que en uno de los tres últimos
mensajes). **Nombre completo**: si la familia escribió tres palabras o más y
el modelo las partió dejando un solo apellido ("Lucas Andreev" +
"Petrov"), `fullNameWrittenByFamily` pasa `only_one_surname` y no se vuelve
a pedir el "segundo apellido".

**Auditoría del prompt (6/11/2026)**, lo que se corrigió y hay que mantener:
- **Todo en tú, nunca en vos.** El prompt y los resultados de las herramientas
  llevaban voseo ("usá", "tenés", "decí", "Llamá") mientras una regla decía
  "nunca uses vos": el modelo copia lo que lee. Un texto nuevo para el modelo
  va en tú (`lib/retell/tools.ts`, `lib/agenda/voice.ts`, `lib/care-profile/agent.ts`).
- **La sección "TU FUNCIÓN" manda sobre todo lo anterior**
  (`buildRoleSection`): cualquier regla que importe de verdad tiene que estar
  AHÍ, no sólo arriba. Por eso ahí viven también: día cerrado = "no abrimos"
  (no "no me queda nada"), hueco ocupado = explicarlo sin "tienes razón", y
  cancelar sólo si lo dicen claramente ("ese día no puedo" es cambiar).
- Regla 10 del prompt base: nunca mover ni cancelar una cita por iniciativa
  propia; `confirm_appointment` y `request_earlier_appointment` están en la
  lista "Cuándo usar cada herramienta" (antes sólo en la descripción).
- El horario de atención va en cifras (`working_hours_plain`, "lunes
  15:00-20:30"); el de palabras (`working_hours_text`) es para la voz.
- Las versiones "administrativas" de las reglas 5 y 6 las aplica
  `stripClinicalTriage` con regex sobre el texto base: si se cambia una frase
  del prompt base hay que cambiar también su regex, o la clínica pediátrica se
  queda con la regla dental.
- ⚠️ Lo que el repo NO controla y puede hacer delirar al asistente: FAQs y
  tratamientos cargados en la clínica (en QA había FAQs dentales con otra
  dirección), las enseñanzas de "Entrenar asistente" (van al final y mandan) y
  el prompt de los agentes de voz, que vive en Retell.

**Dónde entra lo aprendido**: `formatLessonsForPrompt` (puro, en
`lib/agent-training/model.ts`, con tests) arma una sección que
`loadGroundingForTenant` carga y `buildSystemPrompt` inyecta en los DOS prompts
(BOOKING y DERIVE). ⚠️ **Va AL FINAL del prompt, no arriba.** Puesta después de
la personalización —donde estaba el primer día— quedaba por delante de
cuatrocientas líneas de reglas y guiones, y el modelo se quedaba con el guion:
una clínica le enseñó "pregunta con quién hablo al saludar" y el asistente
siguió soltando literalmente el saludo de ejemplo de la Regla 0. Y el texto de
la sección dice lo contrario de lo que decía: **manda sobre todo lo anterior**
—el saludo, las frases de ejemplo, el orden de las preguntas, el cierre— y sólo
cede ante tres cosas, los DATOS OFICIALES (que se consultan, no se inventan),
el protocolo de urgencias y el paso a recepción, y no diagnosticar ni prometer.
Sin enseñanzas devuelve cadena vacía, así que una clínica que no entrenó tiene
exactamente el prompt de siempre. Tope de `MAX_LESSONS_IN_PROMPT` (60): cada
enseñanza son tokens en TODAS las ráfagas de TODAS las conversaciones.

⚠️ **Los "retos" recomendados se probaron y se quitaron** (migraciones 0039 y
0040). Eran un tablero al lado de la charla con el nivel del asistente y doce
ajustes de catálogo aplicables con un clic. La clínica los pidió fuera: quiere
la conversación, no un tablero de niveles compitiendo con ella. La 0040 devuelve
la columna `quest_id`; las enseñanzas que hubieran salido de un reto se quedan,
porque son instrucciones válidas. Si vuelve a plantearse, el problema real que
resolvían —la pantalla en blanco— se ataca mejor dentro del propio chat.

**También cambia los DATOS, no sólo la forma de responder** (migración
`0041_entrenamiento_cambios_datos.sql`; lo puro en
`lib/agent-training/data-changes.ts` con tests, lo que escribe en
`lib/agent-training/clinic-data.ts`). Enseñarle a responder no arregla un precio
desactualizado, y contestar "eso se cambia en Registros → Tratamientos" es
mandar a la clínica a otra pantalla a hacer a mano lo que acaba de explicar con
palabras. El entrenador tiene una segunda herramienta,
`proponer_cambios_de_datos`, con la que toca `treatments`, `faqs` y
`clinic_settings` — **las tablas de siempre, sin copia de nada**: lo aplicado
sale en Registros y en la ficha en el acto, y al revés.
- **La tarjeta enseña el antes → el después**, no la frase del modelo: nadie
  aprueba un precio que no ha visto. Se aplica con un clic, como una enseñanza.
- **El cambio se lee de la propuesta guardada, nunca del cuerpo de la acción**:
  del cliente sólo se acepta CUÁL cambio (`messageId` + `ref`). Si no,
  cualquiera con sesión escribiría el precio que quisiera pasando por ahí.
- **"Ya no lo hacemos" es DEACTIVATE, nunca borrar**: un tratamiento está
  referenciado por citas ya dadas y por `professional_treatments`. El borrado
  duro sólo existe para las FAQs, que no cuelgan de nada.
- El id del tratamiento o de la FAQ sale del catálogo que el prompt le da entre
  corchetes; **un id inventado se descarta al parsear**, igual que un cambio que
  no cambia nada o un precio ilegible: es preferible a enseñar una tarjeta que
  al pulsarla va a fallar.
- Los precios se leen con `parseAmountToCents` de `lib/agenda/billing.ts`, el
  mismo lector que los cobros. Dos lectores de importes en la misma app se
  separan al tercer caso raro y el que se queda corto guarda 1,5 € donde se
  dijo 1.500.
- El horario de atención y la agenda NO se tocan desde aquí (el horario es un
  jsonb por día y la agenda tiene su propio motor): el prompt se lo dice y
  señala dónde se cambian.
- Mismo listón de rol que el resto (`operator`): quien puede editar un
  tratamiento desde Registros puede hacerlo desde aquí. Pedir `admin` sólo en
  esta puerta haría que el entrenador se negara a lo que la misma persona hace
  a dos clics.

**Ver lo que lee el asistente**: la pestaña "Lo aprendido" trae un desplegable
con el texto EXACTO que se le añade al prompt, generado por
`formatLessonsForPrompt` en el mismo render. La primera pregunta de todo el
mundo es si esto cambia de verdad al asistente o es un cuaderno aparte; con el
texto delante se acaba la duda y se ve por qué una instrucción vaga no cambia
nada.

**Tres pestañas por URL** (`?tab=ensenar|aprendido|probar`, Server Components,
no `TabsContent`): la charla con el entrenador y sus tarjetas; la lista de lo
aprendido (editar, pausar, borrar, o escribir una a mano); y **Probar**, que
reusa el `WhatsappTester` de `/dashboard/agent` — el asistente de verdad, con
lo recién enseñado. Sin ese último paso el entrenamiento es un acto de fe.

**Idempotencia de la aprobación**: cada propuesta lleva `ref`
(`<messageId>-<índice>`) y al aplicarla se marca dentro del `proposals` jsonb de
su turno. Sin eso, recargar la página devolvía la tarjeta a "pendiente" y la
misma enseñanza se aprobaba dos veces.

**Roles**: `operator` en adelante, el mismo listón que el banco de pruebas y que
cargar tratamientos o FAQs. Quien atiende a los pacientes es quien ve al
asistente equivocarse; hacerle pedir permiso a un admin para corregir una frase
garantiza que nadie lo corrija. El gate está en el servidor en las dos vías: el
endpoint del entrenador (`POST /api/agent/training/chat`, `denyUnlessRole`) y
todas las Server Actions (`requireTaskRole`).

**Pausar no es borrar**: una enseñanza en pausa sigue guardada pero el asistente
no la ve. Vaciar la charla tampoco deshace lo aprendido: son dos cosas
distintas.

## El asistente de WhatsApp puede no agendar: modo DERIVE

Por defecto el asistente cierra el círculo (informa y reserva). Hay centros que
no lo quieren así — **Train Movements Center** fue el primero: prefieren que
recoja la consulta y se la pase al profesional que la puede atender, y que sea
esa persona quien contacte al paciente y acuerde el día.

**Se enciende desde Futura**, clínica por clínica: `/dashboard/futura` → botón
**Asistente** de cada ficha. Dos opciones ("Agenda la cita" / "Deriva al
profesional") y, en la segunda, un **móvil de respaldo**. Vive en
`whatsapp_agent_settings.agent_mode` (`BOOKING` | `DERIVE`) y
`derive_fallback_phone` (migración `0028_whatsapp_modo_derivacion.sql`). El
defecto es `BOOKING`: una clínica sin fila de ajustes sigue agendando.

**A quién le llega cada consulta** (`lib/whatsapp/agent/derivation.ts`): el
profesional que realiza ese servicio (`professional_treatments`, la misma
relación que usa la agenda, pero **sin exigir `agenda_enabled`** — un centro en
modo DERIVE no lleva su agenda aquí) → el único profesional activo, si sólo hay
uno → el móvil de respaldo. Un profesional sin WhatsApp cargado se sigue
nombrando en el parte, que sale por el respaldo.

**El WhatsApp del profesional es una columna propia**: `professionals.whatsapp_e164`
(migración `0029_profesional_whatsapp.sql`), con su campo en el alta y en la
edición de Agenda → Profesionales, y validado con `lib/whatsapp/phone.ts`. No se
reusó `professionals.phone` porque es texto libre y lleva de todo; y no se
normaliza con `normalizePatientPhone`, que es permisivo a propósito para lo que
llega del canal. **Un móvil local sin prefijo no se acepta**: "600 11 22 33"
normalizado a la fuerza da `+600112233`, un número de otro país que el proveedor
acepta y al que el mensaje sale —cobrado— sin que nadie se entere de que el
profesional nunca lo recibió. El teléfono de contacto sólo se usa de reserva, y
únicamente si ya está en formato internacional; la migración hace ese backfill.
La lista de profesionales avisa de quién no lo tiene, pero sólo cuando la
clínica está en modo DERIVE: en el modo normal ese número no hace falta.

**Quitarle las tools no alcanza.** El prompt de DERIVE es otro
(`buildDerivePrompt`), sin agendamiento y con el protocolo de recopilación, y la
lista de herramientas se filtra por modo; pero además `executeAgentTool`
**rechaza en el servidor** `check_availability`, `book_appointment`,
`cancel_appointment` y `list_professionals` cuando el modo es DERIVE. Un modelo
puede llamar a una tool que no le ofrecieron, y reservar es justo lo que el
centro pidió que no pasara.

**El WhatsApp al profesional lo manda el worker, no la tool.**
`derive_to_professional` sólo resuelve el destinatario y deja el parte en
`AgentOutput.derivation`; `worker/jobs/whatsapp-process.ts` lo envía en su
propio `step.run`, antes de contestarle al paciente (lo que se le dice es que ya
está avisado). Así una segunda vuelta del loop no manda dos avisos, y el banco
de pruebas de `/dashboard/agent` puede correr el agente entero sin escribirle a
nadie.

**La despedida la escribe la app**, no el modelo: él no sabe a quién se enrutó
la consulta, y "te escribe la doctora Ruiz" inventado es peor que no decir nada.

**El hilo del profesional queda con `ai_enabled = false`** en cada aviso. El
parte sale por el número de la clínica, así que su respuesta entra al inbox como
una conversación más — sin esto, el asistente se pondría a atender a su propio
compañero. Y si el móvil del profesional coincide con el del paciente (un número
mal copiado), el aviso no sale: el parte clínico no puede acabar en el móvil del
propio paciente.

**Derivar NO es handoff**: la conversación del paciente sigue con el asistente
encendido. En un centro donde toda consulta termina derivando, apagarlo dejaría
al asistente atendiendo a cada paciente una sola vez. La red de seguridad es la
tarea automática (`WHATSAPP_HANDOFF`) y la tarjeta en el chat interno
(`postWhatsappDerivation`), que se publican aunque el aviso por WhatsApp falle.

⚠️ Con **Evolution** (que es lo que usa Train Movements Center) el aviso sale sin
restricción. Con **Cloud API de Meta** haría falta una plantilla aprobada para
escribirle a un profesional que no haya escrito en las últimas 24 h.

## Revisión del asistente (sólo Futura)

`/dashboard/futura/asistente` (botón **Asistente** en Panel Futura). Cada
respuesta del asistente de WhatsApp de todas las clínicas (`whatsapp_agent_runs`
unido a sus mensajes), con lo que entró, las herramientas con sus argumentos y
resultado, lo que salió, y una **revisión automática** (`lib/agent-review/flags.ts`,
puro, con tests): error, sin respuesta, herramienta fallida o que no pudo
(resultado que empieza en negación), guardrails (de `intent_reasoning`),
lenta (> 20 s), "pide perdón o da la razón", "no me queda nada" en día
cerrado, tres o más preguntas, muy larga, la familia se queja. Filtros por
URL (`horas`, `clinica`, `solo=todo`). Nació el 6/11 para ver los fallos antes
que la clínica; un aviso que se dispara mucho sin ser fallo se afina ahí. El
enlace al chat sólo funciona gestionando esa clínica. Las consultas SQL de
diagnóstico ya no hacen falta para esto; para lo demás, Dokploy →
cliniq-postgres → Terminal → `psql -U cliniq cliniq`.
