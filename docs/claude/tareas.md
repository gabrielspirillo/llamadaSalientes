# Módulo Tareas

## Módulo Tareas (core, sin gate de `enabled_modules`)

Sección `/dashboard/tasks` (label "Tareas"). Es transversal: no se contrata, viene con todas las clínicas.

**Migración**: `supabase/migrations/0018_tasks.sql`. Tablas `tasks`, `task_assignees`, `task_checklist_items`, `task_comments`, `task_templates`, `task_template_items`, `task_automation_rules` + columnas `treatments.post_op_follow_up{,_hours}`.

**Tres orígenes de tarea** (`tasks.source`):

| source | Quién la crea | Dónde vive la lógica |
|---|---|---|
| `MANUAL` | Una persona desde el tablero | `lib/tasks/service.ts` |
| `ROUTINE` | Plantilla recurrente materializada por el worker | `lib/tasks/templates.ts` (catálogo) + `lib/tasks/materialize.ts` |
| `AUTOMATION` | Regla que reacciona a un evento del producto | `lib/tasks/automation.ts` + `lib/tasks/hooks.ts` |

**Dos altas manuales**: el alta rápida de una línea (`QuickAdd`, con parser `#cat !prio @user` + fecha en `lib/tasks/quick-parse.ts`) para lo urgente, y el **alta completa** (`components/tasks/TaskComposer.tsx`) para el resto: descripción, checklist, varios responsables, etiquetas, vencimiento con hora/todo-el-día, paciente vinculado y candado de evidencia. El composer no necesitó backend nuevo: `createTaskSchema` y `createTask` ya aceptaban todos esos campos; solo faltaba exponerlos. Se abre desde "Nueva tarea" y desde el "Más opciones" del alta rápida (que arrastra lo ya escrito).

**Idempotencia**: `tasks.dedupe_key` con índice único parcial por tenant. Rutinas usan `routine:<templateId>:<YYYY-MM-DD>`, automatizaciones `auto:<trigger>:<entidad>`. Cualquier reintento de webhook o job es seguro.

**Constructor de automatizaciones** (migración `0024_task_automation_builder.sql`): además del catálogo de 10 reglas de sistema (una por evento, `is_system=true`, no se borran, solo se afinan o apagan), un admin puede **crear reglas a medida** sobre los mismos eventos, con **condiciones** (filtros `campo/operador/valor` que decide `evaluateConditions`) y su propia checklist. Claves:
- El único `(tenant_id, trigger)` se cambió por un **único parcial `WHERE is_system`**: como mucho una regla de sistema por evento (la que siembra `ensureAutomationRules` y la que leen los barridos para sus params), pero varias a medida.
- `runTaskAutomation` recorre **todas** las reglas activas del evento cuyas condiciones se cumplen y cada una crea su tarea. El `dedupe_key` de la de sistema conserva el formato histórico `auto:<trigger>:<suffix>`; las de a medida meten su id: `auto:<trigger>:<ruleId>:<suffix>`. Eso mantiene la retrocompatibilidad (es un invariante testeado) y evita que dos reglas del mismo evento se pisen.
- API: `POST /api/tasks/automations` (alta), `DELETE /api/tasks/automations/:id` (baja, rechaza las de sistema), `PATCH` (edición). UI en `components/tasks/AutomationBuilder.tsx`.

**Puntos de enganche** (todos best-effort, nunca rompen el flujo principal — están en `lib/tasks/hooks.ts`):

- `worker/jobs/process-call.ts` → `MISSED_CALL` / `CALL_INTENT_UNRESOLVED`
- `app/api/webhooks/ghl/appointment/route.ts` → `APPOINTMENT_CANCELLED` / `APPOINTMENT_NO_SHOW` / `POST_TREATMENT_FOLLOWUP`
- `worker/jobs/reminder-fallback-check.ts` → `REMINDER_NO_RESPONSE`
- `worker/jobs/whatsapp-process.ts` (handoff del agente) → `WHATSAPP_HANDOFF`
- `lib/waitlist/engine.ts` (`book_failed`) → `WAITLIST_ACCEPTED_UNSCHEDULED`
- Barrido diario → `PENDING_TREATMENT_UNSCHEDULED` / `PATIENT_INACTIVE`

