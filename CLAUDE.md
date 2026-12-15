# Laboratorio Canvas · Narrativa I (UFV) — instrucciones de trabajo

Repositorio de **experimentación** para el Canvas de la asignatura Narrativa I. Piezas sueltas que se incrustan en Canvas mediante iframe.
Publicación: GitHub Pages → `https://innapufv.github.io/laboratorio-canvas/<carpeta>/`

**No confundir con `INNAPUFV/formacion-ia`** (Portal de Formación en IA, curso 44179). Nada de este repositorio se enlaza desde el portal ni al revés.

## Estructura
```
assets/          ufv.css (copia propia, independiente de formacion-ia) + contacto.jpg
  fonts/         Cooper Hewitt Heavy y Light (woff2, latin; licencia OFL en OFL-CooperHewitt.txt)
portada/         portada HTML del curso (página de inicio de Canvas)
plan-trabajo/    plan de trabajo interactivo de Narrativa Periodística I (27 sesiones)
profesor/        cabecera del profesor (Javier de la Rosa) con retrato animado y enlace a LinkedIn
cuadernos/       accesos a los cuadernos de Gemini Notebook (general y bibliografía)
ejercicios/      ejercicios y videolecciones (3 videolecciones + 5 ejercicios)
unidades/        unidades temáticas con los banners animados de cada unidad (media/: MP4 + JPG)
anuncio/         anuncios de la asignatura con su identidad de marca (una subcarpeta por anuncio)
comunicaciones/  comunicaciones con estilo UFV: anuncios, banners de tablero y correos
multimedia/      recursos didácticos interactivos (animaciones, reproductores…)
```

## Normas fijas
- **Estilo UFV** (guía en el proyecto «Avance en IA para el modelo formativo» → `claude/Guía de estilo web UFV.md`).
- **Siempre no indexable, TODOS los .html sin excepción**: `<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex">` (+ googlebot, bingbot). Comprobarlo antes de cada subida.
- Si cambia `assets/ufv.css`, actualizar `?v=AAAAMMDDHHMM` en el enlace de todas las páginas que la usan (caché de GitHub Pages: 10 min).
- Altura del iframe: medir la página a 820 px de ancho y redondear hacia arriba (+30 px). Dar el iframe con `?v=N` cuando haya que forzar la recarga.
- Commits en español; la usuaria trabaja en Windows (recargar con Ctrl+F5).

## Comunicaciones
**`comunicaciones/gemini-alumnos/` está duplicada en `INNAPUFV/formacion-ia`** (mismo contenido, publicado en las dos direcciones): cualquier cambio se aplica en ambos repositorios.

Cada comunicación en su subcarpeta:
- `index.html` → anuncio de Canvas por iframe (sin logo ni pie, `ufv.css`, `ENLACES`, no indexable).
- `tablero.html` (opcional) → banner compacto para el tablero: ocupa el 100 % del alto del iframe y cabe en 280 px de 320 a 1000 px de ancho.
- `correo.html` → correo para Outlook (tablas, estilos en línea, 600 px, logo en base64). No usa `ufv.css`.

| Carpeta | Pieza | iframe |
|---|---|---|
| `comunicaciones/gemini-alumnos/` | Licencias de Gemini y Gemini Notebook para alumnos (oct. 2026) | anuncio 1760 · tablero 280 |

## Multimedia
Piezas autónomas (no usan `ufv.css`; fuentes UFV desde Google Fonts).

| Carpeta | Pieza | iframe |
|---|---|---|
| `multimedia/principios-animacion/` | Los 12 principios de la animación con una pelota de baloncesto: reproductor en canvas JS (capítulos, fotograma a fotograma, 0,25×) + MP4 descargable | 600 |

