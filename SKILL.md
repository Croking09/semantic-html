---
name: semantic-html
description: Escribe, revisa y refactoriza HTML semántico en páginas, plantillas y componentes JSX, Vue o similares. Úsala para ordenar divs, corregir la jerarquía de encabezados, identificar regiones o sustituir controles simulados por elementos HTML nativos accesibles.
---

# HTML semántico

## Antes de cambiar etiquetas

1. Identifica qué se lee, qué se repite, adónde se navega y qué acciones se ejecutan. Comprueba el contexto padre y el HTML que generan los componentes. Una clase como `card` o `sidebar` solo da una pista.
2. Si se pide una revisión, señala los problemas y sus correcciones sin editar. Si se pide código, escribe o modifica el marcado en la sintaxis del proyecto. Respeta el alcance del fragmento.
3. Localiza selectores por etiqueta, combinadores CSS, delegación de eventos, referencias y pruebas. Conserva textos, rutas, identificadores, clases, atributos de datos y contratos públicos. Adapta las dependencias afectadas.
4. Elige el elemento por su función. Conserva `div` para agrupar por diseño y `span` para fragmentos de texto sin significado adicional. Elimina un envoltorio solo si sobra también para estilos y comportamiento.

## Ordena la página

- En documentos completos usa `<!doctype html>`, `html lang` con el idioma real, `head` con UTF-8, título descriptivo y viewport adaptable, y `body` para el contenido. Conserva metadatos, iconos, estilos y scripts pertinentes. Marca cambios de idioma con `lang`.
- Reserva un único `main` visible para el contenido principal. Comprueba si la plantilla ya lo aporta. Mantén fuera la navegación y los bloques globales repetidos.
- Usa `header` para introducción o ayudas de navegación y `footer` para información de cierre. Pueden pertenecer a la página o a un artículo. Una cabecera local no equivale a la cabecera global.
- Usa `nav` para bloques importantes de navegación. Si hay varios con destinos distintos, distingue sus nombres accesibles. Aprovecha un título visible mediante `aria-labelledby` o usa `aria-label` si falta. Agrupa la búsqueda en `search` cuando proceda.
- Usa `article` si la pieza podría publicarse por separado, `section` para un tema diferenciado que normalmente admite título y `aside` para información tangencial. Una columna lateral puede contener navegación principal. Nombra una sección como región accesible solo si facilita recorrer la página.
- Esboza los títulos en orden de lectura. Prefiere un `h1` para el tema de la página. Baja un nivel por subtema sin saltos y vuelve al nivel correspondiente al cerrar una rama. Un `section` no ajusta el rango automáticamente. En componentes reutilizables deriva el nivel del contexto. Controla el tamaño con CSS.

## Elige la estructura del contenido

- Usa `p` para párrafos y `br` para saltos significativos, como versos. Deja el espaciado a CSS. Usa `hr` para un cambio de tema.
- Agrupa elementos equivalentes con `ul`, pasos o clasificaciones con `ol` y cada elemento con `li`. Anida sublistas dentro del `li` correspondiente. Para pares de términos y descripciones usa `dl` con `dt` y `dd`.
- Distingue importancia (`strong`) y énfasis al hablar (`em`). Reserva `b` para llamar la atención e `i` para otra voz o términos técnicos. Evita `font` y `big`. Usa `s` para información obsoleta y `del` para una supresión editorial.
- Para citas usa `q` o `blockquote` y deja la atribución fuera de la cita. `cite` identifica el título de una obra. Usa `address` para el contacto del artículo o documento, `time datetime` para fechas legibles por máquinas y `abbr` para abreviaturas. Expande las siglas relevantes al primer uso.
- Conserva espacios de código con `pre` y `code`. Escapa los caracteres que podrían interpretarse como marcado. Usa `sub`, `sup`, `ruby` y `rt` cuando la notación lo requiera.
- Para datos relacionados por filas y columnas usa `table`. Identifica el tema con `caption` cuando aporte contexto. Organiza filas `tr` en `thead`, `tbody` y, si procede, `tfoot`. Distingue `td` de `th scope="row"` o `scope="col"`. Revisa asociaciones al combinar celdas con `rowspan` o `colspan`. En tablas complejas usa `id` y `headers` si el alcance resulta ambiguo. Maqueta con CSS.
- Describe en `alt` la información que aporta cada imagen. Usa `alt=""` si es decorativa o redundante. Si es el único contenido de un enlace, comunica el destino. Agrupa piezas autónomas y sus leyendas con `figure` y `figcaption`. Conserva dimensiones y fuentes adaptables. Para audio y vídeo revisa `controls`, alternativas `source`, subtítulos `track`, transcripción y descripción visual según el contenido. Señala recursos ausentes sin inventarlos.

