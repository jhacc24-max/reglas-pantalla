# Detalle y código (leer solo la regla que haga falta)

Fuentes: videos "How to unslop your UI" partes 1, 2 y 3 (@gkurttech), skill deslop-ui de gwevans/skills (MIT) y aportes de Claude (x1 a x8).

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

## x6 Modo oscuro con alma
- Fondo: casi negro mezclado con el color base, nunca `#000`. Web: `--bg:color-mix(in oklch, var(--color-primary) 6%, #0e0f11)`. Android: `lerp(Color(0xFF0E0F11), primary, 0.06f)`. Windows: recurso `ThemeDictionaries` con el mismo valor.
- Elevar con tono, no con sombra: cada nivel un 4-6 % más claro (`--surface-1`, `--surface-2`); sin `box-shadow` negro. Android: `surfaceColorAtElevation`. Windows: `LayerFillColorDefaultBrush`.
- Texto `#e6e8e6` aprox. (nunca `#fff`); secundario al 70 %.
- Acentos: bajar la saturación un 15-25 % solo en oscuro (`oklch(from var(--color-primary) l calc(c*.8) h)`); en claro quedan igual.
- Letra un peso menos: `:root[data-theme=dark]{--peso-texto:400;--peso-titulo:600}` (en claro 500 y 700). Android: `FontWeight` desde el tema según `isSystemInDarkTheme()`. Windows: `FontWeight` en el diccionario Dark.
- Borde de luz: `box-shadow:inset 0 1px 0 rgb(255 255 255/.08)` en tarjetas, en lugar de `border` gris. Android: `Modifier.drawBehind` con una línea de 1 dp blanca al 8 % arriba. Windows: `BorderThickness="0,1,0,0"` con `#14FFFFFF`.
- Barra lateral apagada que despierta: `.barra{filter:brightness(.8);transition:filter var(--v-base,300ms)} .barra:hover,.barra:focus-within{filter:none}`. Windows (WinUI): `PointerEntered`/`PointerExited` cambian la `Opacity` del fondo con `Storyboard`. Android: tono apagado y al tocar o abrir el panel (`DrawerState.isOpen`) vuelve al brillo normal con `animateColorAsState`.
- La foto pone el color (solo pantallas de detalle con foto grande): sacar el color promedio de la foto (canvas 1×1 o `node-vibrant`) y usarlo al 12-18 % en un `radial-gradient` arriba del fondo. Android: `Palette.from(bitmap).generate().darkMutedSwatch`. Windows: `ColorThief`/promedio con `BitmapDecoder`. En listas no.

## x8 Errores que dicen qué pasó
Mensaje junto al campo o al bloque que falló, con causa y salida: "Tu tarjeta venció en noviembre. Paga con otra o con Yape." + botón "Cambiar tarjeta". Nunca "Algo salió mal" ni el código del servidor. Web: `aria-describedby` al campo. Android: `supportingText` en `TextField` con `isError`. Windows: `InfoBar` cerca del bloque. Estados a diseñar: cargando, vacía, error y sin conexión.

## x7 Párrafos en web
`p{max-width:68ch}` en textos largos (blog, landing). Listas, tablas y formularios sí usan todo el ancho (l10).

## x5 Botón abajo
Web: barra `position:sticky; bottom:0` con `padding-bottom:env(safe-area-inset-bottom)`. Android: `Scaffold(bottomBar=…)` + `imePadding()`. En escritorio el botón vuelve a su lugar normal.

## p1 Un solo estilo y el principal resaltado
Un componente por cosa (un `Boton` con variantes), nunca estilos sueltos por pantalla. En cada grupo de botones, el más representativo va relleno (`.btn-principal`) y los demás en contorno (`.btn-contorno`), con el mismo orden en toda la app. Android: `Button` + `OutlinedButton`. Windows: `AccentButtonStyle` + botón normal.

## p2 Logos
Usar el logo oficial de cada marca según su guía (descargado al proyecto, nunca desde un CDN ajeno), con su nombre como texto alternativo.

## t11 Botones parejos y sin cortes
- Web: `.btn{display:inline-flex;align-items:center;justify-content:center;white-space:nowrap;hyphens:none;overflow-wrap:normal}`; en grupo, `display:grid;grid-auto-flow:column;grid-auto-columns:1fr`. Si el texto no entra, se acorta ("Guardar" en vez de "Guardar los cambios"), nunca se parte.
- Android: `Button(Modifier.weight(1f))` en un `Row` y `Text(maxLines = 1, softWrap = false, textAlign = TextAlign.Center)`.
- Windows: `HorizontalContentAlignment="Center"`, `VerticalContentAlignment="Center"` y columnas `*` iguales.
- Prueba en 360 px y con la letra del sistema al 130 %.

## t4 Números solo para pasos reales
`<ol>` con número solo si el orden importa (pedir, pagar, recibir); ventajas y características en `<ul>` sin número ni 01/02/03.

## t7 Palabras del cliente
Un diccionario de estados por app (`estados.js`, `strings.xml`, `.resw`) que traduce el valor técnico a palabras: `ERR_PWR_0 → "Desenchufado"`, `0.08 → "Quedan 5 min"`. La pantalla nunca muestra el valor crudo.

## t12 Botones sin flecha
Nada de `→` ni íconos de flecha dentro de botones. Enlace que sale a otro sitio: texto + `↗` (`target="_blank" rel="noopener"`). Las filas tocables (c1) sí llevan su chevron. Android/Windows: sin `trailingIcon` de flecha en `Button`.

