# Detalle y código (leer solo la regla que haga falta)

Fuentes: videos "How to unslop your UI" partes 1, 2 y 3 (@gkurttech), skill deslop-ui de gwevans/skills (MIT), video "Fable 5.2: 10 habits in UI design" (vitrulabs, s1 a s7) y aportes de Claude (x1 a x8).

## l1 Alinear exacto
- Web: un solo `padding` en la tarjeta o sección (`padding-inline: var(--space-4)`); los hijos sin `margin-left` propio. Filas con `display:grid; grid-template-columns: auto 1fr auto` para que ícono, texto y monto calcen en columnas.
- Íconos junto a texto: `align-items:center` y mismo `line-height`; el ícono no suma sangría extra.
- Android (Compose): `Modifier.padding(horizontal = 16.dp)` en el contenedor, no en cada `Text`; usar `Arrangement` y `Alignment.CenterVertically`.
- Windows (WinUI): `Padding` en el `Grid` padre y columnas `Auto,*,Auto`.
- Prueba: trazar una línea vertical en el borde izquierdo del título; todo lo demás debe tocarla.

## l8 Sin saltos
- Imágenes con `aspect-ratio` o `width`/`height` fijos; esqueleto del mismo alto.
- Seleccionado sin cambiar `font-weight`: usar color o fondo, o reservar el ancho con un pseudo-elemento en negrita oculto.
- Android: `Modifier.aspectRatio()`; placeholder de Coil del mismo tamaño.

## l11 Barra de scroll
`.lista{scrollbar-width:thin;scrollbar-color:var(--color-border) transparent}` y en WebKit `::-webkit-scrollbar{width:6px}`. Combinar con la micro-interacción 39.

## c3 Esqueleto
Un solo bloque con la forma final (avatar + 2 líneas, etc.). Mostrar el vacío solo cuando la carga terminó y vino sin datos. Usar `skeleton-shimmer` del kit.

## x1 Formatos de Perú
```js
const sol = new Intl.NumberFormat('es-PE',{style:'currency',currency:'PEN'}); // S/ 1,250.50
const fecha = new Intl.DateTimeFormat('es-PE',{day:'numeric',month:'short',year:'numeric'});
const hora = new Intl.DateTimeFormat('es-PE',{hour:'numeric',minute:'2-digit',hour12:true});
```
Montos con números tabulares (micro-interacción 04). Android: `NumberFormat.getCurrencyInstance(Locale("es","PE"))`.

## x2 Montos en tabla
- Web: fila con `display:grid; grid-template-columns:minmax(0,1fr) auto; gap:var(--space-3); align-items:baseline`. Monto con `white-space:nowrap; text-align:right; font-variant-numeric:tabular-nums` y el mismo `min-width` en todas las filas (o `display:table`/`subgrid` en listas largas). El nombre largo baja a 2 líneas; el monto nunca.
- Android: `Row` con `Text(nombre, Modifier.weight(1f))` y `Text(monto, maxLines = 1, softWrap = false, textAlign = TextAlign.End, style = tabularNums)`.
- Windows: `Grid` con columnas `*,Auto` y `TextWrapping="NoWrap"` en el monto.
- Probar con: "Kit de embrague completo para Hyundai Accent 2018", S/ 1,280.00 y S/ 45.00 en la misma lista: los dos montos deben quedar al mismo borde derecho.

## x3 Teclado
- Web: `inputmode="decimal"` para precios, `inputmode="numeric"` para cantidades, `type="tel"` para celular, `type="email"` para correo; `enterkeyhint="next"`/`"done"`.
- Android: `KeyboardOptions(keyboardType = KeyboardType.Decimal)` y `imePadding()` para que el teclado no tape el botón.

## x4 Zona segura
- Web/PWA: `viewport-fit=cover` + `padding-bottom: env(safe-area-inset-bottom)` en la barra inferior.
- Android: `WindowInsets.systemBars`/`navigationBarsPadding()` (edge-to-edge es obligatorio desde Android 15).
- Windows: respetar la barra de tareas y la barra de título con `ExtendsContentIntoTitleBar`.

## x6 Modo oscuro
Fondo `#121417` aprox., superficies elevadas un poco más claras, texto `#e8eaed`, colores de marca menos saturados. Sin `box-shadow` negro: la elevación la da el tono.

