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

Plazo: antes de la sesión presencial del jueves 04/02/2027, en la tarea del aula virtual.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Estilos directos, hoja externa y redefinición de estilos.**<br>CE a) Se han reconocido las posibilidades de modificar las etiquetas HTML.<br>CE b) Se han definido estilos de forma directa.<br>CE c) Se han definido y asociado estilos globales en hojas externas.<br>CE e) Se han redefinido estilos. | No aplica estilos directos ni crea hoja externa. (0 puntos) | Aplica algún estilo en línea o crea la hoja externa, pero sin bloque interno, o la hoja solo se vincula a una página o el vínculo es incorrecto. (0,625 puntos) | Estilos en línea, bloque interno y hoja vinculada a las tres páginas, pero sin explicar cuándo usar cada forma, sin modificar las etiquetas pedidas o con conflictos de cascada sin resolver. (1,25 puntos) | Todo operativo y estilos redefinidos correctamente, con la explicación incompleta o algún conflicto de especificidad menor. (1,875 puntos) | Estilos en línea y bloque interno correctos, etiquetas pedidas modificadas y explicación con criterio de cada forma; hoja externa vinculada en las tres páginas y estilos redefinidos de forma limpia, explicando cómo la cascada y la especificidad resuelven los conflictos. (2,5 puntos) |
| **Tarea 2 · Clases y propiedades de los elementos.**<br>CE f) Se han identificado las distintas propiedades de cada elemento.<br>CE g) Se han creado clases de estilos. | No crea clases. (0 puntos) | Crea una o dos clases, sin identificar propiedades. (0,625 puntos) | Crea las clases, pero con reglas duplicadas o nombres incoherentes, o sin captura de las herramientas del navegador. (1,25 puntos) | Cinco clases reutilizables y captura de propiedades, con alguna duplicación menor. (1,875 puntos) | Cinco o más clases reutilizables con nombres coherentes y sin duplicar reglas, y captura comentada de las propiedades de un elemento en las herramientas del navegador. (2,5 puntos) |
| **Tarea 3 · Estilos con SASS.**<br>CE j) Se han analizado y utilizado preprocesadores de estilos para traducir estilos comunes a un código estándar y reconocible por los navegadores. | No usa SASS. (0 puntos) | Crea un .scss que solo contiene CSS sin variables, mixins ni funciones, o no compila. (0,625 puntos) | Usa variables, pero falta el mixin o la función. (1,25 puntos) | Usa variables, mixin y función, compilados, con algún valor repetido que debería ser variable. (1,875 puntos) | SASS bien organizado en parciales: variables para la paleta, mixin para botones y función para espaciados, sin valores repetidos, y CSS compilado que mantiene el aspecto de la web. (2,5 puntos) |
| **Tarea 4 · Hoja alternativa y validación.**<br>CE d) Se han definido hojas de estilos alternativas.<br>CE h) Se han utilizado herramientas de validación de hojas de estilos. | No crea hoja alternativa ni valida. (0 puntos) | Crea la hoja alternativa, pero no funciona, o valida sin corregir nada. (0,625 puntos) | La hoja alternativa funciona, pero no se valida el CSS o quedan errores sin corregir. (1,25 puntos) | Hoja alternativa operativa y CSS validado, con algún aviso sin justificar o validando el .scss en lugar del CSS compilado. (1,875 puntos) | Hoja de impresión operativa (media="print") y todo el CSS que carga el navegador (incluido el compilado desde SASS) validado sin errores, con captura del validador y los avisos justificados. (2,5 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