## Portada del curso
`portada/index.html` → página de inicio del curso de Canvas **Narrativa Periodística I** (con la «I»). **No usa el estilo UFV**: sigue la identidad de marca de la asignatura (proyecto → `claude/Identidad visual de marca (guía unificada).md`): amarillo `#FDDA48`, negro `#0F1010`, gris carbón `#393836`; **Anton** (titulares) / **Cooper Hewitt Heavy** (rótulos y encabezados; sustituye a Garet desde el 25/10/2026) / **Open Sans** (texto). No usa `ufv.css`.
- Cooper Hewitt Heavy se carga desde `../assets/fonts/` con `@font-face` (reserva: Open Sans 800). Ya aplicada (25/10/2026).
- **Orden por necesidad del alumno, en cuatro secciones con rótulo numerado** (`h2.seccion`; las tarjetas son `h3`): 01 Empieza aquí (Plan de trabajo · Guía docente · ¿Quién es tu profesor?) · 02 Estudia (Unidades temáticas · Cuadernos) · 03 Practica (PlumIA · Ejercicios y videolecciones · Aprende jugando + banner ancho «Liga de la Actualidad») · 04 Resuelve tus dudas (ACN BOT · Tutoría con el profesor) + aviso de IA. **Todas las tarjetas comparten estructura**: cuadro amarillo con icono (o la foto del profesor) → título → subtítulo → acción. PlumIA lleva la P plumilla en el cuadro y su logotipo como título; ACN BOT, la estrella de Gemini. Las tarjetas carbón de IA (PlumIA, ACN BOT) van en la columna izquierda, alineadas con la banda negra de Cuadernos (Gemini Notebook): forman un eje oscuro a la izquierda.
- Logos de terceros siempre en una sola tinta (blanco sobre carbón o negro, negro sobre claro).
- Enlaces en el bloque `ENLACES` (todos en pestaña nueva, `noopener noreferrer`); vacío = «Próximamente».
- Logos (Gemini, estrella de Gemini, Gemini Notebook): SVG en una tinta, vectorizados de los originales e incrustados en el propio HTML como `<symbol>` al principio del `<body>`; toman el color del texto (`currentColor`). Ojo: **NotebookLM ahora se llama Gemini Notebook**.
- **PlumIA** (antes «Practica con IA»): desde el 15/11/2026 lleva el **logotipo PlumilIA** en su versión sobre carbón (proyecto → `claude/Identidad visual de marca (guía unificada).md`, sección 4; SVG en `claude/acn-marca/plumilia-logo-sobre-carbon.svg`): letras e «IA» en blanco, P de plumilla y trazo de rotulador en amarillo, con las letras a trazados (no depende de Anton) y `aria-label="Plumilla"`. Subtítulo «Tu copiloto de redacción». Enlace en `ENLACES.plumia`.
- **Liga de la Actualidad** (04/12/2026): banner blanco a todo el ancho bajo la fila de Practica (`.bloque.liga`): cuadro amarillo con trofeo, titular, «La clasificación de los tests de Wooclap, jornada a jornada», minipodio 2-1-3 con los colores del dashboard (carbón, amarillo, blanco con filete; las barras suben una vez al cargar; sin animación con `prefers-reduced-motion`; se oculta ≤520 px) y «Ver la clasificación». Clave `ENLACES.liga`: el archivo `liga_para_canvas.html` de Archivos de Canvas (con nombres, solo matriculados; enlace directo `files/8911991/file_preview`, porque la sección Archivos está oculta al alumnado); cuando haya alias, la página de Canvas con el iframe de `liga-actualidad/`.
- Se usa como **página de inicio** de Canvas, donde la columna lateral derecha estrecha el contenido (≈600–700 px): las filas de tres y de dos tarjetas siguen en fila hasta 520 px. Altura medida (con el banner de la Liga): 1611–1817 px entre 540 y 1300 px de ancho (máximo a 540) → iframe 1850. Sin `scrolling="no"`, para que en el móvil (≈2560 px de alto) se pueda desplazar dentro.
- Foto del profesor: JPG cuadrado 240×240 incrustado en base64 en el HTML (busca «FOTO del profesor»), en el cuadro que en las demás tarjetas ocupa el icono amarillo. El bloque del profesor enlaza a la página de Canvas «Profesor y enfoque de la asignatura».

