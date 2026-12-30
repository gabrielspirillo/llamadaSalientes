# Infra, deploy y operación

## Stack productivo

**Host**: VPS Hostinger `72.60.212.232` (root SSH habilitado con key ed25519).
**Orchestrator**: Dokploy v0.28.8 en `https://vpsdokploy.futuradigital.es`.
**Proyecto Dokploy**: `Cliniq Production` (id `U3-2CBc_BxA-kgCkDSRN1`, env id `AVudgZe1dWT5lpvq7_3eU`, org `l-VR189MHaOcP8O_Vg7I_`).

| Servicio          | Tipo Dokploy   | App name (Swarm)            | Dominio público                                    | Notas                                           |
|-------------------|----------------|------------------------------|----------------------------------------------------|-------------------------------------------------|
| cliniq-postgres   | Database (PG16)| `cliniq-postgres-hn8mnb`     | interno (port 5432)                                | `cliniq` user / `cliniq` db. Persisted volume.  |
| cliniq-redis      | Database (R7)  | `cliniq-redis-p3hfxn`        | interno (port 6379)                                | password protected. Para BullMQ.                |
| cliniq-minio      | Application    | `cliniq-minio-qw28tw`        | `s3.futuradigital.es` (API), `minio.futuradigital.es` (console) | Buckets: `whatsapp-media` (público read), `retell-recordings` (privado). |
| cliniq-web        | Application Git| `cliniq-web-n1jguw`          | `app.futuradigital.es`                             | Next.js 15 standalone. Branch tracked: `main`.  |
| cliniq-worker     | Application Git| `cliniq-worker-fwxgf9`       | sin HTTP                                           | BullMQ worker. Branch tracked: `main`.          |

**Hostnames internos** (red Docker `dokploy-network`): los servicios se llaman entre sí por el appName completo. Ej:
- `DATABASE_URL = postgres://cliniq:<pwd>@cliniq-postgres-hn8mnb:5432/cliniq`
- `REDIS_URL = redis://default:<pwd>@cliniq-redis-p3hfxn:6379`
- `S3_ENDPOINT = http://cliniq-minio-qw28tw:9000` (interno) / `S3_PUBLIC_BASE_URL = https://s3.futuradigital.es` (público para URLs en el inbox UI).

## Deploy: el build vive en GitHub Actions, NO en el VPS

**Para desplegar basta con mergear a `main`.** Lo que pasa después está en
`.github/workflows/ci.yml`: GitHub corre biome + typecheck + vitest, construye
las dos imágenes, las publica en GHCR y llama a la API de Dokploy, que sólo baja
la imagen y reinicia. **Si el CI está en rojo, no se despliega.**

Antes compilaba el propio VPS y cada push costaba **4m23s–7m50s**. El worker,
que no compila nada, tardaba 8 segundos en el mismo circuito: toda la
diferencia era el `next build`, en frío, compitiendo con Postgres, Redis, MinIO
y los dos contenedores de la app en la misma máquina. Los picos de 7–8 min eran
el primer deploy de cada día, cuando la limpieza diaria de Docker ya se había
llevado la capa del `pnpm install`.

Medido en Actions (imagen web): **5m31s** en frío absoluto, **3m35s** con las
capas cacheadas y **3m16s** en régimen. Dentro de eso, el `next build` en sí son
**30 segundos**: el resto es el circuito de Docker —capas, push a GHCR y
guardado de la caché—, que es donde queda margen si algún día vuelve a molestar.
Los tres jobs corren en paralelo, así que el minuto de tests no suma.

- **Imágenes**: `ghcr.io/gabrielspirillo/llamadasalientes/{web,worker}`, tag por
  commit. El paquete es **privado**: Dokploy se autentica con el PAT de
  `GHCR_PULL_TOKEN`, que el workflow reenvía en cada deploy.
- **El worker se despliega ANTES que el web**: aplica las migraciones al
  arrancar, así que el web no puede adelantarse a un esquema que no existe. El
  workflow sondea el estado y aborta si el worker falla.
