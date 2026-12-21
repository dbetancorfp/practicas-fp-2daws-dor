# UT02TE02 - Café Central responsive con Tailwind CSS

<a class="md-button md-button--primary" href="ut02te02-cafe-central-responsive-con-tailwind-css.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA2. Crea interfaces Web homogéneos definiendo y aplicando estilos.

### Contenido

- UT2-5. Tecnologías y frameworks.

### Criterios de evaluación

- CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive.

## 2. Agrupamiento

Individual.

## 3. Contexto

El Café Central es una cafetería-teatro ficticia que quiere una web con su carta, su programación de eventos y un formulario de reservas. Todas las prácticas del módulo continúan este mismo proyecto, de forma que cada unidad añade una capa nueva sobre lo ya hecho.

Es la tarea evaluable (TE) de la semana: se hace en casa, tras estudiar la teoría de forma autónoma, y se entrega antes de la sesión presencial del jueves 18/02/2027, donde servirá como punto de partida de la prueba objetiva.

## 4. Objetivo de la actividad

Hacer responsive la web del Café Central con el framework Tailwind CSS adaptado a su guía de estilo.

## 5. Enunciado de la actividad

Trabajo estimado: unas 2 horas. Antes de empezar, estudia la teoría de la unidad (libro ud02).

### Tarea 1 · Análisis e incorporación de Tailwind CSS.

Incorpora Tailwind CSS al proyecto (instalación local con npm y Tailwind CLI) y justifica su uso frente a escribir todo el CSS a mano y frente a un framework de componentes como Bootstrap, con argumentos ligados a este proyecto.

### Tarea 2 · Maquetación responsive.

Rehaz la página de inicio y la carta con la rejilla y las utilidades responsive de Tailwind (barra de navegación con menú para móvil, tarjetas) para móvil, tablet y escritorio.

### Tarea 3 · Personalización de Tailwind CSS.

Traslada la guía de estilo del Café Central (colores, tipografía, radios) al tema de Tailwind con `@theme`, en lugar de sobrescribir clases sueltas. Tu hoja propia debe usar esos mismos valores y no chocar con las clases de Tailwind (por ejemplo, `container` o `grid`).

### Tarea 4 · Integración y verificación.

Genera el CSS final, comprueba la maqueta en tres anchos (móvil, tablet y escritorio), compara el peso del CSS que genera Tailwind con el de tu hoja propia y entrega capturas.

## 6. Material proporcionado al alumnado

- Tu proyecto de la sesión anterior (UT02PO01).
- Libro de teoría: ud02 (frameworks).
- Documentación oficial de Tailwind CSS (tailwindcss.com/docs).
- Node.js y npm para instalar Tailwind CSS y su CLI.
- Modo de diseño adaptable de las herramientas del navegador.

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT02TE02.pdf`

Si la práctica incluye código o recursos (HTML, CSS, imágenes, audio, vídeo), adjunta además una carpeta comprimida con el mismo nombre: `tuNombre_Apellido1_Apellido2_UT02TE02.zip`. El PDF recoge, por tareas, las capturas, tablas y justificaciones pedidas.

Plazo: antes de la sesión presencial del jueves 18/02/2027, en la tarea del aula virtual.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Análisis e incorporación de Tailwind CSS.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No incorpora Tailwind CSS. (0 puntos) | Lo incorpora sin justificar su uso. (0,625 puntos) | Justifica su uso con argumentos genéricos, sin relación con el proyecto. (1,25 puntos) | Justificación razonada, con alguna ventaja o inconveniente sin analizar. (1,875 puntos) | Incorpora Tailwind CSS correctamente (instalación local y compilación) y compara ventajas e inconvenientes frente a CSS propio y frente a Bootstrap para este proyecto. (2,5 puntos) |
| **Tarea 2 · Maquetación responsive.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No adapta ninguna página. (0 puntos) | Usa Tailwind solo en una página y no se adapta a los distintos anchos. (0,625 puntos) | Ambas páginas usan la rejilla, pero falla en algún ancho (desbordes, menú no usable). (1,25 puntos) | Ambas páginas se adaptan bien a los tres anchos, con algún detalle visual descuidado. (1,875 puntos) | Inicio y carta se adaptan correctamente a móvil, tablet y escritorio usando la rejilla y las utilidades responsive de Tailwind, manteniendo la guía de estilo. (2,5 puntos) |
| **Tarea 3 · Personalización de Tailwind CSS.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No personaliza Tailwind. (0 puntos) | Cambia el aspecto con estilos en línea o editando el CSS generado. (0,625 puntos) | Sobrescribe clases sueltas de Tailwind en lugar de usar `@theme`. (1,25 puntos) | Usa `@theme`, con algún color o medida de la guía fuera de él o algún choque de nombres con las clases propias. (1,875 puntos) | Guía de estilo trasladada a `@theme` (colores, tipografía y radios), usada también por la hoja propia, sin choques de nombres y explicando cómo conviven Tailwind y la hoja propia. (2,5 puntos) |
| **Tarea 4 · Integración y verificación.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No genera el CSS ni verifica. (0 puntos) | Entrega el proyecto sin el CSS final o sin verificar. (0,625 puntos) | Genera el CSS, pero no verifica en tres anchos o faltan capturas. (1,25 puntos) | CSS generado y verificado en tres anchos, con capturas o comparación de peso incompletas. (1,875 puntos) | CSS final generado, capturas de los tres anchos sin fallos y comparación razonada del peso del CSS generado por Tailwind y de la hoja propia. (2,5 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