| Carpeta | Pieza | iframe |
|---|---|---|
| `portada/` | Portada del curso Narrativa Periodística I | 1850 |

## Plan de trabajo
`plan-trabajo/index.html` → plan de trabajo interactivo 2026–2027 (página de Canvas «Plan de trabajo interactivo»). Titular H1: «Plan de trabajo»; la asignatura va en la entradilla. Misma identidad de marca que la portada, ya con **Cooper Hewitt Heavy** desde `../assets/fonts/` (reserva Open Sans 800).
- Cada sesión es una pareja de tarjetas (`.pair`): presencial (`pres`, `pres eval` = práctica evaluable, `pres exam` = examen) y virtual (`virt`). La práctica evaluable lleva un recuadro interior de 3 px en **Rojo ACN `#FF5757`** (`--red`), para no confundirse con el recuadro negro exterior de «Esta semana», que se mueve cada semana. Se abren con el ratón o el foco; clic/Enter las fija; Escape las cierra.
- La pareja de la semana en curso se marca sola con «Esta semana» (según `data-fecha`).
- **Estructura de cada tarjeta** (`div.card`): un `button.toggle` invisible que cubre la tarjeta y la abre o fija (lleva `aria-expanded` y el `aria-label`), y por encima el contenido (`.front` / `.back`, `z-index:2`). Así un enlace puede ir dentro de `.back` sin estar dentro del botón.
- **Enlaces a tareas de Canvas** en la tarjeta virtual: al final de `.back`, `<a class="tarea" href="…/courses/70362/assignments/NNN" target="_blank" rel="noopener noreferrer">Texto · Unidad N <svg…></a>`; en `.front`, la etiqueta `<span class="tag">Tarea en Canvas</span>`; y en el `aria-label` del botón, «, con enlace a la tarea en Canvas». El enlace solo se ve y se puede pulsar con la tarjeta abierta (ratón: al pasar; móvil: primer toque abre, segundo toque en el botón amarillo navega; teclado: Tab abre y Tab de nuevo llega al enlace). Usar siempre la dirección base de la tarea (`/assignments/NNN`), no `/launch` ni `/taking/…`, que son de un intento concreto.
- Tareas enlazadas: sesión 4 → Evalúa tu conocimiento · Unidad 1 (579130); sesión 8 → Evalúa tu conocimiento · Unidad 2 (579116); sesión 11 → «Ver la videolección 0: La estructura de la noticia», botón «Ver videolección 0» (627763); sesión 12 → «Ver la videolección 1: La entradilla» y «Hacer el ejercicio 1: Cabeza de titulación», con dos botones en `<span class="tareas">`: «Videolección 1» (632391) y «Ejercicio 1» (579025). Para varias tareas en una tarjeta existe el estilo `<span class="tareas">` (botones en fila). Sesión 13 → «Ver la videolección 2: Cabeza de titulación» y «Ver la videocorrección del ejercicio 1» con dos botones en `<span class="tareas">`: «Videolección 2» (632392) y «Videocorrección E1» (632393; E1 = ejercicio 1) (la lectura del dosier de la Unidad 3 y su «Evalúa tu conocimiento» se quitaron el 28/11/2026). Sesión 14 → «Hacer el ejercicio 2: La entradilla», botón «Hacer ejercicio 2» (579027); sesión 15 → «Hacer el ejercicio 3: Jerarquización y ordenación lógica de la información», botón «Hacer ejercicio 3» (579024); sesión 16 → «Próximamente.» (hueco al adelantar los ejercicios una sesión, 29/11/2026; pendiente de contenido).
- En móvil (≤540 px) las tarjetas pasan a una columna, así que la página es más alta que el iframe: el iframe va **sin** `scrolling="no"` para que en móvil se pueda desplazar dentro.