- **Los secretos del build no van como build-arg**, sino como secretos de
  BuildKit (`--mount=type=secret` en `Dockerfile.web`): un ARG queda en el
  historial de la imagen y esta imagen se publica. Sólo las `NEXT_PUBLIC_*` van
  como build-arg, porque acaban embebidas en el JS del navegador de todos modos.
- **`experimental.cpus` y la optimización de memoria son configurables**
  (`NEXT_BUILD_CPUS`, `NEXT_BUILD_LOW_MEMORY`). Los defaults siguen siendo los
  del VPS (2 cores, sin OOM); el workflow los sube porque el runner está vacío.
- ⚠️ **No volver a poner la Fuente del servicio en Git.** Eso devuelve el build
  al VPS. Los dos servicios están fijados a Imagen Docker, y `autoDeploy` está
  apagado para que el webhook de push no dispare un deploy en paralelo.

Secrets que el workflow necesita (repo → Settings → Secrets and variables →
Actions): `DOKPLOY_API_KEY`, `GHCR_PULL_USER`, `GHCR_PULL_TOKEN`,
`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`,
`CLERK_WEBHOOK_SIGNING_SECRET`, `DATABASE_URL`, `DIRECT_URL`, `ENCRYPTION_KEY`
y, si se usa, `SENTRY_DSN`.

**Los dos servicios Git clonan por SSH, no por HTTPS.** Con `customGitUrl` en
`https://github.com/...` los despliegues **manuales** fallaban en 0,3 s con
`could not read Username for 'https://github.com'`. Los disparados por push sí
funcionaban, y eso enmascaraba el problema: el worker se quedó sin desplegar
desde el 1 de septiembre sin que nadie lo notara. Configuración correcta, ya
aplicada en `cliniq-web` y `cliniq-worker`:

- `customGitUrl` = `git@github.com:gabrielspirillo/llamadaSalientes.git`
- `customGitSSHKeyId` = la clave llamada **`github`** en Dokploy → SSH Keys
  (registrada como deploy key en el repo; la otra, `github2`, no se comprobó)

Si vuelve a fallar el clonado, lo primero es mirar si alguien devolvió la URL a HTTPS.

## Env vars del stack

Vars críticas y dónde se setean. Lista completa en `.env.example`.

**Build args** (necesarias también en build de Dokploy para `next build` no crashee al prerender Clerk):
- `NEXT_PUBLIC_APP_URL=https://app.futuradigital.es`
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_WEBHOOK_SIGNING_SECRET`
- `DATABASE_URL`, `DIRECT_URL`
- `ENCRYPTION_KEY`

**Clerk en local**: las claves de Clerk son obligatorias en producción y
opcionales en desarrollo (`lib/env.ts`). Sin ellas, `@clerk/nextjs` arranca en
modo *keyless* y crea una instancia temporal, que es lo que permite levantar el
panel en local sin repartir las claves del entorno real. La instancia temporal
queda en `apps/web/.clerk/` (ignorado por git).

**Runtime env**: ver `.env.example`. Las que cambiaron respecto al setup viejo:
- ❌ Eliminadas: `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_WHATSAPP_BUCKET`
- ✅ Nuevas: `REDIS_URL`, `S3_ENDPOINT`, `S3_PUBLIC_BASE_URL`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET_WHATSAPP`, `S3_FORCE_PATH_STYLE`
- ✅ R2 ahora apunta a MinIO: `R2_ENDPOINT=http://cliniq-minio-qw28tw:9000`, `R2_REGION`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET=retell-recordings`, `R2_FORCE_PATH_STYLE=true`

## SaaS que SÍ siguen activos

| Servicio   | Para qué                                       | Notas operativas                                                                 |
|------------|------------------------------------------------|----------------------------------------------------------------------------------|
| Clerk      | Auth (login + organizations multi-tenant)      | Webhook URL en dashboard apunta a `https://app.futuradigital.es/api/webhooks/clerk`. Test keys en uso actualmente. |
| Retell     | Voice AI (inbound + outbound)                  | API key `RETELL_API_KEY`. Webhook signing key todavía PENDIENTE. SIP trunk Zadarma cargado en Retell dashboard (sin SIP REGISTER persistente — Zadarma muestra offline, es normal). |
| Twilio     | WhatsApp + SMS (cuando se use)                 | Credenciales globales `TWILIO_ACCOUNT_SID/API_KEY/API_SECRET`. Webhook pendiente reapuntar a `app.futuradigital.es`. |
| Zadarma    | Telefonía (DIDs + SIP trunk)                   | Cabinet `cabinet.zadarma.com`. Inbound webhook configurado a `app.futuradigital.es/api/zadarma/webhook`. No expone API para setear webhook. |
| OpenAI     | **Único modelo de la plataforma**: `gpt-5.4` para el asistente de WhatsApp, el entrenador, imágenes y PDF, resúmenes e insights de llamadas; `gpt-4o-transcribe` (caída a `whisper-1`, `OPENAI_TRANSCRIBE_MODEL`) para notas de voz | `OPENAI_API_KEY`. Modelo en `OPENAI_AGENT_MODEL` (`lib/openai/model.ts`). ⚠️ **Gemini se retiró del todo el 6/11/2026** a pedido de la clínica (fallaba al interpretar): no volver a añadirlo ni como respaldo. `GEMINI_*` y `OPENAI_AGENT_FALLBACK_MODEL` ya no se leen. |
| GoHighLevel| CRM por tenant (contactos, calendar)           | Soporta OAuth (client_id/secret) y PIT (`pit-...`). Per-tenant en BD encrypted.  |

