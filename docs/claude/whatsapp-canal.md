# Salud del canal de WhatsApp

## Salud del canal de WhatsApp (incidente del 11-12/11/2026)

Del 11/11 a las 18:15 al 12/11 a las 08:20 la sesión de Evolution de Respinens
recibía los mensajes con 2-4 h de retraso: sólo los entregaba al reconectarse,
cada ~50 min. Causa (logs de Evolution v2.3.7): sesión cifrada (Signal)
corrupta, `Bad MAC` y `jidDecode` en los reintentos, WhatsApp cortando el
stream; a las 08:20 la desvinculó (401). **Los envíos seguían funcionando**, así
que desde la app no se notaba nada. Consecuencias: los "1" del recordatorio no
llegaron, el asistente contestó a las 04:00 lo preguntado a las 19:00 y a las
12:30 se anularon siete citas (tres confirmadas a mano: ver abajo). El ciclo de
reconexiones cada 50 min empezó el 6/11, cinco días antes, sin que nadie lo
viera. Lo que quedó (migración `0071`, `lib/whatsapp/health.ts` +
`health-model.ts` puro con tests):

- **Se mide el retraso de cada entrante** (webhook de Evolution:
  `messageTimestamp` contra la hora de llegada, también los ecos del teléfono de
  la clínica). A tiempo (≤ 10 min) → `last_fresh_inbound_at`. ⚠️ **Un retraso
  pequeño o suelto NO cambia nada**: una familia sin cobertura o con el reloj
  del móvil mal llegaría "tarde" sin que el canal falle, y marcarlo apagaría
  las anulaciones y las ofertas, que es justo lo que la clínica quiere que
  funcione. Sólo cuenta como caída **más de 30 min de retraso en TRES
  conversaciones distintas en una hora** (el 11/11 eran 100-220 min en tandas
  de varias familias) → `last_lagged_inbound_at`, no fiable 90 min. `PENDING`
  (el segundo de cada reconexión) no cuenta; sólo `DISCONNECTED`/`ERROR`.
- Lo que depende de la hora en que se escribió un mensaje (aplazar a las 08:00,
  avisar al asistente del retraso, pasar al equipo lo de más de 12 h, ignorar
  un "1" escrito antes del recordatorio) **sólo se aplica con el canal caído**:
  un reloj mal no puede dejar a una familia sin respuesta.
- ⚠️ **Los avisos del canal son SÓLO para Futura** (tarjeta
  `wa.channel_problem` en #urgencias del tenant `FUTURA_TENANT_ID`, con el
  nombre de la clínica): retraso (una cada 3 h), desconexión (una por hora) e
  **inestable** (12 o más reconexiones en 24 h, la señal previa a la caída; una
  al día). La clínica no ve nada de fallos del proveedor; lo gestiona Futura.
- ⚠️ **Nunca se anula una cita por falta de respuesta sin prueba de que el
  canal recibe** (`cancelDoubt` en `day-of-run.ts`): la cita sigue "Agendada",
  el recordatorio salió con al menos 90 min de margen y entró algún mensaje a
  tiempo desde entonces sin ninguno con retraso. Si no, `outcome = NEEDS_CALL`:
  no se anula, tarea de llamar y tarjeta neutra para la clínica ("No ha
  contestado. La cita NO se ha anulado", sin mencionar WhatsApp). Su "1"
  tardío sigue valiendo.
- **Recordatorio a Futura mientras siga caído** (`remindStaleDisconnections`,
  en el tick de cada 5 min): cada 6 h, sólo canales que recibían mensajes en
  los últimos 7 días y sin otra conexión activa. El aviso de desconexión sale
  con el evento de Evolution; con la instancia borrada no llega ninguno más: el
  16-17/11/2026 Respinens estuvo 33 h sin WhatsApp con un único aviso.
  ⚠️ Corre en el WORKER: necesita `FUTURA_TENANT_ID` también en el entorno de
  `cliniq-worker` (en producción, sin ella no hay espacio de Futura y el aviso
  se queda en el log). El primer intento, el 17/11 a las 18:00, se reclamó y no
  publicó nada.
- **Confirmada hoy = confirmada**, haya salido o no el recordatorio. La
  excepción del panel sólo miraba citas sin recordatorio (fallo del 10/11): una
  confirmación a mano a las 08:31 se anulaba a las 12:30. Un "1" escrito ANTES
  del recordatorio de hoy (que llega tarde) no confirma.
- **Sin canal fiable los huecos esperan** (`offerFreedSlot`): van a
  `advance_offer_queue` (la misma cola de la noche), sin reserva, y
  `flushNightOfferQueue` los ofrece solos en cuanto el canal se recupera
  (dentro de 08-23 h, comprobando antes que sigan libres). Nada a la clínica.
- **Mensajes que llegan tarde**: el asistente recibe cuándo se escribieron
  (`lateNotice`, al final del prompt) para leer bien "hoy a las 19:00"; de
  noche (23-08) y con más de 30 min de retraso se contestan a las 08:00
  (`DeferJobError`); con más de 12 h (resincronización al volver a vincular) no
  se contestan solos: pasan al equipo.
- ⚠️ **El lote de una conversación empieza después del último mensaje ya
  contestado** (el disparador del último run), no después de la hora del run.
  Con la hora del run, lo que entraba mientras el asistente pensaba (~4 al día)
  no lo contestaba nadie.
- **Esperar a otro job no gasta intentos**: `ConversationBusyError` → el worker
  aplaza el mismo job (`moveToDelayed` + `DelayedError`, tope 40). Antes se
  agotaban los 3 intentos en 6 s y saltaba en falso el aviso de "no pudo
  contestar" (que además ya no avisa si otro lote cubrió el mensaje).
- Operativa pendiente tras el incidente: actualizar Evolution (bug de Baileys
  con contactos LID), recrear la instancia limpia y volver a vincular
  (borrando antes los dispositivos vinculados del teléfono), rotar el apikey de
  la instancia y el token del webhook (salen en claro en los logs VERBOSE),
  bajar el log a ERROR,WARN y dar acceso SSH para leer logs antiguos (Dokploy
  sólo guarda las últimas 10.000 líneas).