| Carpeta | Pieza | iframe |
|---|---|---|
| `plan-trabajo/` | Plan de trabajo interactivo de Narrativa Periodística I | 5190 |

## Anuncios de la asignatura
`anuncio/<sesion-NN-tema>/index.html` → anuncios de Narrativa Periodística I para Canvas, con la **identidad de marca de la asignatura** (no el estilo UFV de `comunicaciones/`). Guía: proyecto → `claude/Identidad visual (anuncios y PlumIA).md` y `claude/Identidad visual de marca (guía unificada).md`.
- **Referencia / plantilla:** `anuncio/sesion-07-mesa-redonda/`. Para un anuncio nuevo, copiar esa carpeta y cambiar contenidos, número de sesión (etiqueta, `content:"07"` del número tenue y pie), fechas, lugar y enlaces. Los anteriores no se tocan (sus iframes deben seguir igual).
- Estructura: cabecera (asignatura / curso + «Anuncio · Sesión NN») → bloque amarillo (entradilla, titular Anton, subtítulo; número tenue en Anton) → **franja de datos en negro puro** (cuándo / dónde) → «¿Qué vamos a hacer?» → actividad práctica con **banda de símbolo en negro puro** → dos tarjetas (clara y **negro puro**) → aviso → pie con lema («Mira · Identifica · Contrasta · Redacta»).
- **Negro puro `#0F1010` en los anuncios** (franja de datos, banda, tarjeta oscura); el carbón `#393836` es para interfaces (portada, PlumIA). No mezclarlos como fondos contiguos.
- Fuentes: Anton y Open Sans de Google Fonts; Cooper Hewitt Heavy y Light desde `../../assets/fonts/`.
- Enlaces a tareas de Canvas en pestaña nueva (`target="_blank" rel="noopener noreferrer"`). Iframe sin `scrolling="no"` (en el móvil la página es más alta).

