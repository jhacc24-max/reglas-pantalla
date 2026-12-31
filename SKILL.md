---
name: "reglas-pantalla"
description: "Úsala siempre, sin que te lo pidan, al crear o cambiar una app, web, landing, PWA, app Android o Windows, pantalla, lista, formulario o menú: 63 reglas fijas para que todas las apps salgan parejas."
---

# Reglas de pantalla (63, todas fijas)

Responde en español. Aplica estas reglas mientras diseñas o programas, sin avisar ni preguntar. Si vas a cambiar código y en tu contexto no aparece "Reglas generales (todos los proyectos)", carga también la skill reglas-generales. Si una no queda clara y existe el repo público jhacc24-max/reglas-pantalla, lee solo su parte en `referencias/detalle.md` (código web, Android y Windows); si no existe, aplica la regla tal como está escrita. Lo ya decidido en el proyecto (`docs-base/`, CLAUDE.md) manda; si choca con una regla, dilo en una línea.

Descartadas por el usuario (no aplicar): bordes izquierdos de color prohibidos, sin brillos ni degradados, emoji no son íconos, pestañas y filtros en la dirección, gráficos rectos con marcas cuadradas, fotos más apagadas en modo oscuro.

## Textos
- t1 Solo el texto que hace falta para actuar; nada que explique lo obvio.
- t2 Textos llanos: sin eslóganes, "no X sino Y" ni "¡Vamos!", ni palabras de IA ("sin esfuerzo", "desbloquea", "potencia", "revoluciona", "de vanguardia", "al siguiente nivel").
- t3 Botón = verbo + cosa ("Cerrar caja"), nunca "OK", "Enviar", "Confirmar".
- t4 Sin etiquetas encima del título, sin MAYÚSCULAS, sin 01/02/03. Números 1, 2, 3 solo para pasos reales en orden ("Eliges fecha, empacas, llevamos"); las ventajas van sin número.
- t5 Sin ¶ § ni "a · b", "a | b": separar con el diseño.
- t6 No inventar números ni métricas: datos reales o la app real.
- t7 Una palabra por cosa en toda la app; nada de jerga del código. Estados en palabras de la vida real ("Desenchufado", "Quedan 5 min", "Lo detiene una silla"), nunca códigos ni números crudos.
- t8 Ayuda secundaria en un emergente (i), no en párrafos.
- t9 Cada dato una sola vez por pantalla.
- t10 Un campo, una etiqueta; texto debajo solo para el error.
- t11 El texto de un botón nunca se corta a mitad de palabra: primero se acorta (una palabra si hace falta), y los botones de un mismo grupo van del mismo ancho y alto, con el texto centrado horizontal y verticalmente.
- t12 Botones sin flecha: nada de "Pedir cotización →". La flecha ↗ solo en un enlace que lleva a otro sitio. Las filas tocables sí llevan su flecha (c1).

## Menos adorno
- a2 Pocos bordes, nunca uno dentro de otro.
- a3 Insignia solo para la excepción ("Retrasado", "Sin stock").
- a4 Jerarquía con tamaño y peso; color solo si significa algo (promos e íconos aparte).
- a6 Punto que late solo si algo pasa en vivo de verdad.
- a8 Quitar saludos, contadores y tarjetas con los que no se puede actuar (los indicadores de ventas se quedan).
- a9 Sección que no aplica se oculta; vacía = qué se gana + botón si se puede llenar.
- a10 Fondo y botones nunca del mismo color: siempre dos colores con contraste (o un degradado en uno de los dos), para que los botones resalten como en relieve.
- a11 Fotos reales de productos, locales y personas; sin foto, un cuadro neutro del mismo tamaño, nunca un dibujo inventado.
- a12 Botones de IA sin ícono de chispas ✦: dicen lo que hacen ("Resumir").
- a13 Íconos siempre a color.

## Alineación y orden
- l1 Todo arranca en el mismo borde: texto, íconos, cuadros y botones. Margen interior en el contenedor, no en cada hijo.
- l2 Una sola alineación por bloque.
- l3 Controles hermanos del mismo alto y tamaño.
- l4 Lo relacionado junto; más aire entre grupos.
- l5 Cada control junto a lo que cambia.
- l6 Un protagonista y un solo botón principal relleno por vista. En paneles, nunca 3 o 4 tarjetas iguales: la principal a todo el ancho, con su nombre a la izquierda y la cifra al doble a la derecha (si no entra en la fila, baja y sigue a la derecha); las otras, debajo y más chicas.
- l7 3 o 4 tamaños de letra por pantalla, del token de escala.
- l8 Sin saltos: reservar espacio de imagen, carga, hover y selección; no engrosar la letra al seleccionar.
- l9 Lo principal se ve sin bajar en laptop de 14" y se prueba en 360 px. Pantallas de trabajo: cabecera de una fila, con el ícono de la opción a la izquierda del título (el mismo del menú, a color y sin placa) y su botón a la derecha, sin imagen ni descripción; la lista empieza ahí mismo. Portadas, catálogos y landing conservan su imagen grande.
- l10 Usar el ancho antes de cortar con "…".
- l11 Barra de scroll fina u oculta en listas internas (web y Windows).
- l12 Todas las páginas del mismo ancho y con el mismo borde al cambiar de pestaña o sección.