**Crons**: `scheduleTaskCrons()` en `lib/queue/client.ts`, registrada por `worker/index.ts` al arrancar (repeatable BullMQ con `jobId` fijo, idempotente). `task-routines-tick` cada 15 min, `task-daily-sweep` diario 06:10 UTC. No hay cron del sistema ni contenedor extra.

**Timezone**: las rutinas se materializan en la timezone de `clinic_settings.timezone` (helpers puros en `lib/tasks/tz.ts`, recurrencia en `lib/tasks/recurrence.ts`). Ambos con tests unitarios.

**Evidencia**: `tasks.requires_evidence` bloquea el pase a `DONE` sin `evidence_note` en las **tres** vías de escritura: alta (`createTask`), edición (`updateTask`) y arrastre (`reorderColumn`). El flag se lee siempre de la fila guardada, nunca del body — mandarlo en el PATCH que cierra la tarea desactivaba el candado. Es lo que sostiene el registro de esterilización, el arqueo y las revisiones legales.

**Rediseño del 14/11/2026** (la clínica: «se ve raro, se acumulan cartas, scroll infinito»):
- **Abre en «Hoy»** (`components/tasks/TodayView.tsx`), no en el tablero: secciones
  Para hoy · Vencidas · Próximos 7 días · Sin fecha · Hechas hoy, plegables, con
  las cinco primeras a la vista y «Ver N más». Arriba, `TasksHero` (anillo de lo
  de hoy + Vencidas · Próximas · A tiempo); la «carga por persona» y el % por
  origen (`StatsBar`) se quitaron. Pestañas con píldora deslizante (`ViewSwitch`),
  filtros (persona incluida) tras el botón «Filtros».
- Al marcar una tarea, el check rebota y la fila sale deslizándose (`.task-leave`,
  480 ms) ANTES de pedir el cambio; `setLeaving(false)` va en la misma tanda que
  `onComplete` para que un rechazo del servidor no la deje invisible.
- **Tablero**: cada columna se desplaza por dentro (`max-h` + `overflow-y-auto`),
  tarjetas blancas sin descripción ni etiquetas.
- ⚠️ **Las rutinas no se acumulan** (migración `0073` + `archiveSupersededOccurrences`
  en `materialize.ts`): una ocurrencia de un día ya pasado sin hacer se ARCHIVA
  cuando existe otra más nueva de la misma rutina (la de hoy nunca). En Respinens
  había 152 rutinas vencidas (35 «Cierre de clínica»). Archivar no borra.
- `TasksWorkspace` acepta `initialView` (los tests del tablero pasan `"board"`).
- **Tablero de tres columnas**: Por hacer · En curso · Hecho (`BOARD_STATUSES`
  en `lib/tasks/constants.ts`, también en los selectores del alta y del
  detalle). `IN_REVIEW` sigue en el enum por compatibilidad; la `0075` pasó las
  que había a En curso y el tablero pinta ahí cualquiera que apareciera.
- ⚠️ **Sin rutinas ni automatizaciones de serie** (migración `0074`, 14/11/2026):
  el catálogo dental (16 rutinas) y las 10 reglas de sistema venían ENCENDIDAS
  sin pedirlas y llenaban Tareas (Respinens: casi 200 abiertas, 3 cerradas en
  un mes). Se borraron las de sistema, se archivaron sus tareas abiertas y ya
  no se siembra nada (ni al entrar en Tareas ni en `GET /api/tasks/automations`;
  la acción `seed` de `/api/tasks/templates` se quitó). Cada clínica crea las
  suyas: **Nueva rutina** (`RoutineDialog`: qué, cada cuánto, hora, quién,
  pasos) y **Nueva automatización** (`AutomationBuilder`). Sin regla,
  `runTaskAutomation` devuelve `no_rule` y no crea nada: la confirmación del
  día, los traspasos de WhatsApp, etc. siguen avisando por la tarjeta del chat
  interno. No volver a encender reglas por defecto.

**Roles**: `viewer` mira, `operator` crea/mueve/cierra, `admin` toca rutinas y automatizaciones (`lib/tasks/auth.ts`).

**Auto-provisión**: la primera visita a la página siembra el catálogo de 16 rutinas dentales, las reglas de automatización y materializa lo del día. Idempotente.