| Carpeta | Pieza | iframe |
|---|---|---|
| `anuncio/sesion-07-mesa-redonda/` | Sesión 7 · Mesa redonda «La IA y la protección de la persona desde una mirada basada en virtudes» (23/10/2026) | 1440 |
| `anuncio/nuevo-diseno/` | Nota informativa «Nuevo diseño, mismos contenidos» (26/10/2026). Miniatura animada de la portada: los mismos 10 accesos pasan del orden antiguo a las cuatro secciones (FLIP con Web Animations; se reproduce una vez al verse; botones Antes/Ahora; respeta `prefers-reduced-motion`) | 1520 |
| `anuncio/evalua-unidad-2/` | Recordatorio compacto: «Evalúa tu conocimiento» de la Unidad 2, plazo hasta el jueves 5/11/2026 a las 23:59, con cuenta atrás (hora de Madrid) y botón a la tarea 579116. Variante «recordatorio» de dos bloques (amarillo + negro puro): la actividad es el titular (Anton) con la unidad en etiqueta negra grande; «Aún estás a tiempo» encabeza el bloque del plazo; debajo, bloque de repaso (banda negra con logo de Gemini Notebook + botón secundario) al cuaderno de la Unidad 2 con cuestionarios y fichas | 750 |
| `anuncio/practica-redaccion-jueves/` | Recordatorio: práctica de redacción el jueves 26/11/2026, 8:30–10:30, en el espacio del proyecto transversal. Bloque amarillo («8:30» tenue) + franja negro puro (cuándo / dónde / «No lo olvides · Trae tu ordenador» en celda amarilla con filete negro de 4 px) + bloque del despertador: animación SVG/CSS de unos 3 s (Zzz, el minutero llega de las 8:00 a las 8:30 y el reloj suena con ondas en Rojo ACN) con «¡Cuidado con dormirse o llegar tarde!»; se reproduce una vez al verse, botón «Volver a sonar», respeta `prefers-reduced-motion` | 920 |
| `anuncio/liga-jornada-04/` | Liga de la Actualidad · Jornada 4 (11/12/2026), dos mensajes en uno: (1) amarillo «¡Resultados de la 4.ª jornada!» + negro puro con minipodio 2-1-3 (sube al verse), aciertos medios 6,5/10, próxima jornada 5/2 y botón «Ver la clasificación» (`ENLACES.liga` = archivo `liga_para_canvas.html` en Archivos de Canvas, solo matriculados; vacío = botón oculto; nunca Google Sites: el alumnado no tiene acceso); (2) aviso del profesor por la poca participación (15 de 34; la semana anterior, 33): animación SVG/CSS de unos 3,5 s (34 asientos amarillos, 19 se vacían mientras el contador baja de 34 a 15; la cara pasa de neutra a enfadada y roja, niega con la cabeza y echa vapor), botón «Volver a ver», respeta `prefers-reduced-motion`; y bloque de corrección «Consecuencias» con 4 cifras sacadas de las reglas de la Liga (0 puntos si no juegas · cuentan las 10 mejores de 12 · mínimo 8 jornadas · −1 a los 3 últimos) y cierre «19 alumnos han bajado puestos». Solo cifras agregadas, sin alias ni nombres | 2020 |
| `anuncio/liga-acceso/` | Banner de la Liga (15/12/2026): hubo problemas de acceso a la clasificación y ya se ve en Canvas. Amarillo con el mensaje + negro puro con podio 2-1-3 (sin nombres; sube al verse) y botón al archivo de Canvas (`files/8911991/file_preview`, el mismo de la portada). Llena el alto del iframe en ordenador y cabe entero en móvil | 500 |
| `anuncio/practica-1-resultados/` | Resultados de la 1.ª práctica evaluable (cabeza de titulación y entradilla, 13/12/2026): puntuación sobre 10 (titular 3 · subtítulo 2 · antetítulo 1 · entradilla 3 · valor humano 1; «Cómo leer vuestra nota»: la que cuenta es la de Calificaciones sobre 10; en el cuestionario sale «sobre 9» por un error de configuración, ya corregido en el calificador el 13/12/2026; bloque negro «Lo que os jugabais»: la práctica vale el 7 % de la nota final, 0,7 puntos; pesos 7·9·11·13 %; la entradilla da la nota media de la clase: 1,7 sobre 10, de las 33 entregas), 7 errores y 5 aciertos más comunes con barras de frecuencia aproximada sobre 33 entregas, respuesta de referencia, lista de comprobación y aviso en Rojo ACN por respuestas del valor humano hechas con IA. Estilos en línea (también se puede pegar tal cual en el editor HTML de Canvas). Solo datos agregados, sin nombres | 3540 |
| `anuncio/tareas-sesion-12/` | Tareas de la semana (sesión 12): videolección 1 La entradilla (632391) y ejercicio 1 Cabeza de titulación (579025), plazo hasta el jueves 3/12/2026 a las 23:59 con cuenta atrás (hora de Madrid). Variante «recordatorio» (amarillo con las dos tareas en etiquetas + negro puro con plazo y dos botones) y dos avisos: «Viernes 4 de diciembre · ¡Primera práctica evaluable!» (tarjeta blanca con recuadro de 3 px en Rojo ACN, como en el plan de trabajo) y «Los ejercicios de casa» (bloque de corrección: rojo suave, banda y etiqueta «Importante» en Rojo ACN): son para aprender y de autoevaluación, pero quien deje sin hacer 2 de todos los mandados podrá perder hasta 1 punto de la nota final | 840 |

