# Finanzas y facturas

## Módulo Finanzas (contratable: `enabled_modules.finance`)

Sección `/dashboard/finanzas` (label "Finanzas", icono cartera). Lo pidió
**Respinens**: ver el negocio entero —lo que entra contra lo que sale, con los
tickets y las facturas guardados— y los indicadores que dicen si la clínica va
bien. Es un módulo contratable como WhatsApp o las llamadas: la migración
`0036_finanzas.sql` se lo enciende a Respinens (por slug, como el perfil de
atención) y Futura lo enciende o apaga a cualquiera desde Configuración →
Módulos. Sin él, el sidebar lo muestra con candado y `ModuleGate` lo tapa.

**Los cobros de las citas NO se duplican.** La ficha del paciente sigue siendo
la dueña de `patient_charges`; el módulo los LEE y los une con su libro propio
en un libro unificado (`LedgerLine`, `lib/finance/model.ts`). Tres fuentes:

| `source` | Qué es | De dónde |
|---|---|---|
| `entry` | Gasto o ingreso que no viene de una cita (alquiler, luz, un bono) | `finance_entries` |
| `charge` | El cobro de una cita, tal como lo dejó la ficha | `patient_charges` + su cita |
| `appointment` | Sesión ya pasada y no anulada **sin ningún cargo**: la fuga de cobro | `agenda_appointments` sin fila en `patient_charges` |

**Tablas** (`0036`): `finance_categories` (con la marca **`is_fixed`**: se paga
haya o no pacientes; es lo que sostiene el punto de equilibrio),
`finance_entries` (dos fechas: `occurred_on` = devengo, `paid_on` = caja),
`finance_entry_files` (comprobantes en el bucket interno, URL firmada en cada
lectura por `GET /api/finanzas/files/[id]`) y `finance_settings` (objetivo de
ingresos mensual). Se siembran 14 categorías de gasto y 3 de ingreso la primera
vez (`ensureFinanceProvisioned`, idempotente por único parcial); se renombran o
archivan, no se borran.

**Cobrado o facturado** (`basis`, en la URL: `cash` | `accrual`): en el panel
se llaman así porque "caja" y "devengo" son jerga (revisión del 2026-09-23).
Cobrado cuenta lo pagado por fecha de pago; facturado cuenta por la fecha del
gasto o de la sesión, pagado o no. Lo
pendiente de cobrar y de pagar es un **saldo a fecha**, no un flujo: una sesión
de hace tres meses sin cobrar sigue pendiente aunque el período sea "este mes"
(`openBalances`). Los períodos en curso (este mes, trimestre, año) van hasta
HOY y se comparan con el mismo tramo transcurrido del anterior
(`resolvePeriod`): comparar 23 días de septiembre con agosto entero diría que
el mes va fatal.

**Pestañas por URL** (`?tab=`): **Resumen** (sólo admin: KPI con variación,
semáforo de salud, punto de equilibrio, objetivo, ingresos vs gastos, resultado
acumulado, gastos por categoría, ingresos por tratamiento/profesional/método,
fijos vs variables, pendiente de cobro por antigüedad), **Movimientos** (el
libro con filtros de período, base, tipo, estado, categoría, profesional,
método, origen y texto; alta/edición/pago/comprobante/borrado por línea; "traer
gastos recurrentes del mes"), **Documentos** (todos los comprobantes, del libro
y de los cobros de citas; subir uno abre el alta con el archivo puesto: no
existe un comprobante sin su gasto) y **Ajustes** (sólo admin: categorías,
casilla de fijo, objetivo mensual). `GET /api/finanzas/export` devuelve el
libro filtrado en CSV a la española (`;`, coma decimal, BOM) para la gestoría.

**El semáforo** (`healthReport`, umbrales en `HEALTH_THRESHOLDS`): margen neto,
ingresos vs anterior, pendiente de cobro sobre ingresos, cobertura de fijos,
dependencia de un profesional, sesiones sin cobro registrado y punto de
equilibrio (fijos mensuales / (ticket medio − variable por sesión)). Cada señal
lleva icono, valor y explicación; nunca sólo color. Todo lo puro tiene tests en
`tests/unit/finanzas-modelo.test.ts`.

**Roles** (`lib/finance/auth.ts`): `admin` (la dueña, y Futura) lo ve todo y es
quien borra; `operator` (recepción) carga gastos y comprobantes y ve el libro;
`viewer` y un profesional con acceso restringido no entran. Los cobros de las
citas se tocan desde la ficha del paciente, nunca desde aquí.

