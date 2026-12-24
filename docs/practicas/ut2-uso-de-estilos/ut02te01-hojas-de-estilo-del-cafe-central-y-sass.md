# UT02TE01 - Hojas de estilo del Café Central y SASS

<a class="md-button md-button--primary" href="ut02te01-hojas-de-estilo-del-cafe-central-y-sass.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA2. Crea interfaces Web homogéneos definiendo y aplicando estilos.

### Contenido

- UT2-1. Estilos en línea basados en etiquetas y en clases.
- UT2-2. Crear y vincular hojas de estilo.
- UT2-3. Crear y vincular hojas de estilo en cascada externa.
- UT2-4. Herramientas y test de verificación.
- UT2-6. Preprocesadores de estilos. Variables, mixins y funciones.

### Criterios de evaluación

- CE a) Se han reconocido las posibilidades de modificar las etiquetas HTML.
- CE b) Se han definido estilos de forma directa.
- CE c) Se han definido y asociado estilos globales en hojas externas.
- CE d) Se han definido hojas de estilos alternativas.
- CE e) Se han redefinido estilos.
- CE f) Se han identificado las distintas propiedades de cada elemento.
- CE g) Se han creado clases de estilos.
- CE h) Se han utilizado herramientas de validación de hojas de estilos.
- CE j) Se han analizado y utilizado preprocesadores de estilos para traducir estilos comunes a un código estándar y reconocible por los navegadores.

## 2. Agrupamiento

Individual.

## 3. Contexto

El Café Central es una cafetería-teatro ficticia que quiere una web con su carta, su programación de eventos y un formulario de reservas. Todas las prácticas del módulo continúan este mismo proyecto, de forma que cada unidad añade una capa nueva sobre lo ya hecho.

Es la tarea evaluable (TE) de la semana: se hace en casa, tras estudiar la teoría de forma autónoma, y se entrega antes de la sesión presencial del jueves 04/02/2027, donde servirá como punto de partida de la prueba objetiva.

## 4. Objetivo de la actividad

Dar estilo a la web del Café Central con CSS aplicando las distintas formas de definir estilos, la cascada y las clases, organizar la hoja propia con el preprocesador SASS y validar el CSS resultante.

## 5. Enunciado de la actividad

Trabajo estimado: unas 2 horas. Antes de empezar, estudia la teoría de la unidad (libro ud02).

### Tarea 1 · Estilos directos, hoja externa y redefinición de estilos.

Aplica estilos en línea a tres elementos y un bloque interno en una página. Modifica el aspecto de etiquetas estándar (h1, p, a, table) y explica en un comentario cuándo conviene cada forma. Después crea una hoja externa estilos.css, vincúlala a las tres páginas y redefine estilos aplicando la cascada y la especificidad.

### Tarea 2 · Clases y propiedades de los elementos.

Crea al menos cinco clases reutilizables (.boton, .tarjeta, .destacado…) y usa las herramientas del navegador para identificar las propiedades de caja, texto, fondo y posición de un elemento.

### Tarea 3 · Estilos con SASS.

Convierte estilos.css a SASS (paquete sass de npm): variables para la paleta, un mixin para los botones y una función para los espaciados, repartidos en parciales. Compílalo a CSS y comprueba que la web se ve igual que antes de la conversión.

### Tarea 4 · Hoja alternativa y validación.

Crea una hoja alternativa impresion.css para la carta y valida con el validador del W3C todo el CSS que carga el navegador (el compilado desde SASS, no el .scss), corrigiendo los errores en el código fuente.

> **Aviso (24/12/2026):** el W3C ha apagado sus validadores en línea por una intrusión en sus sistemas ([explicación del W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)). Si al abrirlos te lleva a `status.w3.org`, usa la alternativa en tu ordenador: el mismo motor, con este comando en la terminal, dentro de la carpeta del proyecto (la primera vez necesita internet; si pregunta si quieres instalar el paquete, escribe `y`).
>
> ```bash
> npx --yes vnu-jar@26.12.22 --css css/estilos.css css/impresion.css
> ```
>
> Si no sale ninguna línea con `error`, no hay errores. La captura de la terminal vale como captura del validador. **Cuidado:** si escribes mal el nombre de un archivo, la orden no avisa y parece que no hay errores. Comprueba antes con `ls` que cada archivo existe. Cambia las rutas por las de tus archivos `.css`.

## 6. Material proporcionado al alumnado

