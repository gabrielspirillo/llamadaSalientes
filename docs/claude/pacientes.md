# Pacientes y ficha (Respinens)

## Perfil de atención por clínica (Respinens: pediatría respiratoria)

**Una sola clínica** (Respinens, fisioterapia respiratoria pediátrica, 0–4 años)
pidió cosas que a un dentista no le dicen nada: la edad con número en la agenda,
una anamnesis propia, madre y padre en la ficha, reglas de reserva para pacientes
nuevos, prioridad por edad. Todo eso va **sólo para ella** y sin interruptores:

- **`tenant_care_profile`** (migración `0030_perfil_pediatrico.sql`): una fila por
  clínica con `booking_policy` (jsonb), `anamnesis_template` (jsonb) y
  `first_visit_protocol` (texto para los asistentes). **Sin fila = todo como
  siempre.** La fila de Respinens la siembra `0031_respinens_perfil.sql` por el
  slug de su organización en Clerk (con caída a "la única clínica cuyo nombre
  empieza por Respinens"). No hay botón en Futura: la única pregunta que hace el
  código es `getCareProfile(tenantId)` (`lib/care-profile/queries.ts`) y si
  devuelve null no pasa nada. Nunca un `if (tenantId === …)`.
- **El teléfono es del tutor, no del paciente.** La libreta (`whatsapp_contacts`)
  es única por teléfono, y detrás de un móvil hay hermanos —gemelos que se
  agendan en horas seguidas—. Por eso existe **`patients`** (el paciente como
  persona: nombre, fecha de nacimiento, `guardians`, `anamnesis`, marcas) que
  cuelga del contacto (`contact_id`). Su identidad en la agenda es
  **`pat:<uuid>`**, que manda sobre `ghl:` y `tel:` (`patientKeyFor`,
  `lib/agenda/patients.ts`). `agenda_appointments.patient_id` y
  `clinical_notes.patient_id` son nullables: el resto de clínicas sigue con el
  contacto como paciente. Módulo: `lib/patients/persons.ts`.
- **`agenda_appointments.is_first_visit`** se calcula al crear la cita (el
  paciente no tenía ninguna cita que ocupara hueco) y no se recalcula. Es lo que
  leen las reglas "no más de dos primeras seguidas" y "lunes y miércoles desde
  las 19:00 sin nuevos". La clínica no marca tratamientos: es un hecho del
  historial.
- **Lo puro va en `lib/care-profile/policy.ts`** (sin base, con tests en
  `tests/unit/care-profile-edad.test.ts`): `describeAge` ("1 año y 8 meses"),
  `priorityLevel` (0–6 m muy prioritario, 6–24 m prioritario, o marca manual —la
  marca nunca baja lo que da la edad), `isFirstVisitBlackout`,
  `isPatientAgeAllowed`, tutores y anamnesis. Las edades son claves
  `YYYY-MM-DD`, no instantes: un cumpleaños es una fecha, no un momento.
- **Panel**: con perfil, la lista de pacientes gana la columna Edad y el botón
  "Nuevo paciente" (`components/agenda/patient-dialog.tsx`); la ficha
  (`pacientes/[key]`) pinta la anamnesis arriba (`anamnesis-card.tsx`), las
  marcas (`patient-marks.tsx`: prioritario + motivo que leen los asistentes,
  reseña en Google, última carita) y la historia **en orden cronológico** con
  Síntomas / Exploración / Tratamiento / Diagnóstico / Observaciones y la carita
  **por sesión** (`clinical_notes.session_behavior`). El formulario de nota
  recibe `template='PEDIATRIC'`; el resto de clínicas ve el de siempre. En el
  calendario, el chip lleva la edad si el paciente tiene fecha de nacimiento y la
  etiqueta "1ª visita" sólo con perfil; el alta de cita ofrece elegir al paciente
  de la ficha (`patients` → `DialogPatient`) y, si no coincide con ninguno, sigue
  siendo un nombre libre.
- **Borrar una cita nunca borra la nota**: no hay borrado físico (sólo
  `CANCELLED`) y `clinical_notes.appointment_id` es `ON DELETE SET NULL`. La
  ficha con `pat:` existe aunque no haya citas.
- **Reglas de reserva de primeras visitas** (`booking_policy`): franjas vetadas
  (`firstVisitBlackouts`, minutos locales + día ISO) y tope de primeras
  **seguidas** (`maxConsecutiveFirstVisits`; "seguidas" = sin un hueco libre
  entre medio: menos de una duración de separación forma cadena, una cita de
  seguimiento o un rato libre la corta). Viven en el motor puro
  (`describeFirstVisitConflict`, `lib/agenda/availability.ts`, tests en
  `tests/unit/agenda-primeras-visitas.test.ts`) y se aplican en DOS sitios: al
  ofrecer huecos (`getAvailability({ firstVisit })`, que es lo que ven los
  agentes vía `findAgentSlots`) y al crear la cita (`createAppointment`), porque
  un agente puede pasar un `start_time` que no salió de `check_availability`.
  A los agentes se les impone; el panel puede saltárselas a sabiendas con
  `overridePolicy` (la acción devuelve `code: 'POLICY'` y el alta de cita ofrece
  la casilla). `check_availability` acepta `first_visit`; si el agente no lo
  manda, se deduce del teléfono del canal (`phoneHasHistory`).
- **Los asistentes atienden como la clínica** (`lib/care-profile/agent.ts`): con
  perfil, `get_patient_info` devuelve los niños del teléfono (edad, prioridad,
  aviso, `patient_id`), `register_patient` da de alta al NIÑO (`birth_date`
  obligatoria, `guardian_name` = titular del teléfono, `medical_alert` marca
  `needs_human_review` y bloquea la cita) y `book_appointment` exige
  `patient_id` (o resuelve por nombre entre los niños del teléfono) y rechaza
  edad fuera de rango o aviso médico pendiente. La sección de prompt la arma
  `buildCareProtocolSection` (pura, con test) y entra igual en WhatsApp
  (`careProtocol` de `buildSystemPrompt`) y en voz (variable `{{care_protocol}}`
  de `buildClinicContextVars`). Todo lo que el prompt pide, el servidor lo impone
  además por su cuenta.
- **Cumpleaños**: el barrido diario (`task-daily-sweep`) publica en `#agenda` una
  tarjeta `patient.birthday` por paciente y año (`lib/care-profile/birthdays.ts`,
  sólo clínicas con perfil; quien nació un 29 de febrero lo celebra el 28 los
  años no bisiestos, `isBirthdayOn`). Aviso interno con acciones de llamar y
  abrir la ficha; no se escribe a la familia.
- **Lista de espera**: `findNextEligibleEntry` reordena la cola por prioridad
  (`sortByPriority`, estable) cuando las entradas son `pat:<id>` y la clínica
  tiene perfil; a igualdad manda la antigüedad de siempre. Sin perfil, la cola
  no cambia.
- ⚠️ **Voz, pasos manuales por clínica con perfil**: (1) agente + LLM propios en
  Retell (`agent_configs.retell_agent_id/retell_llm_id`; hoy todas comparten
  dos LLM) cuyo prompt referencie `{{care_protocol}}`; (2) correr
  `scripts/retell/sync-agenda-tools.ts`, que ya declara `first_visit`,
  `patient_id`, `birth_date`, `guardian_name` y `medical_alert`; (3) el DID de
  Zadarma de la clínica apuntando a ese agente.

## Sin contactos ni fichas duplicadas, y una nota por visita

Respinens no conectaba su WhatsApp hasta que esto estuviera resuelto: con fichas
duplicadas, la IA podía agendar en la que no tiene la historia clínica.

- **Teléfonos**: `normalizePatientPhone` pone `+34` a un número español de nueve
  dígitos tecleado sin prefijo (antes salía `+600112233`, que no es el
  `+34600112233` de WhatsApp). `samePhone`/`samePhoneSql` comparan con y sin
  prefijo de país.
- **Un número, un contacto**: todo alta en la libreta (`upsertWhatsappContact`,
  `upsertPatientRecord`, `setPatientEmail`) pasa antes por
  `canonicalContactPhone` (`lib/patients/registry.ts`): si el número ya existe
  escrito de otra forma se usa ese contacto, y si lo que llega trae el prefijo
  se corrige lo guardado (y las claves `tel:` de citas, notas, cobros y
  facturas).
- **Evolution `@lid`**: un `<id>@lid` no es un teléfono; se usa
  `remoteJidAlt`/`senderPn`. Los mensajes de grupos (`@g.us`) se ignoran.
- **Otro tutor**: `listPatientsForPhone` encuentra a los niños también por el
  teléfono de cualquier tutor de `guardians`, y la lista de pacientes no
  muestra a ese tutor como paciente nuevo.
- **Fichas**: `createPatient` rechaza (`DuplicatePatientError`) un niño con el
  mismo nombre y misma fecha de nacimiento (o mismo teléfono si falta la
  fecha). El asistente y la importación reutilizan la existente; el asistente
  además casa por nombre entre los hijos del teléfono aunque la fecha dictada
  no cuadre.
- **Unir duplicados ya creados**: en Agenda → Pacientes, las filas con el mismo
  nombre salen como "Posible duplicado" con el botón **Unir** (sólo admin,
  `mergePatientRecords`). Cualquier fila puede ser la que se queda y cualquiera
  se puede dejar fuera ("no es la misma persona"). Si entre ellas hay una
  ficha de paciente, el resultado es SIEMPRE esa ficha (nacimiento, anamnesis,
  tutores, consentimientos); si se eligió otra fila, su nombre y teléfono pasan
  a la ficha. Los teléfonos de lo unido quedan como tutores.
- **Citas sin ficha elegida**: `createAppointment` sin `patientId` pero con el
  teléfono y el nombre de un niño que ya tiene ficha la ata a esa ficha.
- **Bucket interno**: `mediaUpload` crea el bucket si no existe (pasó con
  `internal-files` en producción: PDF firmados, facturas y comprobantes no se
  guardaban).
- **Una nota por visita**: `saveClinicalNote` sin id actualiza la nota de la
  misma cita o del mismo paciente, profesional y día (privada con privada); la
  ficha abre esa nota en el formulario para completarla. La migración `0047`
  juntó las repetidas y corrigió los `+6xxxxxxxx`.
- **Notas con formato** (negrita, cursiva, subrayado, rojo/naranja/verde/azul,
  resaltado, listas) en Síntomas, Exploración, Diagnóstico, Observaciones y
  Próximo paso; **Tratamiento queda en texto plano** (lo pidió así la clínica).
  Se guarda en las mismas columnas con un subconjunto mínimo de etiquetas
  (`lib/rich-text.ts`, con tests): `sanitizeRich` al guardar, `<RichText>` para
  pintar (árbol de elementos, **nunca `dangerouslySetInnerHTML`**) y
  `richToPlain` para quien necesita texto (agentes, barridos). El editor
  (`components/ui/rich-text-editor.tsx`) recoge las herramientas tras un botón
  de pincel (se despliegan al pulsarlo) y pega siempre como texto plano. Sin
  selector de tipografía: la ficha usa la del panel.
- **Tareas con nombre**: `resolvePatient` (`lib/tasks/hooks.ts`) entiende
  `pat:<uuid>`; antes las tareas de citas anuladas de un paciente-persona
  salían "Paciente sin identificar". Con perfil de atención el barrido no crea
  "Perseguir presupuesto" (el "próximo paso" de la nota es clínico); la `0068`
  archivó las abiertas y puso nombre a las otras.
- **Empezada la sesión, la hoja de la cita ya no ofrece «Agendada»**
  (`statusChoices`, `lib/agenda/shared.ts`, con test), salvo que siga así.
  La auditoría lo destapó: del 10 al 17/11 Raquel pasaba 10-12 sesiones al
  día de Confirmada a Agendada al terminarlas (1-2 a Atendida).
- **Cambiar el estado de una cita desde el panel deja auditoría**
  (`updateAppointmentAction`: estado anterior y nuevo, `via: 'panel'`): el
  9/11 los estados de varias citas volvían a "Agendada" segundos después de
  guardar la nota y no había forma de saber quién lo hacía.
- **Calendario por colores**: cada estado tiene su color (Agendada teal,
  Confirmada verde, En sala índigo, En gabinete violeta, Atendida gris, No se
  presentó coral; `STATUS_COLORS` en `calendar-view.tsx`) y la leyenda los
  muestra. La primera visita va enmarcada en miel con "1ª visita" (sólo con
  perfil de atención).
- ⚠️ **Los archivos privados los sirve la app, nunca una redirección a MinIO**
  (`mediaFileResponse` en `lib/storage/media.ts`). Una URL firmada con el
  endpoint interno (`cliniq-minio-…:9000`) no existe fuera de Docker: el PDF
  del consentimiento, los comprobantes, los documentos de Finanzas y los
  adjuntos del chat abrían "No se puede acceder a este sitio".

## Ajustes de Respinens del 19/10 (agenda de papel → agenda)

La clínica marca su agenda de papel con flechas, (H), (1), [D]… y lo usa a
diario para distinguir a cada paciente de un vistazo. Migración `0048`.

- **Chip del calendario**, en el orden en que lo lee: ↑/— (adelantar) · tipo
  (1ª visita naranja, G/M azul, H rosa; también el borde) · hora · nombre ·
  edad · estado (fondo: Agendada teal, Confirmada verde, No se presentó rojo) ·
  pago (datáfono = tarjeta, € = efectivo, ✓ = Bizum/transferencia).
- **Estados visibles**: `booking_policy.visibleStatuses` del perfil (Respinens:
  Agendada, Confirmada, No se presentó). Se OCULTAN en leyenda, hoja de la cita
  y tarjeta "Hoy"; el enum no cambia. Con COMPLETED oculto, `inactivePatients`
  cuenta como visita toda cita pasada no anulada ni faltada.
- **Hermanos** (`lib/care-profile/siblings.ts`, puro con tests): familia = mismo
  contacto o teléfono de tutor; G/M = hermano con la misma fecha de nacimiento;
  H = un hermano YA VINO antes a la clínica (primera cita no anulada ni
  faltada anterior a ese día; NO es "cita el mismo día", lo aclaró la
  clínica). En una primera visita sale "1ª visita (H)". `patients.sibling_mark`
  lo fuerza a mano (Marcas del paciente). La familia también se reconoce por
  los DOS apellidos (`surnamesKey`), y el **tratamiento manda**
  (`familyTagFromTreatment`): "GEMELOS / MELLIZOS" es G/M y nunca "1ª visita"
  (la `0050` lo marca `FOLLOW_UP`), "…HERMANOS…" es H. Hacía falta porque las
  citas de mellizos se daban a veces con nombre libre, sin ficha: sin
  `patientId` el cálculo por familia no llega.
- **Adelantar**: `agenda_appointments.advance_preference` (ACCEPTS | NO_MOVE)
  + `advance_note`, POR CITA. Se pregunta en Nueva cita, se cambia en la hoja de
  la cita, y Lista de espera muestra "Quieren adelantar su cita". Nada se envía
  solo (Fase 1).
- **Pago desde la cita**: botones Datáfono/Efectivo/Bizum/Transferencia y "No
  pagado" en la hoja (`registerPaymentAction`, `markAppointmentUnpaidAction`);
  el calendario carga los cobros del rango en UNA consulta
  (`paymentsForAppointments`).
- **Mover cita** con "Huecos libres ese día": `getAvailability` acepta
  `excludeAppointmentId` (la cita no se bloquea a sí misma).
- ⚠️ **"Reservable hasta" y la antelación mínima son reglas de los AGENTES,
  no del panel.** `getAvailability({ staff: true })` (lo que pide
  `/api/agenda/availability`) las ignora. Con Respinens en 7 días, recepción
  no podía dar ninguna cita de noviembre a mediados de octubre; la `0049` lo
  subió a 60. Sin huecos, la API dice por qué (`DAY_OFF` + `workingWeekdays`)
  y el diálogo ofrece "Darla igualmente"; fuera de horario el servidor lanza
  `AgendaOutsideHoursError` (código `OUTSIDE_HOURS`) y el panel ofrece
  "Guardar igualmente fuera de horario". El botón de guardar dice qué falta.
- **Datos de la clínica** (`/dashboard/settings`): el horario de atención se
  guarda con el "Guardar cambios" del formulario, NO con el de
  "Personalización del agente" que va debajo (la clínica pulsaba ése y el
  horario no se guardaba). Con cambios pendientes sale una barra fija abajo y
  el navegador avisa al salir. La acción exige rol `operator` en servidor y,
  si falta la fila de `clinic_settings`, la crea en vez de decir "guardado".
- **Nombre de la ficha manda**: `listAppointmentsInRange` pinta el nombre de
  `patients`, y `updatePatient` reescribe `patient_name` de sus citas y notas.
- **Búsqueda sin tildes** en Agenda → Pacientes (`foldedWordsFilter`,
  `patientSearchFilter`; `FOLD_FROM` incluye mayúsculas con tilde porque
  `lower()` con locale C no las baja).
- **+34 por defecto**: `PhoneInput` con el prefijo de `dialPrefixForTimezone`
  (nada fijo en el código); los teléfonos de tutores se normalizan al guardar.
- **Fecha de nacimiento < 7 días**: el diálogo pide confirmarla ("0 días" era
  la fecha de hoy puesta sin querer).
- Calendario de 10:00 a 22:00 por defecto; el titular del teléfono ("Mamá:
  Vanesa") encima del número en el listado de pacientes.

## Señales de conducta del paciente (Respinens): duda y banderas rojas

La clínica las llevaba con emojis en el nombre de cada contacto de Google (🤔
familias que dudan, una 🚩 por cada falta o cancelación). Migración
`0043_paciente_senales.sql`; se pintan **sólo con perfil de atención**.

- **La duda es una marca a mano** (`patients.hesitant` + `hesitant_note`), en
  la tarjeta "Marcas del paciente" de la ficha.
- **Las banderas rojas se CUENTAN, no se guardan**: citas `NO_SHOW` y
  `CANCELLED` de la agenda (`countRedFlagsByPatientKey`, una consulta
  agrupada; regla pura en `lib/care-profile/signals.ts`, con tests).
  `patients.prior_red_flags` es un **ajuste a mano con signo** (migración
  `0070`): positivo = las de antes de la plataforma, negativo = quitadas. En la
  ficha el campo es el TOTAL (`priorForTotal`): poner 0 las quita todas,
  también las contadas, y una falta nueva vuelve a sumar desde ahí. El total
  nunca baja de 0 (`totalRedFlags`).
- **Cambiar la cita de día no es bandera**: la vieja se anula con
  `RESCHEDULE_REASON` ("Cambiada por el paciente", `lib/agenda/shared.ts`) y
  se excluye del conteo (`isRescheduleReason`, también en el SQL de
  `countRedFlagsByPatientKey`). El 6/11 una madre que cambió de día amaneció
  con 🚩.
- **Una cancelación de la clínica no es bandera**: `agenda_appointments.cancelled_by`
  (`PATIENT` | `CLINIC`; NULL = sin dato, cuenta como familia). Con perfil, el
  botón "Cancelar cita" pregunta quién cancela. Agentes y recordatorios anulan
  como `PATIENT`; la lista de espera, al adelantar una cita, como `CLINIC`.
- Se ven en la cabecera de la ficha, en la lista de pacientes, en el chip del
  calendario y en la hoja de la cita (`components/agenda/patient-signals.tsx`).
  Los asistentes todavía no las leen.

## Consentimiento informado con firma digital (Documenso, por WhatsApp)

Respinens firma el consentimiento informado de cada menor **con un clic desde la
ficha del paciente**: la app genera el PDF con los datos del niño y del tutor ya
rellenos, lo crea en la instancia de Documenso **propia de la clínica**
(`consentimiento.respinens.es`, proyecto "Respinens" en Dokploy, compose
`respinens-documenso`) y manda el enlace de firma por el WhatsApp de la clínica.
El tutor lo firma desde el móvil; Documenso avisa por webhook y el PDF sellado
queda en el bucket interno. Migraciones `0032_consentimientos.sql` (tablas) y
`0033_respinens_consentimiento.sql` (la plantilla de Respinens, por slug).

- **Sin interruptor**: la ficha enseña la tarjeta (`components/agenda/consent-card.tsx`)
  cuando la clínica tiene fila en `esign_integrations` (URL, token de API y
  secreto del webhook, cifrados con `ENCRYPTION_KEY`) **y** una
  `consent_templates` activa (`tenantHasEsign`). Futura las da de alta desde
  `/dashboard/futura` → **Firma digital** (`esign-dialog.tsx`), que prueba el
  token antes de guardar. Sólo pacientes-persona (`pat:`): el consentimiento es
  del niño.
- **El PDF lo tipografía la app** (`lib/consents/pdf.ts`, pdf-lib, puro, con
  tests), no una plantilla de Documenso: así sale relleno y sabemos dónde van la
  firma y la fecha (porcentajes de página, origen arriba a la izquierda, que es
  como los quiere Documenso). Las declaraciones ("Al firmar declaro que…") se
  imprimen antes de la firma; no se usan casillas de Documenso. Helvetica sólo
  sabe WinAnsi: `sanitize` quita lo que no cabe (emojis, flechas) en vez de
  reventar.
- **El texto es de la clínica**: bloques `heading | paragraph | bullets | numbered`
  en `consent_templates.body` (`lib/consents/template.ts`), más
  `acknowledgments` y `message_template` del WhatsApp (`{{tutor}}`,
  `{{paciente}}`, `{{clinica}}`, `{{enlace}}`; si falta `{{enlace}}` se añade).
- **API v2 de Documenso** (`lib/consents/documenso.ts`): `POST /api/v2/document/create`
  en multipart con el PDF, el tutor como firmante y sus campos (SIGNATURE +
  DATE) en la misma petición, `externalId` = nuestro id → `GET /api/v2/document/{id}`
  para el `token` del firmante (enlace = `<instancia>/sign/<token>`) →
  `distribute` con `distributionMethod: 'NONE'`. ⚠️ **La v1 no sirve** con el
  almacenamiento en base de datos de estas instancias: su alta va por URL
  prefirmada y responde "Create document is not available without S3
  transport". Documenso exige correo por firmante: sin correo del tutor se usa
  `tutor.<dígitos>@sin-correo.invalid` (los correos están apagados). El PDF
  firmado se baja por `/api/v2/document/{id}/download?version=signed`, con
  caída a la v1.
- ⚠️ **El enlace de firma se COMPRUEBA antes de mandarlo**
  (`resolveCreatedDocument`, `lib/consents/documenso.ts`, con tests). En
  octubre de 2026 tres familias recibieron el consentimiento de OTRO niño: el
  WhatsApp iba al tutor correcto, pero el enlace se resolvía leyendo el
  documento por el `id` numérico del alta y cogiendo el primer firmante sin
  mirar nada. Ahora sólo vale un documento con NUESTRO `externalId` y cuyo
  firmante tenga el correo con el que se creó (primero por `envelopeId`, luego
  por id); si no cuadra, no se envía nada. "Comprobar firma" rechaza un
  documento con otro `externalId` y el PDF firmado se baja con el id que manda
  el webhook. La tarjeta lleva `key={patientId}` para no arrastrar datos del
  tutor entre fichas.
- **El WhatsApp sale firmado como equipo** (`senderType: 'HUMAN'` en
  `sendAgentResponse`): en el inbox no parece escrito por el asistente. Si no
  hay conector o el envío falla, el documento ya existe y la fila guarda el
  enlace: la tarjeta ofrece "Copiar enlace" para mandarlo a mano.
- **Webhook** `POST /api/webhooks/documenso/<tenantId>`: la clínica va en la URL
  (cada una tiene su instancia y su secreto); `X-Documenso-Secret` en claro,
  comparado en tiempo constante contra `esign_integrations`. En
  `DOCUMENT_COMPLETED` (`completeConsent`) se baja el PDF, se guarda en
  `tenants/<tenant>/consents/<id>.pdf` del bucket interno, la fila pasa a
  `SIGNED` y se publica `consent.signed` en `#agenda`. Devuelve 500 si falla la
  descarga para que Documenso reintente. Idempotente.
- **PDF firmado**: `GET /api/consents/<id>/pdf` firma la URL en cada lectura
  (10 min) y redirige; la fila se busca por (clínica de la sesión, id).
- ⚠️ **Alta de la instancia (manual, una vez por clínica)**: DNS del dominio → IP
  del VPS (Traefik emite el certificado solo); entrar a Documenso, crear la
  cuenta de la clínica (`NEXT_PUBLIC_DISABLE_SIGNUP=false` sólo mientras tanto,
  luego `true` y redeploy), Ajustes → API Tokens (uno sin caducidad) y Ajustes →
  Webhooks (evento `DOCUMENT_COMPLETED`, URL y secreto que muestra el diálogo de
  Futura); pegar URL + token + secreto en Futura → Firma digital. El correo de
  Documenso sale por Resend (`NEXT_PRIVATE_SMTP_TRANSPORT=resend`); sólo se usa
  para la cuenta, no para firmar.

## Ficha del paciente: cabecera, pestañas y Contable (diseño "Perfil Paciente v3")

La ficha (`/dashboard/agenda/pacientes/[key]`) sigue el diseño de Claude Design
"Perfil paciente Respisens" (`Perfil Paciente v3.dc.html`, variante 1b
"cabecera + pestañas"), pedido para Respinens y aplicado a **todas** las
clínicas: lo pediátrico (edad, tutores, anamnesis, caritas) sólo sale cuando
la clave es `pat:` y la clínica tiene perfil; el resto ve la misma cabecera y
las mismas pestañas con sus datos de contacto.

- **Cabecera** (`components/agenda/patient-header.tsx`): tarjeta con nombre,
  prioridad y reseña como badges, "Editar" (el `PatientDialog` de siempre) y una
  tira de datos: Edad · Nacimiento · Tutores · Última sesión · **A tener en
  cuenta**. Esa última línea la arma `describeWatchouts()`
  (`lib/care-profile/policy.ts`): los "sí" de los ítems de la anamnesis con
  `alert: true` en la plantilla, más el motivo de la prioridad manual. Qué
  ítems avisan lo decide la plantilla de la clínica (`0034` marca los de
  Respinens: enfermedad importante, prematuro, ingresos, alergias, PA, RGE,
  antecedentes), nunca el código.
- **Pestañas por URL** (`?tab=visita|anamnesis|historia|citas|contable`,
  `components/agenda/patient-tabs.tsx`): contenido de servidor, sólo se pinta
  la activa (regla de rendimiento del panel). Anamnesis sólo con plantilla.
  Contadores: `9/14` en Anamnesis (en móvil, lo pendiente), nº de notas, nº de
  citas y **cobros pendientes** en Contable; en ámbar cuando piden acción. En
  móvil las pestañas quedan pegadas bajo el topbar (`top-[68px]`) con icono.
  Para quien no puede escribir notas, la pestaña por defecto es Historia.
- **Visita de hoy**: el `ClinicalNoteForm` con cabecera ("Hoy 17:30 · Dra.
  Ruiz · Fisioterapia"), **"Partir de la anterior"** (copia la última nota al
  formulario) y botón de guardar pegado abajo en móvil. A la derecha, sólo en
  escritorio, el resumen fijo: chips de la anamnesis con enlace a completar,
  última visita con su próximo paso, Marcas y Consentimiento. En móvil, en su
  lugar, un aviso "Anamnesis: N sin contestar → Completar" y la última visita
  en línea. El aviso médico pendiente (`needs_human_review`) va bajo la
  cabecera (`patient-review-alert.tsx`), con "Ya valorado".
- **Historia**: línea de tiempo, **la más reciente arriba** (así lo trae el
  diseño v3; antes la pediátrica iba en orden cronológico).
- **Anamnesis**: lo pendiente primero y en ámbar, barra de progreso. El orden
  se fija con lo guardado, no con el borrador: una fila que salta al
  contestarla es lo peor que le puede pasar a quien está tecleando.

**Revisión del 2026-09-23 (52 correcciones)**, lo que cambió de forma y por qué:

- **Cabecera**: migas clicables (Agenda › Pacientes › nombre) en vez del
  eyebrow; avatar con **iniciales** y el bebé como marca pequeña de
  "pediátrico"; acciones rápidas **Llamar · WhatsApp · Agendar · Editar**;
  tira con jerarquía (la edad grande, el nacimiento debajo), tutores con su
  relación y el **titular del teléfono**, contacto formateado
  (`formatPhoneDisplay`, `lib/patients/names.ts`) y "Próxima cita / Agendar"
  cuando no hay última sesión. Los nombres se guardan en **Title Case**
  (`titleCaseName`, en `createPatient`/`updatePatient`, también los tutores).
- **"A tener en cuenta" es un banner** (`patient-alerts-banner.tsx`) con chips,
  no una columna que se cortaba. Las alertas se editan también desde el
  diálogo del paciente ("Alertas clínicas" = ítems con `alert`, vía
  `anamnesisPatch` de `updatePatient`).
- **Prioridad con fuente**: `describePriority()` dice si es por edad, a mano o
  las dos; la cabecera pinta "Prioritario · por edad" y la tarjeta
  "Prioridad y reseña" lo explica, así la casilla manual sin marcar deja de
  parecer un error. La reseña es un interruptor con estado, no una estrella.
- **Pestañas subrayadas y pegadas** (`patient-tabs.tsx`, cliente): se
  distinguen de las píldoras del módulo; cambio optimista con línea de carga
  (`useTransition` + `router.push`); al perder de vista la cabecera muestran
  nombre + alertas. Pestaña nueva **Actividad** (`lib/patients/activity.ts`):
  lee `audit_logs` por `after->>'patientKey'`; **toda acción sobre un paciente
  deja `patientKey` en `after`** (datos, anamnesis, marcas, nota, consentimiento,
  cobro, comprobante). Sin eso no aparece en la ficha.
- **Visita de hoy**: arriba la tarjeta "Hoy" (`today-appointment-card.tsx`)
  con la cita, su estado y los botones Llegó · En gabinete · Atendida, más lo
  pendiente (anamnesis, consentimiento, cobros). La nota siempre se puede
  escribir si el rol lo permite: cuando quien teclea no es profesional
  (recepción, Futura) el formulario pregunta **quién firma**.
- **Anamnesis**: bloques (`group`), nombre completo de siglas (`fullName`),
  texto guía (`hint`), tres estados visibles (sí / no / **Sin contestar**),
  aviso de contradicción (`anamnesisConflicts`: un `exclusive` en sí con una
  alerta en sí), sin barra de progreso, guardar pegado abajo, y **quién la
  guardó y cuándo** (`patients.anamnesis_updated_at/_by`, migración `0035`).
  La plantilla de Respinens se enriqueció por clave en `0035`; **"PA" quedó
  sin nombre completo** porque no sabemos qué significa para la clínica.
- **Tutores** (`guardianSchema`): relación libre (Mamá, Papá, Abuela, Abuelo,
  Tutor/a legal, Otro), teléfono, email y canal preferido por tutor, y
  `primary` = titular del teléfono de la ficha. El contacto (`contact_id`) se
  deriva del titular (`contactFromInput`), y el consentimiento va a él. Hasta
  4 tutores.
- **Consentimiento** (`consent-card.tsx`): estado real (creado / enviado por
  WhatsApp / firmado, según `whatsapp_message_id`), aviso con **Conectar
  WhatsApp** cuando no hay conector, y con uno pendiente el primario es
  "Comprobar firma", no "Enviar" otro. Las acciones van bajo la cabecera de la
  tarjeta, no encima del título.
- **Agendar desde la ficha**: `/dashboard/agenda?paciente=<key>` abre el alta
  de cita con el paciente puesto (`newAppointmentFor` en `CalendarView`).
- **Global**: un solo indicador de impersonación (chip ámbar persistente en el
  topbar, `impersonation-chip.tsx`; el banner se borró), el saludo con nombre
  pasó del topbar al Home, `<main>` lleva `pb-28` para que el dock de chat no
  tape nada, y el sidebar plegado suma `title` a cada ítem.

**Contable** (migración `0034_cobros_paciente.sql`, tablas `patient_charges` y
`patient_charge_files`): Facturado / Cobrado / Pendiente, y por cada cita el
pago (importe, método, fecha) y sus comprobantes.

- **Las líneas son las citas, no los cargos** (`buildBillingLines`,
  `lib/agenda/billing.ts`, puro y con tests en `tests/unit/agenda-cobros.test.ts`):
  una cita sin cargo sale PENDIENTE con el precio del tratamiento
  (`treatments.price_cents`) como importe; una cancelada sin cargo no sale; un
  cargo suelto o cuya cita se borró se lista igual. Un cargo por cita (único
  parcial): registrar el pago dos veces corrige el mismo.
- `amount_cents` **NULL = "sin importe"**, que no es 0 €: pasa cuando se
  adjunta la factura antes de cobrar (`ensureChargeForAppointment` crea el
  cargo PENDIENTE). No cuenta en Facturado pero sí como pendiente.
- **El pago va por Server Action** (`registerPaymentAction`) y **el comprobante
  por endpoint** (`POST /api/agenda/charges/files`, multipart): un archivo no
  cabe en una acción y hay que rechazarlo por tipo y tamaño antes del bucket.
  Si el pago entra y el archivo no, el panel lo dice tal cual. Allowlist: JPG,
  PNG, WEBP, HEIC y PDF, hasta 15 MB. Sin kind explícito, un PDF es Factura y
  una foto Justificante (`inferChargeFileKind`).
- Los comprobantes van al **bucket interno** (`S3_BUCKET_INTERNAL`, key
  `tenants/<tenant>/charges/<cargo>/<uuid>.<ext>`): una factura lleva nombre y
  DNI del tutor. `GET /api/agenda/charges/files/[id]` firma la URL en cada
  lectura (10 min) y redirige; la fila se busca por (clínica, id) y, para un
  profesional que sólo ve su agenda, por su cita.
- **Corregir un pago** (11/11, Raquel cobró 45 en una sesión de 40): en
  Contable, **Editar pago** abre el mismo formulario con importe, forma y fecha;
  en la hoja de la cita, cambiar el importe de una cita pagada muestra
  **Guardar importe** (misma forma y fecha). Es volver a registrar el pago
  sobre el mismo cargo. Lo único que se rechaza en el servidor es cambiar el
  importe de un cobro que ya está en una factura emitida (`registerPayment`).
- **Quién**: quien puede dar citas puede cobrarlas (`requireAgendaWriter`); un
  profesional restringido sólo sus citas (`assertChargeAppointmentInScope`,
  `assertChargeInScope`; un cargo suelto no es de nadie y se le niega). Los
  importes se leen con `parseAmountToCents` ("45", "45,50", "1.250,00").