**Recurrentes** (`recurrence`: MONTHLY | QUARTERLY | YEARLY, migración `0037`;
`is_recurring` queda como bandera): desde Movimientos se "traen" al mes actual
los que tocan (los mensuales del mes anterior, los trimestrales de hace tres,
los anuales de hace doce): se copian PENDIENTES con
`dedupe_key = rec:<raíz>:<YYYY-MM>`, así que volver a pulsar no duplica
(`replicateRecurring`). El aviso sólo sale si hay candidatos
(`countRecurringCandidates`). No hay cron: es un clic a principio de mes.

**Revisión de UX del 2026-09-23** (50 puntos de una recorrida en producción),
lo que quedó decidido: el Resultado va arriba y grande, Ingresos (verde) y
Gastos (ámbar) debajo y el resto como KPI compactos que llevan a Movimientos
con el filtro puesto; el estado vacío va arriba con el alta dentro y las
tarjetas atenuadas; la variación se lee "vs. agosto 2026" (`previousLabel`
de `resolvePeriod`); los filtros a la vista son período, tipo, estado y
búsqueda, el resto bajo «Más filtros» y como chips; el modal tiene el pie
fijo, validación por campo, IVA por tipo (21/10/4/exento, `taxFromGross`),
método recordado en `localStorage` por tipo, una sola fecha salvo "se pagó
otro día", proveedores sugeridos con su categoría habitual
(`listCounterparties`) y "Guardar y cargar otro"; los comprobantes se
enseñan como dos tipos (factura / ticket o justificante,
`documentKindGroup`) aunque la base guarde tres; en Ajustes todo se guarda
al momento con "Guardado", las categorías se ordenan con flechas
(`reorderCategories`), muestran cuántos movimientos tienen y las archivadas
tienen su sección. Los plurales van por `plural()`: "1 sesión", "3 sesiones".
Pendientes de esa revisión, sin hacer: acciones masivas en el libro, OCR de
facturas, miniaturas y ZIP por período en Documentos, arrastrar categorías.

**El buscador global** (`lib/data/search.ts`) incluye los movimientos del
libro (concepto, proveedor, notas) cuando la clínica tiene el módulo; un
resultado lleva a Movimientos con la búsqueda puesta.

**Rediseño del Resumen (16/11/2026)**. Con los datos de Respinens a la vista
(ningún gasto apuntado, tratamientos sin precio, 178 sesiones en octubre y 68
con cobro), el Resumen pasó de «KPI y gráficos» a «cómo vas y qué harías»:
- **Bloque oscuro de arriba** (`PulseHero`, `components/finanzas/resumen-blocks.tsx`,
  el mismo `data-slot="hero"` del «Hoy»): resultado grande, ingresos · gastos ·
  margen, «de cada 100 € que entran, X se quedan», lo acumulado (entra / sale)
  y, en el mes en curso, la **previsión de cierre**: lo cobrado + las citas
  agendadas hasta fin de mes (a su precio o, sin él, al ticket medio;
  `monthForecast`, datos de `getFinanceOutlook`). El objetivo se cambia ahí
  mismo (`GoalInline tone="dark"`).
- **«Qué haría ahora»** (`financeInsights`, `lib/finance/insights.ts`, puro,
  tests `finanzas-recomendaciones`): frases con las cifras de la clínica,
  ordenadas por tono (urgente · mejora · va bien) y dinero. Reglas: sin gastos
  apuntados, sesiones sin cobro (al ticket medio), cobros de más de 30 días,
  tratamientos sin precio, caída o subida de ingresos (y si es por sesiones o
  por precio), ticket por debajo de la tarifa, un gasto que se dispara, punto
  de equilibrio, dependencia de una persona, gastos sin pagar y previsión
  frente al objetivo. Una regla nueva va ahí con su test; nunca un texto
  genérico sin número.
- **Diagnóstico**: el mismo `healthReport` en anillo de 0 a 100; las señales
  sin dato dicen «Falta dato» en vez de puntuar.
- ⚠️ **Gráficos hechos a mano, sin recharts** (`components/finanzas/fin-charts.tsx`):
  barras en HTML que crecen con `transform`, líneas en SVG que se desvelan con
  `clip-path` (`.reveal-x`; con `vector-effect` un trazo con guiones salía
  entrecortado) y donut con `.donut-seg`. Por días no se pinta el resultado
  (el alquiler cae un día y es ruido) y los meses vacíos del principio se
  recortan. Se fueron `finance-charts`, `charts-lazy`, `health-card` y
  `breakdown-list`.
- ⚠️ **Los fijos de un mes a medias no se estiran** (`breakEven`:
  `fijos / max(1, meses)`): el día 16 el alquiler del mes ya está pagado
  entero; antes salía casi el doble.