## Comportamiento
- c1 La fila entera se toca, con flecha visible sin hover; se resalta al pasar el mouse (web y Windows) y al tocarla (celular).
- c2 Nunca un modal sobre otro.
- c3 Un solo esqueleto con la forma final; nada de "vacío" mientras carga.
- c4 Listas largas: primero una fila con cantidad y total ("12 ventas, S/ 3,192.50"), después 3 filas y un botón con el número que falta ("Mostrar 9 más"; micro-interacciones 46).

## Consistencia y proceso
- p1 Mismo componente para lo mismo; el cambio va a todas las pantallas hermanas. En cada grupo de botones, el más representativo va resaltado (relleno) y los demás en contorno, igual en toda la app.
- p2 Logos de marcas y medios de pago (Yape, Plin, Visa) en vez del nombre, con el logo oficial.
- p3 Letra monoespaciada solo para códigos e ID, con un fondo suave detrás.
- p5 Antes de un flujo nuevo, mirar cómo lo resuelven apps buenas.
- p6 Rediseño grande: 3 opciones y esperar la elección.
- p7 Antes de mostrar: criticar y borrar más.
- p8 Lo que se quita de la pantalla se quita del código.

## Perú y celular
- x1 S/ 1,250.50, "27 dic 2026", "3:30 p. m." (Intl es-PE), de una sola forma en toda la app: nada de "05/01/27", "viernes" o "S/ 1.4k".
- x2 Probar con nombres largos, montos de 7 cifras, 0 y 1 elemento. Montos en soles en una sola línea, a la derecha y alineados como tabla en todas las filas (cifras tabulares).
- x3 Teclado numérico para precios y cantidades; el teclado no tapa el botón.
- x4 Nada bajo la barra de gestos, el notch o la barra de tareas.
- x5 En el celular, la acción principal abajo y fija en formularios largos y carritos, con el total a la vista.
- x6 Modo oscuro con alma (no solo invertir colores):
  - Fondo casi negro con un toque del color base de la app, nunca #000.
  - Lo que está encima (tarjetas, ventanas) un tono más claro para elevar; sin sombras negras.
  - Texto gris muy claro, nunca blanco puro.
  - Colores de acento con menos saturación que en modo claro.
  - Letra un peso más delgada que en claro (700→600, 500→400).
  - Borde de luz de 1 px arriba de cada tarjeta (`inset 0 1px 0 rgb(255 255 255/.08)`) en lugar de borde gris.
  - Barra lateral un tono más apagada que el contenido; vuelve a su brillo al pasar el mouse (web y Windows: hover y foco) o al tocarla (Android: mientras se usa).
  - En pantallas de detalle con foto grande, el fondo toma un tinte suave del color de la foto (no en listas).
- x7 Web: párrafos largos de 60 a 75 letras por línea.
- x8 Diseñar cargando, vacía, error y sin conexión. El error dice la causa y cómo arreglarlo, junto al campo ("Tu tarjeta venció en noviembre"), nunca "Algo salió mal".

## Señales de IA (que no parezca hecho por Fable)
- s1 Páginas cortas: cada sección se gana su lugar; si dos dicen lo mismo, se juntan o se quita una.
- s2 Títulos medidos: grandes solo en la portada, con espaciado normal de letras, nunca apretadas. Para que algo entre, no se angosta la letra ni se junta el espaciado (en ningún texto): se acorta o pasa a otra línea.
- s3 Fondo propio: el fondo sale de la paleta de cada app, no el blanco hueso de siempre (#F7F3EC, #F3F1EA, #F4F0EA, #FBF8F4 y parecidos).
- s4 Varios acomodos: no repetir en cada sección título a la izquierda y texto gris a la derecha; alternar con columnas, foto grande o lista.
- s5 Franja oscura solo con motivo: una sección oscura en página clara solo si marca algo distinto, como la oferta o el cierre.
- s6 Sin asteriscos: la condición va en la misma línea de la cifra ("100 noches de prueba en casa"), no en letra chica abajo.
- s7 Espacios con ritmo: más aire antes de una sección importante y menos entre partes de un mismo tema, no la misma medida en todo.
- s8 Sin fondo de cuadrícula ni de puntos decorativos: el fondo es un color de la paleta (o una foto real).
- s9 No todo entra desvaneciéndose: al abrir una pantalla, el contenido ya está; la entrada con movimiento queda solo para la portada y para lo que llega nuevo (un pedido nuevo, un mensaje).
- s10 Letra e íconos propios: nunca dejar la letra y los íconos que trae la plantilla (Inter, Lucide grises); cada app con su fuente (fuentes-exactas) y sus íconos a color (iconos).

## Antes de entregar
Revisa la pantalla contra l1, x2, l8, t3, t11, a10 y a3, en 360 px: son las que más se escapan. Cuenta también las señales de IA (t1, t4 y s1 a s10): si la pantalla junta 3 o más, rehazla antes de mostrarla. Si una falla se repite en varias apps, propón sumarla aquí.