## Acceso al server

SSH key ya instalada como `~/.ssh/dokploy_server` en codespaces previos. Para una sesión nueva:

```bash
# Si la sesión actual no tiene la key, regenerala y mandala vía paramiko:
pip3 install --quiet paramiko
ssh-keygen -t ed25519 -f ~/.ssh/dokploy_server -N "" -C "claude-code@codespace"
# Después instalá la pubkey en el server (1 vez, password root).
```

⚠️ **Si SSH/HTTP a `72.60.212.232` da timeout**: el upstream de Hostinger a veces filtra rangos de Azure (de donde sale Codespace). Verificá la IP de egreso con `curl https://api.ipify.org`. Si está bloqueada, no hay forma de destrabarlo desde nuestro lado — hay que pedirle al usuario que abra terminal en su Mac y corra los comandos como relay. Esto pasó en la sesión inicial de la migración.

## API de Dokploy

Dokploy expone REST + tRPC en `https://vpsdokploy.futuradigital.es/api/...`. Auth con header `x-api-key: <token>` (NO `Authorization: Bearer`).

Token API ya generado y guardado por el usuario. **No está en este repo y no debe estarlo**: este repositorio es público, así que escribirlo aquí sería publicarlo. Pedirlo cuando haga falta.

IDs de aplicación: `cliniq-web` = `haWRYSRoJ65pdbPLKzfnJ`, `cliniq-worker` = `d74nHjRGQsplPqFALx-RP`.
Para diagnosticar despliegues sin entrar a la interfaz, `deployment.all?applicationId=…`
devuelve el estado y la duración de cada intento — un fallo de 0,3 s es de
clonado, uno de varios minutos es del build.

Endpoints útiles:
- `POST /api/project.create` — crear project
- `POST /api/postgres.create`, `redis.create`, `application.create`
- `POST /api/application.saveDockerProvider` — config Docker (requiere `username`, `password`, `registryUrl`, todos pueden ser `null`)
- `POST /api/application.saveEnvironment` — env + buildArgs (requiere `buildArgs`, `buildSecrets`, `createEnvFile` aunque sean null/default)
- `POST /api/application.update` — buildType, dockerfile, sourceType, customGitUrl, etc.
- `POST /api/mounts.create` — volumes (campo es `serviceId` y `serviceType`, no `applicationId`)
- `POST /api/domain.create` — Traefik domains
- `POST /api/application.deploy`, `postgres.deploy`, `redis.deploy` — trigger deploy
- `GET /api/project.one?projectId=X` — REST style query string, NO `?input={...}` JSON
- `GET /api/application.one?applicationId=X` — idem REST

## Migración de datos (clean-start)

