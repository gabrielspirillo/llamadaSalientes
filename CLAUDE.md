# CLAUDE.md

Guía persistente para futuras sesiones de Claude trabajando en este repo.

## ⚠️ Reglas críticas (leer antes de cambiar nada de infra)

La app se migró de Vercel + Supabase + Inngest a un stack **self-hosted en Dokploy**. Las siguientes SaaS están **deprecadas y NO deben volver a usarse**:

| ❌ NO usar                  | ✅ Usar en su lugar                              |
|----------------------------|--------------------------------------------------|
| Supabase (Postgres + Auth) | Postgres self-hosted en Dokploy + Clerk (sigue)  |
| Supabase Storage           | MinIO self-hosted (bucket `whatsapp-media`)      |
| Inngest                    | BullMQ + Redis (worker process separado)         |
| Vercel (hosting)           | Dokploy (Docker + Traefik)                       |
| Cloudflare R2              | **No usar**. Recordings van también a MinIO (bucket `retell-recordings`). El módulo `lib/r2/client.ts` se mantiene por compat pero apunta a MinIO via `R2_ENDPOINT`. |

Si encontrás código que importe `@supabase/supabase-js`, `inngest`, o el cliente R2 con la URL nativa de Cloudflare → **eliminar / refactorizar** a su equivalente self-hosted.

## Qué leer según la tarea

El detalle de cada módulo (decisiones, incidentes, trampas) está en `docs/claude/`.
**Antes de tocar un tema, lee su archivo**; no los leas todos ni «por si acaso». Son
largos: busca primero el apartado con `grep -n '^## '` y lee ése.

| Si la tarea toca… | Lee |
|---|---|
| Deploy, Dokploy, VPS, variables de entorno, SaaS activos, consulta de diagnóstico, pendientes operativos | `docs/claude/infra.md` |
| Llamadas salientes o entrantes, Zadarma, SIP | `docs/claude/telefonia.md` |
| Cualquier cosa visual: Aurora, vidrio, móvil, barras de desplazamiento, título de la pestaña | `docs/claude/diseno.md` |
| Tareas, rutinas, automatizaciones | `docs/claude/tareas.md` |
| Citas, profesionales, huecos, adelantos, días especiales, confirmación del día, clínica sin CRM | `docs/claude/agenda.md` |
| Prompt o herramientas del asistente (WhatsApp o Retell), entrenamiento, modo DERIVE, revisión | `docs/claude/asistentes.md` |
| Evolution, mensajes que llegan tarde, canal caído | `docs/claude/whatsapp-canal.md` |
| Ficha del paciente, Respinens, duplicados, hermanos, consentimiento (Documenso), cobros de la ficha | `docs/claude/pacientes.md` |
| Finanzas y facturas | `docs/claude/finanzas.md` |
| Panel de inicio, campana, novedades, marca por clínica, equipo Futura, uso | `docs/claude/panel.md` |
| Chat interno del equipo, SSE | `docs/claude/mensajes.md` |
| Lentitud, cuelgues, Safari, recargas, layout del panel | `docs/claude/rendimiento.md` |

## Deploy, en corto

- **Para desplegar basta con mergear a `main`.** GitHub Actions corre los tests,
  construye las imágenes y avisa a Dokploy; con el CI en rojo no se despliega.
- El worker se despliega ANTES que el web: aplica las migraciones al arrancar.
- No volver a poner la Fuente de los servicios en Git (devuelve el build al VPS).
- Este repositorio es **público**: ningún secreto, token ni dato de pacientes aquí.

## Trampas que ya costaron caro

Una línea cada una; el porqué está en el archivo del tema.

- Tailwind 4: `border-(--color-border)`, nunca `border-[--color-border]`.
- Usar las primitivas de `components/ui/`; no inventar estilos. Sin `backdrop-filter`
  ni `filter` en animaciones: sólo `transform` y `opacity`.
