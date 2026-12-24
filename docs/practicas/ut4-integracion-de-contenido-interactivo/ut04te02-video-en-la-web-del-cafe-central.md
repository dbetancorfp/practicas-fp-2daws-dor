# UT04TE02 - Vídeo en la web del Café Central

<a class="md-button md-button--primary" href="ut04te02-video-en-la-web-del-cafe-central.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA4. Integra contenido multimedia en documentos Web valorando su aportación y seleccionando adecuadamente los elementos interactivos.

### Contenido

- UT4-1. Elementos interactivos.
- UT4-2. Comportamientos interactivos. Comportamiento de los elementos.
- UT4-4. Verificación del funcionamiento en distintos navegadores y dispositivos.

### Criterios de evaluación

- CE b) Se han identificado las necesidades específicas de configuración de los navegadores web para soportar contenido multimedia e interactivo.
- CE e) Se han agregado elementos multimedia a documentos web.
- CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos.

## 2. Agrupamiento

Individual.

## 3. Contexto

El Café Central es una cafetería-teatro ficticia que quiere una web con su carta, su programación de eventos y un formulario de reservas. Todas las prácticas del módulo continúan este mismo proyecto, de forma que cada unidad añade una capa nueva sobre lo ya hecho.

Es una de las cuatro tareas evaluables (TE) de la semana: imágenes (`UT04TE01`), vídeo (`UT04TE02`), audio (`UT04TE03`) y animaciones (`UT04TE04`). Se hace en casa, tras estudiar la teoría de forma autónoma, y se entrega antes de la sesión presencial del jueves 11/03/2027, donde servirá como punto de partida de la prueba objetiva.

## 4. Objetivo de la actividad

Integrar en la web del Café Central el vídeo preparado en la UT3, con varias fuentes y subtítulos, configurado para que funcione en distintos navegadores.

## 5. Enunciado de la actividad

Trabajo estimado: unos 30 minutos. Antes de empezar, estudia la teoría (libro ud04, apartados 1 y 4; libro ud03, apartado 6) y haz el ejemplo `UT04TE02-EJEMPLO`. Los archivos multimedia son los que ya preparaste en la UT3: aquí no se editan ni se convierten, solo se integran.

### Tarea 1 · Configuración de los navegadores.

Explica qué necesita un navegador para reproducir tu vídeo: contenedores y códecs que ofreces, y en qué condiciones permite el `autoplay`. Di cómo lo resuelves en tu web.

### Tarea 2 · Integrar el vídeo.

Incorpora el vídeo con `<video controls>`, dos `<source>` (WebM y MP4) con su `type`, `poster`, `preload="metadata"`, un `<track>` con tus subtítulos `.vtt` y un enlace de respaldo.

### Tarea 3 · Verificar.

Comprueba la reproducción, el póster y los subtítulos en dos navegadores y en un móvil (o en el modo de diseño adaptable). Rellena una tabla con navegador y dispositivo, resultado, errores de consola y observaciones, y añade capturas. Indica qué fuente usa cada navegador.

## 6. Material proporcionado al alumnado

- Tu web del Café Central y el vídeo, póster y subtítulos preparados en la UT3 (`UT03TE02`).
- Ejemplo guiado `UT04TE02-EJEMPLO`.
- Libro de teoría: ud03 y ud04.
- Dos navegadores y un móvil o el modo de diseño adaptable.

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT04TE02.pdf`

Adjunta además una carpeta comprimida con el mismo nombre: `tuNombre_Apellido1_Apellido2_UT04TE02.zip`, con el código y los recursos que hayas añadido o modificado. El PDF recoge, por tareas, las capturas, tablas y explicaciones pedidas.

Plazo: antes del jueves de la sesión presencial.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Configuración de los navegadores.**<br>CE b) Se han identificado las necesidades específicas de configuración de los navegadores web para soportar contenido multimedia e interactivo. | No responde ni explica los requisitos del navegador. (0 puntos) | Nombra formatos o contenedores sin explicar códecs ni `autoplay`. (0,75 puntos) | Explica contenedores/códecs, pero omite las condiciones de `autoplay` o cómo se resuelve en la web. (1,5 puntos) | Explica contenedores, códecs y `autoplay` y cómo lo resuelve, con algún dato impreciso. (2,25 puntos) | Explica con precisión contenedores, códecs y condiciones de `autoplay`, y aplica correctamente la solución en la web. (3 puntos) |
| **Tarea 2 · Integrar el vídeo.**<br>CE e) Se han agregado elementos multimedia a documentos web. | No incorpora el elemento `<video>`. (0 puntos) | Una sola fuente (`<source>`), sin `controls` o sin enlace de respaldo. (1,25 puntos) | Dos fuentes (WebM y MP4), pero faltan `type`, `poster`, `preload="metadata"` o subtítulos `.vtt` (`<track>`). (2,5 puntos) | Integración completa con `<video controls>`, dos `<source>`, `poster`, `preload="metadata"`, `<track>` y respaldo, con algún atributo mejorable. (3,75 puntos) | `<video controls>`, dos `<source>` (WebM y MP4) con `type`, `poster`, `preload="metadata"`, `<track>` `.vtt` y enlace de respaldo correctos. (5 puntos) |
| **Tarea 3 · Verificar.**<br>CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos. | No verifica ni aporta tabla o capturas. (0 puntos) | Prueba en un solo navegador o sin comprobar reproducción, póster ni subtítulos. (0,5 puntos) | Dos navegadores sin móvil/diseño adaptable, o tabla incompleta (faltan fuentes usadas, consola o observaciones). (1 puntos) | Dos navegadores y móvil/diseño adaptable con capturas, pero tabla incompleta, fallos sin explicar o detalle menor en `PDF`/`.zip`. (1,5 puntos) | Dos navegadores y móvil/diseño adaptable (reproducción, póster y subtítulos), tabla completa con fuente usada y consola, capturas, fallos explicados y entrega `PDF` + `.zip` limpios con nombres exactos. (2 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