## a10 y a13 Botones que resaltan e íconos a color
Íconos en color con el set y tipo de la skill iconos. Botón y fondo con tonos distintos de la paleta (por ejemplo fondo `--bg`, botón `--color-primary`, o un degradado en uno de los dos) para que el botón resalte como en relieve; revisar contraste AA.

## a11 Fotos reales
Imagen del producto con `aspect-ratio` fijo; sin foto, cuadro `--surface` con ícono de cámara del mismo tamaño (l8).

## l12 Mismo ancho
Un solo contenedor de página (`max-width` y `padding-inline` comunes) para todas las pestañas; `scrollbar-gutter:stable` para que la barra de scroll no mueva el ancho.

## c1 Resaltar fila
Web/Windows: `.fila:hover{background:var(--surface-2)}` y `:focus-visible`. Android: `Modifier.clickable` con efecto de toque (ripple).

## s1 a s10 Señales de IA
Cuenta las señales en la pantalla o página terminada (t1, t4 y s1 a s10). Con 3 o más, se rehace antes de mostrarla.
- s1 Páginas cortas: antes de entregar, lee cada sección y pregunta qué dice que otra no diga; si nada, se junta o se quita.
- s2 Títulos medidos: `letter-spacing:normal` (nunca negativo); tamaño grande solo en la portada, en las demás secciones `clamp(1.5rem,3vw,2rem)`. En ningún texto se usa `font-stretch` angosto, `letter-spacing` negativo ni `transform:scaleX` para que algo entre: se acorta o pasa a otra línea (Android: sin `letterSpacing` negativo; Windows: sin `CharacterSpacing` negativo).
- s3 Fondo propio: `--bg` sale de la paleta de la app (skill de colores o 08-PALETAS); revisa que no quede en #F7F3EC, #F3F1EA, #F4F0EA, #FBF8F4 o tonos hueso parecidos.
- s4 Varios acomodos: en una página de 4 o más secciones usa al menos 3 acomodos distintos (columnas, foto grande, lista, tarjetas).
- s5 Franja oscura: `background:var(--color-primary-900)` solo en la sección que marca algo distinto (oferta, cierre); máximo una por página.
- s6 Sin asteriscos: la condición va junto a la cifra en el mismo renglón; nada de `*` ni letra chica al pie.
- s7 Espacios con ritmo: entre secciones `padding-block:clamp(4rem,10vw,8rem)` antes de lo importante y `clamp(1.5rem,4vw,3rem)` entre partes del mismo tema.
- s8 Sin fondo de cuadrícula: nada de `background-image:linear-gradient(... 1px, transparent 1px)` ni `radial-gradient` de puntos como adorno; el fondo es `--bg` de la paleta o una foto real.
- s9 No todo entra desvaneciéndose: sin animaciones de entrada al abrir cada pantalla ni al volver a ella. Movimiento de entrada solo en la portada (primera visita) y en lo que llega nuevo (`micro-interacciones` 22 con `data-mi="stagger"` solo ahí). Android: `AnimatedVisibility` solo para ítems nuevos. Windows: `EntranceThemeTransition` solo en la primera carga.
- s10 Letra e íconos propios: revisar que no queden `font-family:Inter` ni íconos de Lucide/Material en gris por defecto; la fuente sale de la marca (fuentes-exactas) y los íconos de la skill iconos, a color.

## Notas
- t4 choca con la plantilla de login F7 Tipografía del kit (usa MAYÚSCULAS): pasarla a tipo oración al tocarla.
- a8 no quita indicadores de ventas: con ellos se decide.
- Descartadas por F el 27 dic 2026 (no aplicar): bordes izquierdos de color, sin brillos ni degradados, emoji no son íconos, filtros en la dirección web, gráficos rectos con marcas cuadradas. Los íconos siguen la skill iconos.
- Descartada por F el 29 dic 2026: fotos más apagadas en modo oscuro.

## l6 Una tarjeta manda
- Web: `.panel{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}` y `.principal{grid-column:1/-1;display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:6px 12px}`; la cifra con `margin-left:auto;text-align:right;white-space:nowrap;font-size:36px` (las otras, 20 px). Si el monto es largo, baja sola y sigue a la derecha.
- Android: `FlowRow(horizontalArrangement = Arrangement.SpaceBetween)` en la principal con `Text(monto, textAlign = TextAlign.End, softWrap = false)`; debajo, `Row` con dos `Card(Modifier.weight(1f))`.
- Windows: `Grid` de 2 columnas `*,*`; la principal con `Grid.ColumnSpan="2"` y dentro columnas `*,Auto` con el monto en `HorizontalAlignment="Right"`.
- Prueba en 360 px con S/ 1,250,000.00: el nombre y la cifra no se tocan.

## l9 Cabecera de trabajo en una fila
- Web: `.cab{display:flex;justify-content:space-between;align-items:center;gap:8px}`; título con `display:flex;align-items:center;gap:6px` e ícono de 24 px con `aria-hidden="true"`.
- Android: `TopAppBar(title = { Row { Image(ícono, null, Modifier.size(24.dp)); Text(título) } }, actions = { Button(...) })`, sin `LargeTopAppBar`.
- Windows: `Grid` `Auto,*,Auto`: ícono, título, botón.
- El ícono es el mismo que tiene esa opción en el menú, a color y sin placa.

## c4 El resumen antes de la lista
- Web: fila de resumen + `<ul data-mi="recoger" data-mi-ver="3">` (micro-interacciones 46). El total sale de la base con el mismo filtro de la lista, no de sumar las 3 filas visibles.
- Android y Windows: código en `nativo.md` de micro-interacciones, 46.