- Nunca un `MutationObserver` sobre `<head>` (colgó la app el 17/11/2026).
- Sin `router.refresh()` después de una Server Action que ya hace `revalidatePath`.
- Toda ruta del panel lleva `loading.tsx` y `metadata.title`; nada de una query por fila.
- Tocar una cita de `agenda_appointments` obliga a pasar por `syncAppointmentEffects()`.
- Lo propio de una clínica va por `getCareProfile(tenantId)`, nunca `if (tenantId === …)`.
- GoHighLevel es opcional: nada puede depender de que haya CRM.
- No sembrar rutinas ni automatizaciones por defecto.
- Nunca anular una cita por falta de respuesta sin prueba de que el canal recibe.
- Las facturas emitidas no se borran: se anulan.
- El único modelo es OpenAI; Gemini se retiró y no vuelve ni como respaldo.
- Los textos para el modelo van en tú, nunca en vos. Las tools de Retell viven en
  Retell: tras cambiarlas, `scripts/retell/sync-agenda-tools.ts`.
- Los archivos privados los sirve la app, nunca una redirección a MinIO.

## Seguridad: invariantes que no se negocian

Escrito después de una auditoría que encontró varias de estas rotas. Antes de tocar estas zonas, leer esto.

- **Todo webhook público verifica antes de tocar la BD.** Los proveedores que firman (Clerk/svix, Retell, Twilio, Meta Cloud, Zadarma) se validan con su firma; los que no firman (GHL, Evolution) exigen el token por tenant de `lib/webhooks/tenant-token.ts`. Un identificador que manda el propio emisor (`locationId`, `instance`) NO es autenticación: es público o adivinable.
- **La verificación de firma nunca es condicional.** Un `if (signature) { ...verificar... }` se salta omitiendo el campo. Si el tenant tiene secret, la firma es obligatoria.
- **Los gates de rol normalizan antes de comparar.** Clerk guarda `member` / `org:admin`, no nuestros tres roles. Comparar el valor crudo contra la tabla de orden da `undefined < 2` → `false` y deja pasar a cualquiera. Usar siempre `normalizeRole()` de `lib/tasks/auth.ts`.
- **El rol se resuelve en un solo sitio: `resolveTenantRole()` (`lib/auth/tenant-role.ts`).** Futura (super-admin) es `admin` en cualquier clínica que gestione aunque no tenga fila en `tenant_memberships`; los gates de tareas, mensajes, recordatorios, lista de espera y agenda, y las páginas que pintan la UI por rol, pasan por ahí. Un gate nuevo que consulte `tenant_memberships` por su cuenta vuelve a dejar a Futura como `viewer` (es lo que impedía probar los asistentes de una clínica desde el modo Futura).
- **Esconder un botón no protege nada.** Toda ruta y toda Server Action que escriba valida el rol en el servidor (`denyUnlessRole()` de `lib/auth/api-guard.ts`).
- **Toda query lleva `tenant_id` en el `WHERE`**, lecturas y escrituras, incluso cuando el id viene de una fila ya validada. Es defensa en profundidad y además es lo que hace que se usen los índices, que lideran por `tenant_id`.
- **Los ids de usuario que llegan del cliente se validan contra la membresía del tenant** antes de darles acceso a nada (`upsertMembers` en `lib/messaging/channels.ts`). El fan-out de realtime publica a `im:user:<id>` sin tenant en la clave.
- **Los datos de paciente no van a los logs.** Los payloads de webhook se guardan con `redactWebhookPayload()`: la transcripción y la grabación se cifran en `calls`, volcarlas en claro en `webhook_logs` anula ese cifrado.
- **Todo endpoint público que gasta dinero lleva rate-limit por IP y tope global** (`lib/queue/rate-limit.ts`). Un límite por número de teléfono no sirve: se rotan números.
- **La demo pública sólo marca a la lista blanca de países** (`lib/calls/destination-allowlist.ts`, env `FUTURA_DEMO_ALLOWED_COUNTRY_CODES`, defecto ES/AR/UY/MX/CL/CO/PE). El rate-limit no frena el fraude IRSF: el 5 y 7 de septiembre de 2026 una ráfaga de `landing_demo` a Serbia, Kenia, Israel, Sri Lanka… vació el saldo de Zadarma y desde entonces la demo "conectaba" con la locución de "sin fondos" mientras la landing decía "te estamos llamando". No hay valor "todos": una variable vacía o inválida cae al defecto. Si se añade `1`, se abre también el Caribe.

## Colas: invariantes

