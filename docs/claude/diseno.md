# Diseño de la interfaz

## Sistema de diseño "Aurora" (UI)

Todo el front comparte un único lenguaje visual. **No inventes estilos nuevos: usá las primitivas.**

**Tokens** (`apps/web/app/globals.css`, bloque `@theme`): canvas pastel (`--color-canvas` #f6f5fb), superficies blancas, escala de marca violeta `brand-50…900`, acentos `grape/blossom/mint/sky/honey/coral`, radios (`22px` tarjeta, `14px` campo, pill), sombras difusas (`--shadow-soft/lifted/float/glow`) y ~20 keyframes (`fade-up`, `pop`, `sheen`, `drift`, `draw`, `shimmer`, `grow-x/y`, `wave`…) expuestos como utilidades `animate-*`.

**Utilidades propias**: `.aurora-canvas` (fondo con auroras animadas), `.glass`, `.hover-lift`, `.press`, `.sheen`, `.spotlight`, `.text-gradient`, `.stagger` (+ `--i` inline), `.bar-fill`, `.skeleton`, `.equalizer`, `.gradient-ring`.

**Primitivas** (`apps/web/components/ui/`):
- `button.tsx` — variantes `primary` (gradiente + barrido), `secondary`, `soft`, `ghost`, `outline`, `danger`, `success`, `glass`, `link`; + `IconButton`.
- `card.tsx` — `Card` con `tone` (`default`, `glass`, pasteles, `night`) e `interactive`; `CardTopbar` (icono en chip + título + acción) unifica las cabeceras.
- `badge.tsx` — `Badge`, `Tag` (estilo `#etiqueta`, color estable por hash), `StatusDot`.
- `input.tsx` — `Input`, `Textarea`, `Select`, `Label`, `InputWithIcon`, `Switch`.
- `tabs.tsx` — pestañas con píldora en gradiente; `SegmentedNav` para tabs por URL.
- `table.tsx` — `TableWrap/Table/THead/HeadRow/TH/TR/TD`.
- `motion.tsx` — `Reveal`, `Stagger`, `Spotlight`, `AnimatedNumber` (IntersectionObserver, sin dependencias).
- `stat.tsx` — `StatTile` (KPI animado), `Sparkline`, `ProgressBar/Dots/Ring`, `Avatar`, `AvatarStack`, `Equalizer`.
- `feedback.tsx` — `EmptyState`, `Skeleton`, `SkeletonRows`, `Callout`, `SectionTitle`.

**Reglas**:
- ⚠️ **Tailwind 4: una variable CSS en una utilidad va entre paréntesis**,
  `border-(--color-border)`, `ring-(--color-border)`, `bg-(--color-canvas)`.
  La forma de Tailwind 3, `border-[--color-border]`, compila a
  `border-color: --color-border` (inválido), el navegador la descarta y el
  borde cae a `currentColor`: **todas las tarjetas salían con borde negro de
  1px** hasta el 2026-09-23, cuando se reemplazaron 300+ usos. Para un color
  del `@theme` también vale la utilidad directa (`border-border`).
- Sin dependencias de animación (nada de framer-motion): CSS + IntersectionObserver.
- `prefers-reduced-motion` desactiva todo el movimiento (ya está en globals.css).
- **Cambio de sección**: `app/(dashboard)/dashboard/template.tsx` envuelve cada
  página en `.route-view`; lo que entra nuevo (esqueleto y página) se funde en
  240 ms, SÓLO con opacidad (un `transform` haría de contenedor de los
  `position: fixed`). El esqueleto (`.page-skeleton`) espera 120 ms para no
  parpadear en navegaciones rápidas.
- **Plegar la barra lateral sin saltos**: el icono no se mueve (con 76 px ya
  queda centrado con el padding de siempre), los rótulos (`data-sidebar-hide`)
  se funden en vez de `display:none`, el selector de clínica se pliega en alto
  (`data-sidebar-collapse-y`) y no hay recentrado de filas. Sólo los iconos
  (`svg[data-sidebar-hide]`) siguen intercambiándose con `display`.
- Las reglas de `[data-reveal]` viven bajo `html.js`; la clase la pone un script inline del layout raíz para que sin JS el contenido igual se vea.
- La app es **light-only** a propósito: no hay toggle de tema ni variantes `dark:`.
- Toda página del panel usa `PageHeader` (con `eyebrow` + `icon`) y envuelve su contenido en `Card`/`CardTopbar`.

## Liquid Glass (capa de vidrio sobre Aurora, 10/11/2026)

El panel es de vidrio: todo cuelga de la clase **`liquid`** en la raíz del
layout (`app/(dashboard)/layout.tsx`) y de un bloque propio al final de
`globals.css`. **Quitar esa clase devuelve el diseño anterior entero.** No
cambia la distribución: vuelve de vidrio las superficies que ya existían.

- **Ganchos `data-slot`**, no clases nuevas en cada página: `sidebar` (isla
  flotante), `topbar` (cápsula verde intensa), `card` + `data-tone`, `stat`,
  `hero` / `hero-slot` / `hero-side` (bloque «Hoy»), `dialog`; `data-variant`
  en `Button` (botones de cristal: el principal vidrio verde, el resto vidrio
  claro); clases `lg-track` (pestañas) y `lg-field` (campos). Los paneles
  blancos hechos a mano se cogen con una regla general (`bg-white` + borde +
  esquinas grandes dentro de `main`).
- ⚠️ **El fondo de auroras va en el fondo de `.liquid`, repartido en % por toda
  la página, nunca en una capa `position: fixed`.** La primera versión era una
  capa fija del alto de la pantalla: en páginas largas se cortaba y el vidrio
  de las tarjetas enseñaba la línea. Intensidad baja a propósito.
- La cápsula superior flota 12 px más abajo, así que las barras fijas que iban
  a `top-[68px]` bajan a 80 px y son casi opacas: con más transparencia el
  texto de debajo se mezclaba con el de las pestañas al hacer scroll.
- Los modales se pintan fuera del panel: se alcanzan con
  `html:has(.liquid) [data-slot="dialog"]`. ⚠️ **Son blancos y opacos, sin
  desenfoque** (17/11/2026): en Safari el desenfoque del modal encima del del
  fondo dejaba media pantalla nítida y el título de la página se leía a través
  de la hoja de la cita. El fondo (`DialogOverlay`) es un velo verde al 55 %,
  también sin desenfoque.
- **Líneas del bloque «Hoy»** (`components/dashboard/hero-lines.tsx`): curvas
  finas con un destello menta que las recorre y deriva lenta, el mismo efecto que el fondo
  del portfolio en los verdes de la marca. Sólo SVG + CSS.
- Todo se apaga con «reducir movimiento» y, la transparencia, con «reducir
  transparencia». Reservar el desenfoque a superficies grandes: nunca a cada
  fila de una tabla.
- ⚠️ **Nunca escribir `-webkit-backdrop-filter` junto a `backdrop-filter`.** El
  minificador de Tailwind 4 (Lightning CSS) se quedaba sólo con la prefijada y
  Chrome no desenfocaba NADA (ni el vidrio ni la vieja `.glass`) hasta el
  10/11/2026. Se escribe sólo la estándar; el prefijo lo pone él.
- ⚠️ **Sin `backdrop-filter` en ningún sitio del panel** (tampoco modales ni
  clases `backdrop-blur-*` sueltas: el 17/11/2026 quedaban 17 en pestañas,
  pie de la nota, barra de la ficha, chat, menús y velos, y Raquel, con Safari
  en un MacBook Air, decía que la app «se congela»). Medido el 10/11/2026 con
  la CPU a 4x: el desenfoque de la cápsula, el sidebar y las barras pegadas
  bajaba el scroll de ~50 a ~20 fotogramas por segundo (Panel, Pacientes,
  Tareas). Sin él, el vidrio rinde igual que el diseño anterior. Lo que flota
  sobre contenido va con relleno opaco o casi (la cápsula, opaca del todo: con
  un 4 % de transparencia se leía el texto de debajo).
- **La franja sobre la cápsula es un elemento propio** (`data-slot="topbar-veil"`
  en `topbar.tsx`): un velo del color del fondo que se desvanece hacia abajo,
  sin borde duro (un color plano que acababa de golpe se leía como un corte).
- **Nada se anima redibujando.** Los pulsos de las líneas del bloque «Hoy»
  animaban `stroke-dashoffset` y costaban ~11 % de CPU en reposo (40 % a 4x)
  sólo por estar en pantalla; ahora son una banda que se mueve con `transform`
  detrás de una máscara con la forma de las líneas (0,5 %). Una animación nueva
  que no sea `transform`/`opacity` hay que medirla (`document.getAnimations()`
  + `Performance.getMetrics` con y sin ella).
- **Los botones necesitan su `:hover` en el bloque de vidrio**: esas reglas van
  fuera de capa y pisan los `hover:` de Tailwind de cada variante.

## Barras de desplazamiento (17/11/2026)

En `globals.css` («Scrollbars»): la de la página, siempre visible pero fina,
en el verde de la marca y sin carril; las de dentro (modales, columnas,
listas) invisibles hasta pasar el ratón o tener el foco, más finas y
apartadas 18 px de las esquinas redondeadas. Sobre fondo oscuro, la clase
`scrollbar-on-dark`. ⚠️ **No poner `scrollbar-width`/`scrollbar-color` en un
elemento**: en Chrome anulan los `::-webkit-scrollbar` y vuelve la barra gris
del sistema; los estándar sólo van para Firefox, dentro de
`@supports not selector(::-webkit-scrollbar)`. Para ocultar una, `.scrollbar-none`.

## Móvil (10/11/2026)

- **Barra de pestañas abajo** (`components/dashboard/mobile-tab-bar.tsx`,
  montada en `topbar.tsx`, `lg:hidden`): Inicio · Agenda · WhatsApp (o Mensajes
  sin el módulo) · Tareas · Más (abre el cajón del menú). Futura en su propia
  organización ve Clínicas · Uso · Asistente · Mensajes · Más. No se pinta para
  el profesional `AGENDA_ONLY`. El `<main>` reserva su alto
  (`pb-[calc(104px+env(safe-area-inset-bottom))]`), y lo que va fijo abajo
  (barra de «cambios sin guardar», avisos del chat, barras `sticky bottom-0`)
  sube por encima en móvil. Un elemento fijo abajo nuevo tiene que hacer lo
  mismo o queda tapado.
- **Tablas en móvil = tarjetas con CSS, sin duplicar la lista** (Agenda →
  Pacientes): `max-md:block` en tabla y cuerpo, cada `TR` en rejilla y las
  columnas secundarias `max-md:hidden`. Duplicar el listado para móvil
  doblaría el HTML de cientos de filas.
- `PageHeader` en móvil: título más bajo, descripción en dos líneas y las
  acciones en una fila que se desliza. Las pestañas que se deslizan se
  difuminan al final sólo si hay scroll (línea de tiempo de scroll en CSS).
- La tira de datos de la ficha no deja celdas grises vacías en móvil
  (`fullWidthOnMobile`, con test).
- La barra de pestañas lleva **Pacientes** (`/dashboard/agenda/pacientes`) en
  lugar de Tareas; Agenda no se enciende dentro de Pacientes (`except`).
- **Chat de WhatsApp en móvil = pantalla completa** (`max-lg:fixed inset-0
  z-50` en `whatsapp/[conversationId]/page.tsx`): sólo se desplazan los
  mensajes, abre en el último, la caja de escribir va fija (una línea, 16 px
  para que iOS no amplíe, envío redondo) y la columna del contacto se abre con
  el botón «i» como hoja (`chat-info.tsx`, hablan por un evento de ventana).
  Urgente y Eliminar pasan a esa hoja; en la cabecera, Atender y Cerrar.
- ⚠️ **`.enter-page` va con `backwards`, no `both`**: con `both` la animación
  seguía aplicada y `<main>` quedaba como capa de apilamiento, así que nada de
  dentro podía ponerse por encima de la barra superior (el chat a pantalla
  completa quedaba debajo).
- **Gestionando una clínica**: el chip es de cristal con el ojo en ámbar
  (antes amarillo macizo sobre el verde) y en móvil ocupa el sitio del logo.
- **Mensajes (chat interno) en móvil**: con un canal abierto, el espacio de
  trabajo pasa a pantalla completa (`MessagesWorkspace`, según `mobilePane`).
- **Agenda en móvil**: barra de control compacta y «Nueva cita» como botón
  flotante. Va FUERA de la `Card`: la animación de entrada de la tarjeta usa
  `transform`, que hace de contenedor de un `fixed` y lo dejaba dentro.
- **Tablas genéricas en móvil**: clase `mobile-cards` en la `<table>` +
  `data-label` en cada celda (primera = quién, sin etiqueta; acciones, sin
  etiqueta). Lista de espera (cola, ofertas, histórico) y Uso por clínica.
- Campos dentro de una caja que ya marca el foco: `data-bare-input` (sin el
  anillo global de `:focus-visible`).

## Pestaña del navegador

`app/layout.tsx` usa `title.template` (`%s | Futura`) y cada página del panel
exporta su `metadata.title` («Finanzas | Futura»). La campana
(`notification-center.tsx`) antepone los avisos sin ver, «(3) Finanzas |
Futura» (tope «9+», igual que la campana), observando el `<head>` porque Next cambia el título al navegar. Una
página nueva del panel lleva su `metadata`. El favicon es `app/icon.tsx` (la F
en el verde de la marca).