## x7 Párrafos en web
`p{max-width:68ch}` en textos largos (blog, landing). Listas, tablas y formularios sí usan todo el ancho (l10).

## x5 Botón abajo
Web: barra `position:sticky; bottom:0` con `padding-bottom:env(safe-area-inset-bottom)`. Android: `Scaffold(bottomBar=…)` + `imePadding()`. En escritorio el botón vuelve a su lugar normal.

## p2 Logos
Usar el logo oficial de cada marca según su guía (descargado al proyecto, nunca desde un CDN ajeno), con su nombre como texto alternativo.

## t11 Botones parejos y sin cortes
- Web: `.btn{display:inline-flex;align-items:center;justify-content:center;white-space:nowrap;hyphens:none;overflow-wrap:normal}`; en grupo, `display:grid;grid-auto-flow:column;grid-auto-columns:1fr`. Si el texto no entra, se acorta ("Guardar" en vez de "Guardar los cambios"), nunca se parte.
- Android: `Button(Modifier.weight(1f))` en un `Row` y `Text(maxLines = 1, softWrap = false, textAlign = TextAlign.Center)`.
- Windows: `HorizontalContentAlignment="Center"`, `VerticalContentAlignment="Center"` y columnas `*` iguales.
- Prueba en 360 px y con la letra del sistema al 130 %.

## a10 y a13 Botones que resaltan e íconos a color
Íconos en color con el set y tipo de la skill iconos. Botón y fondo con tonos distintos de la paleta (por ejemplo fondo `--bg`, botón `--color-primary`, o un degradado en uno de los dos) para que el botón resalte como en relieve; revisar contraste AA.

## a11 Fotos reales
Imagen del producto con `aspect-ratio` fijo; sin foto, cuadro `--surface` con ícono de cámara del mismo tamaño (l8).

## l12 Mismo ancho
Un solo contenedor de página (`max-width` y `padding-inline` comunes) para todas las pestañas; `scrollbar-gutter:stable` para que la barra de scroll no mueva el ancho.

## c1 Resaltar fila
Web/Windows: `.fila:hover{background:var(--surface-2)}` y `:focus-visible`. Android: `Modifier.clickable` con efecto de toque (ripple).

## s1 a s7 Señales de IA
Cuenta las señales en la pantalla o página terminada (t1, t4 y s1 a s7). Con 3 o más, se rehace antes de mostrarla.
- s1 Páginas cortas: antes de entregar, lee cada sección y pregunta qué dice que otra no diga; si nada, se junta o se quita.
- s2 Títulos medidos: `letter-spacing:normal` (nunca negativo); tamaño grande solo en la portada, en las demás secciones `clamp(1.5rem,3vw,2rem)`. Android: `letterSpacing = 0.sp`. Windows: `CharacterSpacing="0"`.
- s3 Fondo propio: `--bg` sale de la paleta de la app (skill de colores o 08-PALETAS); revisa que no quede en #F7F3EC, #F3F1EA, #F4F0EA, #FBF8F4 o tonos hueso parecidos. Nunca un hex suelto: siempre el rol de la paleta.
- s4 Varios acomodos: en una página de 4 o más secciones usa al menos 3 acomodos distintos (columnas, foto grande, lista, tarjetas).
- s5 Franja oscura: `background:var(--color-primary-900)` solo en la sección que marca algo distinto (oferta, cierre); máximo una por página. Usa el rol de superficie invertida de la paleta y revísala en modo claro y oscuro.
- s6 Sin asteriscos: la condición va junto a la cifra en el mismo renglón; nada de `*`, `<sup>` ni letra chica al pie; si hace falta más, va en el emergente (i) de t8.
- s7 Espacios con ritmo: entre secciones `padding-block:clamp(4rem,10vw,8rem)` antes de lo importante y `clamp(1.5rem,4vw,3rem)` entre partes del mismo tema.

## Notas
- t4 choca con la plantilla de login F7 Tipografía del kit (usa MAYÚSCULAS): pasarla a tipo oración al tocarla.
- a8 no quita indicadores de ventas: con ellos se decide.
- Descartadas por F el 27 dic 2026 (no aplicar): bordes izquierdos de color, sin brillos ni degradados, emoji no son íconos, filtros en la dirección web, gráficos rectos con marcas cuadradas. Los íconos siguen la skill iconos.