- **Un `wa-process` que falla en todos los intentos no puede quedar en
  silencio** (`onWhatsappJobGaveUp`, enganchado al `failed` del worker en el
  último intento): guarda el run con el error (sale en «Revisión del
  asistente») y avisa al equipo como un traspaso (tarea + tarjeta). El 11/11
  una familia contestó a la pregunta de la fiebre y nadie le respondió en más
  de una hora: el job falló sin run y sólo quedó en el log. Al paciente no se
  le manda nada automático.

- **La clave del caché de pasos incluye `job.timestamp`** (`stepScope()`). Varios jobIds son estables por entidad (`rem-send-<reminderId>`), así que sin el timestamp una corrida nueva lee los pasos de la anterior. Ese bug hacía que un recordatorio reagendado no se enviara nunca.
- **Un envío externo y su marca en BD no comparten `step.run`.** Si falla la escritura, el reintento le vuelve a mandar el mensaje al paciente.
- **Un guard de "ya procesado" que lee y después actúa necesita lock** (`acquireLock()` de `lib/queue/lock.ts`) si el efecto ocurre antes de escribir la marca.
- **Toda llamada externa lleva timeout.** BullMQ renueva el lock mientras el handler está vivo, así que un fetch colgado no se marca stalled: inmoviliza el slot para siempre.
- **Los repeatables se registran con `upsertRepeatable()`**, que limpia la programación anterior: la clave de BullMQ deriva del patrón, así que cambiarlo deja la vieja corriendo en paralelo.

## Llamadas externas: el invariante que más se incumplía

**Toda llamada a un proveedor lleva `AbortSignal.timeout`.** Está escrito arriba
en «Colas: invariantes» desde siempre, y en septiembre de 2026 no lo cumplía
ninguno de los diez clientes HTTP del repo. Un proveedor que acepta la conexión
y no responde:

- cuelga el request de Node hasta el timeout del runtime (minutos), en el MISMO
  proceso que sirve el panel — de ahí buena parte del «se tilda»;
- o inmoviliza un slot del worker para siempre, porque BullMQ renueva el lock
  mientras el handler sigue vivo y el job nunca se marca stalled. El único modo
  de recuperar ese slot era un redeploy.

Ya lo llevan `lib/{openai,ghl,zadarma,twilio,logger}`, `lib/ghl/oauth.ts`,
`lib/whatsapp/{cloud,twilio,evolution}.ts`, `lib/whatsapp/agent/vision.ts` y el
proxy de grabaciones. **Un cliente nuevo sin tope es un bug, no un descuido.**

**Y ningún webhook público llama a un LLM antes de contestar.** El de Retell
resumía con el LLM antes del ack del evento más frecuente de la centralita, y
encima el job `process-call` ya resumía y pisaba el resultado: dos llamadas a un
LLM por llamada telefónica, una bloqueando. Ese trabajo va a la cola.

## Idioma

Comentarios de código, commit messages y mensajes UI: **español**. (Existing code convention.) PR descriptions y CLAUDE.md pueden ir en español o inglés, lo que sea más claro.

## Cómo testear builds antes de pushear

```bash
pnpm --filter web typecheck         # rápido
pnpm --filter web test              # vitest (unitarios; incluye los de componentes .tsx)
pnpm --filter web test:integration  # módulo Tareas contra un Postgres real (ver vitest.integration.config.ts)
pnpm --filter web build             # standalone build; necesita env vars con shape Clerk válido
```

## Branches & PRs

- `main` es la rama productiva. Dokploy auto-deploya desde main.
- Feature branches con prefijo `feat/`, `fix/`, `refactor/` según convenciones de commit (`feat:`, `fix:`, `refactor:`, `chore:`).
- Co-author footer en commits generados por Claude: `Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>`.

## Mantener esta guía corta

Este archivo se paga entero en cada llamada de cada sesión (llegó a 162 KB y llenaba
la ventana de contexto). Tope: **16 KB**. Lo que se aprende al terminar una tarea se
escribe en `docs/claude/<tema>.md`; aquí sólo entra, en una línea, lo que rompa cosas
fuera de su tema. Sin `@ruta`: un import se carga siempre.

---

**Última actualización**: 2026-12-30 (guía repartida por temas en `docs/claude/`).