- HTML sin estilos del Café Central (inicio, carta y reservas), en el aula virtual.
- Libro de teoría: ud02.
- Validador CSS del W3C (jigsaw.w3.org/css-validator).
- Herramientas de desarrollo del navegador.
- Compilador de Sass (paquete sass de npm) y documentación oficial de Sass.

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT02TE01.pdf`

Si la práctica incluye código o recursos (HTML, CSS, imágenes, audio, vídeo), adjunta además una carpeta comprimida con el mismo nombre: `tuNombre_Apellido1_Apellido2_UT02TE01.zip`. El PDF recoge, por tareas, las capturas, tablas y justificaciones pedidas.

Plazo: antes del jueves de la sesión presencial.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Estilos directos, hoja externa y redefinición de estilos.**<br>CE a) Se han reconocido las posibilidades de modificar las etiquetas HTML.<br>CE b) Se han definido estilos de forma directa.<br>CE c) Se han definido y asociado estilos globales en hojas externas.<br>CE e) Se han redefinido estilos. | No aplica estilos directos ni crea hoja externa. (0 puntos) | Aplica algún estilo en línea o crea la hoja externa, pero sin bloque interno, sin modificar las etiquetas base o vinculada a menos de 3 páginas / con ruta rota. (0,625 puntos) | Incluye estilos en línea (incompletos, <3 elementos), bloque interno y `estilos.css` en las 3 páginas, pero sin justificar cuándo usar cada forma o con conflictos de cascada/especificidad sin resolver. (1,25 puntos) | Estilos en línea (3 elementos), bloque interno, modificación de `h1`, `p`, `a`, `table` y vinculación a las 3 páginas operativas, con explicación breve o algún conflicto menor de cascada/especificidad. (1,875 puntos) | Estilos en línea en 3 elementos, bloque interno y etiquetas `h1`, `p`, `a`, `table` modificadas con criterio; `estilos.css` vinculado a las 3 páginas y redefinición limpia explicando cascada y especificidad. (2,5 puntos) |
| **Tarea 2 · Clases y propiedades de los elementos.**<br>CE f) Se han identificado las distintas propiedades de cada elemento.<br>CE g) Se han creado clases de estilos. | No crea clases ni aporta inspección en navegador. (0 puntos) | Crea 1–2 clases o no identifica propiedades en las herramientas del navegador. (0,625 puntos) | Crea clases reutilizables, pero con nombres incoherentes, reglas duplicadas o captura sin comentar / incompleta (<4 categorías: caja, texto, fondo, posición). (1,25 puntos) | Al menos 5 clases reutilizables (p. ej. `.boton`, `.tarjeta`, `.destacado`) y captura comentada, con duplicación menor o alguna categoría de inspección poco detallada. (1,875 puntos) | Al menos 5 clases reutilizables con nombres coherentes y sin duplicaciones innecesarias; captura comentada en DevTools cubriendo caja, texto, fondo y posición. (2,5 puntos) |
| **Tarea 3 · Estilos con SASS.**<br>CE j) Se han analizado y utilizado preprocesadores de estilos para traducir estilos comunes a un código estándar y reconocible por los navegadores. | No usa SASS ni compila a CSS. (0 puntos) | Crea un `.scss` sin parciales, sin variables/mixins/funciones o que no compila. (0,625 puntos) | Usa variables o parciales de forma incompleta, faltando mixin o función, o sin comprobar el resultado visual. (1,25 puntos) | Organizado con parciales, variables de paleta, mixin de botones y función de espaciados compilados, con algún valor repetido o comprobación visual superficial. (1,875 puntos) | SASS estructurado en parciales (variables de paleta, mixin de botones, función de espaciados) sin valores repetidos, compilado con `sass` y comprobación explícita de que mantiene el aspecto visual. (2,5 puntos) |
| **Tarea 4 · Hoja alternativa y validación.**<br>CE d) Se han definido hojas de estilos alternativas.<br>CE h) Se han utilizado herramientas de validación de hojas de estilos. | No crea hoja alternativa ni valida el CSS. (0 puntos) | Crea `impresion.css` pero no funciona (`media="print"` ausente/incorrecto) o valida sin corregir errores. (0,625 puntos) | Hoja alternativa operativa para la carta, pero validación incompleta, sobre `.scss` en vez del CSS compilado o con errores sin corregir. (1,25 puntos) | Hoja alternativa funcional y validación del CSS compilado (W3C o alternativa local `vnu-jar`), con algún aviso sin justificar o detalle menor de entrega (PDF/ZIP). (1,875 puntos) | `impresion.css` operativo (`media="print"`) para la carta; validación sin errores de todo el CSS cargado (compilado desde SASS) con captura/salida de terminal, avisos justificados y entrega PDF + `.zip` con nombres exactos y limpios. (2,5 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