## Profesor
`profesor/index.html` → cabecera apaisada y compacta para la página de Canvas «Profesor y enfoque de la asignatura». Identidad de marca de la asignatura.
- Un solo bloque amarillo en horizontal: a la izquierda, el retrato (foto de Javier de la Rosa, JPG 360×360 en base64) con la animación del antiguo GIF rehecha en CSS/SVG: dos arcos blancos que giran en sentidos opuestos, un aro que orbita y un «+» que gira. A la derecha, «Profesor de la asignatura», nombre en Anton en una línea, el lema «Para buscar la verdad es necesario creer en ella» con tres triángulos que se encienden en secuencia, y el botón de LinkedIn en negro puro (logo en una tinta, pestaña nueva). Respeta `prefers-reduced-motion`.
- En móvil (≤600 px) el retrato pasa arriba.
- **Sin año académico** en la cabecera (solo «Narrativa Periodística I»), para que sirva todos los cursos sin cambios.

| Carpeta | Pieza | iframe |
|---|---|---|
| `profesor/` | Cabecera del profesor con retrato animado y enlace a LinkedIn | 410 |

## Cuadernos
`cuadernos/index.html` → página compacta para la página de Canvas «Cuaderno general de la asignatura y bibliografía» (a la que enlaza la tarjeta Cuadernos de la portada). Sustituye a las dos imágenes con «NotebookLM».
- Texto mínimo y sin repetir «cuaderno» (Notebook ya lo dice): etiqueta «Estudia», titular «Gemini Notebook» + «Pregunta a la IA y repasa con las fuentes de la asignatura», y dos tarjetas carbón con filete amarillo: cuadro amarillo con el logo de Gemini Notebook, título en Anton («General» / «Bibliografía»), una línea («Guía docente y FAQ» / «Fuentes y lecturas de referencia»; la primera cambiada el 29/11/2026) y «Abrir ↗»; número tenue 01/02. Sin año académico.
- Enlaces: general → `notebook.google.com/notebook/653e92f2-…`; bibliografía → `notebook.google.com/notebook/412e9b0f-…/preview`.

| Carpeta | Pieza | iframe |
|---|---|---|
| `cuadernos/` | Cuadernos de la asignatura en Gemini Notebook (general y bibliografía) | 340 |

## Ejercicios y videolecciones
`ejercicios/index.html` → página para la página de Canvas «Ejercicios y videolecciones» (a la que enlaza la portada). Sustituye a los banners de imagen. Identidad de marca de la asignatura.
- Cabecera «Ejercicios y videolecciones» + «Mira · Practica · Aprende». Dos secciones con rótulo numerado, como la portada: **01 Mira · Videolecciones** (3 tarjetas carbón con botón de reproducir amarillo: **0 La estructura de la noticia** · 1 La entradilla · 2 Cabeza de titulación (orden cambiado el 29/11/2026); la antigua «Clase online / Videolección 3 · Cómo hacer titulares» se ha quitado) y **02 Practica · Ejercicios** (5 tarjetas blancas con número grande en Anton: 1 Cabeza de titulación · 2 Cabeza de titulación y entradilla · 3 Jerarquización y ordenación lógica · 4 Cobertura de una rueda de prensa · 5 Cobertura informativa) y **03 Repasa** (29/11/2026): un solo banner en negro puro con filete amarillo, botón de reproducir, «Videolecciones 0 · 1 · 2» y «Repaso de las videolecciones», que lleva a una página de Canvas con los tres vídeos insertados (los que hicieron como quiz); clave `repaso` → `…/courses/70362/pages/rep`: ya se puede pulsar (los alumnos verán acceso denegado hasta que se habilite la página), pero el texto de acción dice «Próximamente» a propósito; cambiarlo a «Ver» al abrirla.
- Enlaces en el bloque `ENLACES` (claves `vl0`–`vl2`, `ej1`–`ej5`, `repaso`; pestaña nueva); vacío = «Próximamente». Tareas de Canvas con la dirección base (`/assignments/NNN`, sin `/launch`, `/taking/…` ni `?display=…`): VL0 627763 · VL1 La entradilla 632391 · VL2 Cabeza de titulación 632392 (las antiguas tareas 579070 y 579071 ya no se enlazan) · Ej1 579025 · Ej2 579027 · Ej3 579024 · Ej4 579010 · Ej5 579014.
- Los cinco ejercicios en una fila hasta 700 px; las videolecciones en fila hasta 600 px. Sin año académico.