La migración a Dokploy fue **clean-start** — no se trajeron datos de Supabase. Las 10 migraciones SQL (`supabase/migrations/0000_init.sql` a `0009_*.sql`) más `0010_telephony_zadarma.sql` se aplicaron al Postgres nuevo. Tenants se re-onboardean.

Scripts de migración (`scripts/migrate/`) existen por si en el futuro se necesita: pg_dump Supabase → restore + copia storage. **No probados con datos reales**.

## Consulta de diagnóstico de solo lectura (`/api/internal/diagnostico`)

Para diagnosticar producción sin abrir el puerto de Postgres ni SSH (desde las
sesiones en la nube sólo llegan los puertos 80/443). `POST` con cabecera
`x-diagnostic-token` y `{ "query": "select …" }`. Se activa SÓLO si el
servicio `cliniq-web` tiene `DIAGNOSTIC_TOKEN` (32+ caracteres) en su entorno
de Dokploy; sin ella responde 404. Una sola sentencia `SELECT`/`WITH`
(`guardDiagnosticQuery`, `lib/diagnostics/sql-guard.ts`, con tests), dentro de
una transacción `READ ONLY` con tope de 15 s y 500 filas. El log guarda la
huella de la consulta, nunca el texto ni las filas. Para cerrarla: borrar la
variable y reiniciar el servicio. Devuelve datos de pacientes: no pegar sus
resultados en el repo.

## Pendientes operativos conocidos (snapshot)

Estos quedan como TODO para futuras sesiones:

1. Reapuntar webhook **Twilio WhatsApp** del número productivo a `https://app.futuradigital.es/api/webhooks/whatsapp/twilio` (Twilio Console → Phone Numbers → Messaging URL).
2. Reapuntar webhook **Retell** a `https://app.futuradigital.es/api/webhooks/retell` + conseguir + setear `RETELL_WEBHOOK_SIGNING_KEY` en env.
3. Pasar Clerk de **test keys** a **production keys** cuando se acerque el cutover real.
4. Borrar org **huérfana** `org_3DPj5m8J9lGStm3zXUpQzKBWdFd` en Clerk (creada pre-fix del webhook; no tiene tenant en BD).
5. **Saldo de Zadarma** (PBX 569854, trunk `569854-100` detrás del +34919932263). El 2026-09-11 estaba a cero: la centralita contesta con la locución "no hay fondos suficientes", Retell la da por conectada (`ended`/`agent_hangup`, ~16 s) y `triggerCallback` devuelve `ok`, así que la app dice "te estamos llamando" y nadie recibe nada. Ante cualquier "no me llama", mirar primero la transcripción en Retell de producción: si el "user" es una locución de Zadarma, es saldo, no código. Recargar y comprobar en cabinet el historial del 5 y 7 de septiembre (fraude IRSF por la demo pública). El `dial_no_answer` de mayo era otro problema.
6. ⚠️ **Repegar las URLs de los webhooks de GHL con su token.** Los webhooks de GoHighLevel ahora exigen un token por tenant y rechazan con 401 sin él. Al primer intento fallido, el contenedor loguea la URL exacta a configurar (`[ghl-webhook] token inválido o ausente ... Configurá esta URL en GHL: ...`). Va en GHL → Settings → Integrations → Webhooks, para los dos endpoints (`/contact` y `/appointment`).
7. **Reconectar las instancias de Evolution.** El webhook de Evolution también lleva token; se registra solo al crear o reconectar la instancia desde el panel, pero las instancias ya existentes siguen apuntando a la URL vieja y devolverán 401. Reconectarlas desde `/dashboard/whatsapp/integrations`.
8. **Confirmar la persistencia de Redis en Dokploy** (AOF o RDB en `cliniq-redis`). Los `reminder-send` son jobs *delayed* y viven sólo en Redis: sin persistencia, un reinicio los borra. Ya hay una red de seguridad (`reconcileOverdueReminders`, dentro del barrido diario) que re-encola los `SCHEDULED` vencidos, pero es una red, no un sustituto.
9. Rotar `ENCRYPTION_KEY` invalida los tokens de webhook (se derivan de ella) — hay que repetir los pasos 6 y 7 después de rotarla.