## Conserva el comportamiento nativo

- Para navegar usa `a href` con texto descriptivo. Verifica rutas relativas y fragmentos desde la página renderizada. Para ejecutar una acción usa `button type="button"`. Para enviar usa `type="submit"`. Evita reinicios accidentales. Separa el enlace de una tarjeta de sus acciones secundarias.
- Prefiere controles nativos, incluido `details` con `summary` para mostrar información adicional. Retira roles redundantes y manejadores de teclado que duplicarían la activación nativa. Conserva estados ARIA necesarios, como `aria-expanded` sincronizado con un panel personalizado. Da nombre accesible a botones de icono.
- Asocia cada control con una etiqueta visible mediante `label for` e `id` único o anidamiento válido. Un ejemplo en `placeholder` no sustituye la etiqueta. Agrupa opciones relacionadas con `fieldset` y `legend`. Vincula ayuda y errores mediante `aria-describedby` cuando proceda.
- Elige el tipo de `input` según el dato. Mantén códigos con ceros iniciales como texto. Usa `textarea` para varias líneas y `select` con `option` para listas cerradas. Preserva `name`, `value`, agrupación de radios, `action`, método y datos enviados. Un campo deshabilitado se excluye del envío. Aplica restricciones como `required`, límites o `pattern` solo si corresponden al contrato. Mantén la validación del servidor.

## Ejemplo de refactorización

En una lista de noticias bajo el título principal, cada entrada tiene un destino y una acción independiente.

```html
<div class="fila">
  <div class="titulo" onclick="location.href='/noticias/7'">Nuevo horario</div>
  <div class="guardar" onclick="guardar(7)">Guardar</div>
</div>
```

```html
<div class="fila">
  <h2 class="titulo"><a href="/noticias/7">Nuevo horario</a></h2>
  <button class="guardar" type="button" onclick="guardar(7)">Guardar</button>
</div>
```

La fila conserva la disposición. Si el padre es una lista HTML, usa `li` para la fila. Si solo hay enlaces sin contenido subordinado, prescinde del encabezado. Mantén el sistema de eventos del proyecto.

## Verifica el resultado

1. Comprueba el DOM renderizado y el orden de lectura. Busca identificadores repetidos, párrafos cerrados por el navegador, formularios anidados y controles dentro de enlaces o botones. Ejecuta las comprobaciones locales disponibles.
2. Recorre títulos, regiones y nombres en el árbol de accesibilidad. Prueba Tab y Mayús+Tab, Intro en enlaces y botones, y espacio en botones. Comprueba foco visible, activación única, destinos y envío de formularios.
3. Compara el diseño en anchos relevantes. Revisa márgenes de títulos, sangrías de listas, estilos de controles y estados de interacción. Ajusta solo los estilos afectados.
4. Resume las decisiones ambiguas, las pruebas realizadas y lo que quede sin verificar. Si solo dispones de un fragmento, explicita los supuestos sobre su contexto.

Consulta el [temario de MDN](https://developer.mozilla.org/en-US/curriculum/core/semantic-html/) para ampliar conceptos, el [estándar HTML](https://html.spec.whatwg.org/multipage/sections.html) para resolver dudas de estructura y la [guía WAI](https://www.w3.org/WAI/tutorials/page-structure/regions/) para identificar regiones.