| Carpeta | Pieza | iframe |
|---|---|---|
| `ejercicios/` | Ejercicios y videolecciones (+ banner de repaso) | 960 |

## Unidades temáticas
`unidades/index.html` → página para la página de Canvas «Unidades temáticas» (a la que enlaza el banner de la portada). Identidad de marca de la asignatura.
- Cabecera: banner carbón con filete amarillo, «Unidades temáticas» en Anton y el lema «Estudia. Practica. Aprende.» en amarillo (como en la portada).
- Cuatro tarjetas 2×2 que **conservan los banners animados originales de cada unidad** (1 Los géneros periodísticos · 2 La noticia · 3 La estructura de la noticia · 4 El estilo periodístico informativo), con un pie blanco (filete negro de 2 px, «Unidad N», título en Anton y acción).
- **Los GIF originales (18–29 MB cada uno, ~93 MB en total) se convirtieron a MP4** H.264 de 800 px (`media/u1…u4.mp4`, 0,2–0,5 MB; ~1,3 MB en total) con imagen fija `media/u1…u4.jpg` (`poster`). `<video muted loop playsinline preload="none">`: se cargan y reproducen solo mientras están a la vista (IntersectionObserver) y se pausan fuera; con `prefers-reduced-motion` queda la imagen fija.
- **Banners sin texto**: se ha borrado de los vídeos el «Unidad N» y el título que llevaban dentro de la mancha amarilla (el nombre ya va en el pie de la tarjeta). Script `unidades/herramientas/limpiar-banner.py` (Python con Pillow, SciPy y OpenCV; requiere ffmpeg): detecta fotograma a fotograma el texto encerrado en la mancha amarilla y lo rellena siguiendo el degradado (inpainting), remuestrea a 25 fps y codifica a MP4 de 800 px. Uso: `python3 limpiar-banner.py banner.gif media/uN.mp4 [ms_a_recortar_al_inicio]`. Las unidades 2 y 4 se recortan 600 ms al principio (fundido de entrada). Imagen fija: `ffmpeg -ss <segundo> -i media/uN.mp4 -frames:v 1 -q:v 5 media/uN.jpg`.
- Enlaces en el bloque `ENLACES` (claves `u1`–`u4`; pestaña nueva); vacío = «Próximamente». Páginas de Canvas `…/courses/70362/pages/unidad-1` … `unidad-4`.

| Carpeta | Pieza | iframe |
|---|---|---|
| `unidades/` | Unidades temáticas con banners animados | 990 |

### Página de cada unidad
`unidades/unidad-N/index.html` → contenido de la página de Canvas «unidad-N» (a la que lleva cada tarjeta de `unidades/`). **Plantilla: `unidades/unidad-1/`** (29/11/2026); para otra unidad, copiar la carpeta y cambiar número, título, vídeo de cabecera y los textos y enlaces de las tarjetas.
- Cabecera: el **GIF original de la unidad, sin tocar** (con su «Unidad N» y título dentro), convertido a MP4 (`media/cabecera.mp4`, 1050×250, ~0,24 MB frente a 5,2 MB del GIF) con imagen fija `media/cabecera.jpg` (segundo 4); bucle, se reproduce solo a la vista y queda fija con `prefers-reduced-motion`. Conversión: `ffmpeg -i cabecera.gif -movflags +faststart -pix_fmt yuv420p -c:v libx264 -preset veryfast -crf 26 -an media/cabecera.mp4`.
- Debajo: titular en Anton («Los géneros periodísticos») + «Estudia · Escucha · Repasa», y dos secciones numeradas con tarjetas horizontales (cuadro amarillo con icono, rótulo, título en Anton, una línea y acción): **01 Estudia** (blancas con filete amarillo: Presentación «Géneros periodísticos», creada por Javier de la Rosa · Dosier de la unidad «Géneros periodísticos. Distintas maneras de contar la realidad informativa») y **02 Escucha y repasa** (carbón: ACN Audio Podcast T1 E0 «Desafíos actuales del periodismo» · Cuaderno de la Unidad 1 en Gemini Notebook, con su logo).
- Enlaces en `ENLACES` (claves `presentacion`, `dosier`, `podcast`, `cuaderno`; pestaña nueva); vacío = «Próximamente». Unidad 1: presentación en Canva (`canva.com/design/DAFLoj7Obvg/…/view`, sin los parámetros `utm_`), dosier `…/files/8410810`, pódcast tarea 579064, cuaderno `notebook.google.com/notebook/6315a5b1-…`.

