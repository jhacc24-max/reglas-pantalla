# Detalle y código (leer solo la regla que haga falta)

Fuentes: videos "How to unslop your UI" partes 1 y 2 (@gkurttech), skill deslop-ui de gwevans/skills (MIT) y aportes de Claude (x1 a x8).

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

## Notas
- t4 choca con la plantilla de login F7 Tipografía del kit (usa MAYÚSCULAS): pasarla a tipo oración al tocarla.
- a8 no quita indicadores de ventas: con ellos se decide.
- Descartadas por F el 27 dic 2026 (no aplicar): bordes izquierdos de color, sin brillos ni degradados, emoji no son íconos, filtros en la dirección web, gráficos rectos con marcas cuadradas. Los íconos siguen la skill iconos.