- **Movimientos** (`ledger-table.tsx`): filas compactas agrupadas por día con
  su neto, que se abren al tocarlas (comprobantes, pagar, editar, adjuntar,
  borrar, ir a la ficha) y 14 días cada vez. Antes cada movimiento era una
  tarjeta con sus botones a la vista: 93 movimientos, 12.000 px de scroll.

**Revisión de diseño del Resumen (16/11/2026, tarde)**: nada de cifras que
mienten cuando falta un dato.
- Sin gastos apuntados: el Margen sale «—» (no 100 %), la barra «de cada 100 €»
  se sustituye por un aviso y la señal de margen del diagnóstico es «Falta dato».
- Con lo pendiente sin importe (tratamientos sin precio) la señal de pendiente
  es «Falta dato» (antes «0,00 €» en verde) y la tarjeta Pendiente de cobro
  cuenta sesiones y lo explica.
- `breakEven` sin fijos devuelve `null` (antes «0 sesiones/mes» en verde).
- **Sin nota global con menos de tres señales con dato** (`HEALTH_MIN_SIGNALS`):
  dos señales daban «En riesgo · 25».
- Eje del gráfico en pasos redondos (0 · 100 · 200 €), estimaciones sin
  céntimos (`formatEuros`), catálogos en MAYÚSCULAS en minúscula para leerlos
  (`displayName`) y filtros en una fila (en móvil, el período es un selector).

## Facturas desde la ficha del paciente

Pestaña **Contable** de la ficha → **Nueva factura** (migración `0042_facturas.sql`).
El diseño es la plantilla de Respinens (`Factura Respinens.html`, Claude Design):
logo centrado, banda Documento · Nº · Fecha · Total, Emisor / Facturar a ·
Tutor/a legal / Paciente, tabla de conceptos, base + IVA + total, forma de
pago, observaciones y pie verde. Se dibuja con pdf-lib (`lib/invoices/pdf.ts`,
puro, con tests), igual que el consentimiento.

- **Autocompletado**: tutor titular (nombre, teléfono, correo) de la ficha;
  NIF y dirección del propio tutor (`guardians[].taxId/address`, se recuerdan
  al emitir) o, si no, del último consentimiento; sesiones atendidas sin
  facturar ya marcadas y agrupadas por concepto + precio
  (`groupSessionsIntoItems`); precio del cobro o del tratamiento; forma de
  pago del cobro; concepto por defecto de la clínica.
- **Emisor** en `invoice_settings` (una fila por clínica; la 0042 siembra la de
  Respinens con los datos de su plantilla). Se edita en Finanzas → Ajustes →
  Datos de facturación. Sin fila, se factura a nombre de la clínica.
- **Numeración** `AAAA-0000001` por año, asignada dentro de una transacción con
  `SELECT … FOR UPDATE` sobre `invoice_settings` (dos altas a la vez no sacan
  el mismo número). El próximo número se puede ajustar para continuar una
  serie existente.
- **Inmutable**: la factura copia emisor y destinatario al emitirse. No se
  borra: se **anula** (sólo admin), el número queda, las sesiones vuelven a ser
  facturables y el PDF se regenera con la marca ANULADA.
- `patient_charges.invoice_id` une cobro y factura: una sesión en una factura
  viva no se vuelve a ofrecer. Al emitir se puede registrar el cobro de las
  sesiones pendientes con la misma forma y fecha.
- **El PDF se genera al pedirlo**, no se sirve desde el bucket:
  `GET /api/facturas/[id]/pdf` lo renderiza y lo entrega (`?download=1` como
  adjunto, sin él se abre). La primera versión guardaba el PDF en MinIO y
  redirigía a una URL firmada; en producción ese paso fallaba y la ruta
  respondía 404 con la factura ya emitida. Como la factura es inmutable,
  generarla otra vez da el mismo documento; la copia en el bucket queda como
  archivo best-effort (`archivePdf`). El logo se cachea una hora por proceso.
- **Enviar**: descargar, correo (`mailto:` ya escrito; el PDF se adjunta a
  mano) o WhatsApp (`connector.sendMedia('document')`). El proveedor baja el
  PDF de un enlace **público y firmado de la propia app**
  (`/api/public/facturas/[id]?exp=&sig=`, HMAC de clínica + factura +
  caducidad derivado de `ENCRYPTION_KEY`, 72 h; `lib/invoices/public-link.ts`),
  no del bucket. Queda en el inbox como PDF enviado por el equipo.
- ⚠️ **El modal sólo se reinicia al abrirse** (`wasOpen` ref), no cuando
  cambian sus props: tras emitir, la ficha se refresca y llegan `defaults` y
  `candidates` nuevos, y con un efecto que dependía de ellos la pantalla de
  "factura emitida" se borraba sola. Hay test de regresión.