| Carpeta | Pieza | iframe |
|---|---|---|
| `unidades/unidad-1/` | Unidad 1 · Los géneros periodísticos | 920 |
| `unidades/unidad-2/` | Unidad 2 · La noticia: cabecera «NEWS» (GIF → MP4, 0,42 MB frente a 12 MB; imagen fija en el segundo 6); 01 Estudia (Presentación «Fundamentos de la noticia» · Dosier «La noticia. Criterios de la realidad noticiable») y 02 Repasa (solo el cuaderno, a todo el ancho con `.recursos.uno`; enlace `notebook.google.com/notebook/c2ee80c9-…/preview`). Presentación en Canva `DAFLotL4tZA/…/view`; dosier `…/files/8410809`. Sin pódcast | 920 |
| `unidades/unidad-3/` | Unidad 3 · La estructura de la noticia: cabecera de la pirámide (GIF → MP4, 0,22 MB frente a 15 MB; imagen fija en el segundo 3,3); 01 Estudia (Presentación «Estructura de la noticia», pirámide invertida e interés decreciente · Anexo «Técnicas de titulación», anexo a la Unidad 3) y 02 Repasa (cuaderno a todo el ancho). Enlaces: presentación `canva.link/o01ni5yuld2x77l`, anexo `…/files/8410808`, cuaderno `notebook.google.com/notebook/42e8e0c2-…/preview` | 940 |
| `unidades/unidad-4/` | Unidad 4 · El estilo periodístico informativo: cabecera de la caligrafía (GIF → MP4, 0,63 MB frente a 7,3 MB; imagen fija en el segundo 8); 01 Estudia (solo el dosier «El estilo periodístico informativo», a todo el ancho) y 02 Repasa (cuaderno «El estilo periodístico de la noticia»). Sin presentación ni pódcast; enlaces: dosier `…/files/8410806`, cuaderno `notebook.google.com/notebook/36e3566d-…/preview` | 920 |

## Liga de la Actualidad
`liga-actualidad/index.html` → clasificación de la competición de Wooclap «Liga de la Actualidad» (pestañas General · Jornadas · Clase · Reglas). Identidad de marca de la asignatura (guía v2.2), sin logo; Cooper Hewitt Heavy incrustada en base64 en el propio HTML.
- **No se edita a mano en este repositorio**: el archivo lo genera, fuera de aquí, `generar_dashboard.py` desde el Excel maestro de la usuaria y lo publica el `.bat` «3_DASHBOARD» (copia + commit + push). Cualquier cambio de diseño se hace en la plantilla de origen, no aquí.
- **Solo alias** del alumnado: nunca nombres ni correos. El generador lo comprueba y no guarda si detecta alguno.

| Carpeta | Pieza | iframe |
|---|---|---|
| `liga-actualidad/` | Liga de la Actualidad · clasificación (alto medido en la pestaña General, la más larga: 2276 px a 820, desde el 04/12/2026 con «Los que más suben/bajan») | 2310 |
