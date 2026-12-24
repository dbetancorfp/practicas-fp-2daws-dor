# UT04TE03 - Audio en la web del Café Central

<a class="md-button md-button--primary" href="ut04te03-audio-en-la-web-del-cafe-central.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA4. Integra contenido multimedia en documentos Web valorando su aportación y seleccionando adecuadamente los elementos interactivos.

### Contenido

- UT4-1. Elementos interactivos.
- UT4-3. Ejecución de secuencias de comandos.
- UT4-4. Verificación del funcionamiento en distintos navegadores y dispositivos.

### Criterios de evaluación

- CE e) Se han agregado elementos multimedia a documentos web.
- CE f) Se ha añadido interactividad a elementos de un documento web.
- CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos.

## 2. Agrupamiento

Individual.

## 3. Contexto

El Café Central es una cafetería-teatro ficticia que quiere una web con su carta, su programación de eventos y un formulario de reservas. Todas las prácticas del módulo continúan este mismo proyecto, de forma que cada unidad añade una capa nueva sobre lo ya hecho.

Es una de las cuatro tareas evaluables (TE) de la semana: imágenes (`UT04TE01`), vídeo (`UT04TE02`), audio (`UT04TE03`) y animaciones (`UT04TE04`). Se hace en casa, tras estudiar la teoría de forma autónoma, y se entrega antes de la sesión presencial del jueves 11/03/2027, donde servirá como punto de partida de la prueba objetiva.

## 4. Objetivo de la actividad

Integrar en la web del Café Central el audio preparado en la UT3 y hacer que la página reaccione a su reproducción.

## 5. Enunciado de la actividad

Trabajo estimado: unos 30 minutos. Antes de empezar, estudia la teoría (libro ud04, apartados 1, 3 y 4) y haz el ejemplo `UT04TE03-EJEMPLO`. Los archivos multimedia son los que ya preparaste en la UT3: aquí no se editan ni se convierten, solo se integran.

### Tarea 1 · Integrar el audio.

Incorpora el audio con `<audio controls preload="metadata">`, dos `<source>` con su `type`, sin `autoplay`, con enlace de respaldo y transcripción.

### Tarea 2 · Reaccionar a la reproducción.

En un archivo `.js` enlazado con `defer`, usa `addEventListener()` con los eventos `play`, `pause` y `ended` para mostrar en la página un texto o indicador con el estado del audio. Los controles siguen siendo los nativos (el reproductor propio se hará en el aula).

### Tarea 3 · Verificar.

Comprueba la reproducción y el indicador, también manejando el audio con el teclado en dos navegadores y en un móvil (o en el modo de diseño adaptable). Rellena una tabla con navegador y dispositivo, resultado, errores de consola y observaciones, y añade capturas.

## 6. Material proporcionado al alumnado

- Tu web del Café Central y el audio preparado en la UT3 (`UT03TE03`).
- Ejemplo guiado `UT04TE03-EJEMPLO`.
- Libro de teoría: ud04.
- Dos navegadores y un móvil o el modo de diseño adaptable.

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT04TE03.pdf`

Adjunta además una carpeta comprimida con el mismo nombre: `tuNombre_Apellido1_Apellido2_UT04TE03.zip`, con el código y los recursos que hayas añadido o modificado. El PDF recoge, por tareas, las capturas, tablas y explicaciones pedidas.

Plazo: antes del jueves de la sesión presencial.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Integrar el audio.**<br>CE e) Se han agregado elementos multimedia a documentos web. | No incorpora el elemento `<audio>`. (0 puntos) | Una sola fuente (`<source>`), sin `controls`, con `autoplay` o sin enlace de respaldo. (1 punto) | Dos fuentes, pero faltan `type`, `preload="metadata"` o transcripción. (2 puntos) | Integración completa con `<audio controls preload="metadata">`, dos `<source>`, respaldo y transcripción sin `autoplay`, con algún atributo mejorable. (3 puntos) | `<audio controls preload="metadata">`, dos `<source>` con `type`, sin `autoplay`, enlace de respaldo y transcripción correctos. (4 puntos) |
| **Tarea 2 · Reaccionar a la reproducción.**<br>CE f) Se ha añadido interactividad a elementos de un documento web. | No añade JavaScript ni indicador de estado. (0 puntos) | El código no funciona, reemplaza los controles nativos sin justificación o no usa `addEventListener()`. (1 punto) | Reacciona a un solo evento (`play`, `pause`, `ended`), está escrito en línea o no usa `.js` externo con `defer`. (2 puntos) | Reacciona a los tres eventos con `addEventListener()` desde `.js` con `defer`, con algún error menor o explicación breve. (3 puntos) | Archivo `.js` externo con `defer` y `addEventListener()` para `play`, `pause` y `ended` (controles nativos conservados), sin errores de consola y con código explicado. (4 puntos) |
| **Tarea 3 · Verificar.**<br>CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos. | No verifica ni aporta tabla o capturas. (0 puntos) | Prueba en un solo navegador o sin comprobar reproducción, indicador ni teclado. (0,5 puntos) | Dos navegadores sin móvil/diseño adaptable, sin manejo por teclado o tabla incompleta. (1 punto) | Dos navegadores y móvil/diseño adaptable con teclado y capturas, pero tabla incompleta, fallos sin explicar o detalle menor en `PDF`/`.zip`. (1,5 puntos) | Dos navegadores y móvil/diseño adaptable (reproducción, indicador y teclado), tabla completa (resultado, consola y observaciones), capturas, fallos explicados y entrega `PDF` + `.zip` limpios con nombres exactos. (2 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
