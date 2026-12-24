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

Plazo: antes del jueves de la sesión presencial.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Análisis e incorporación de Tailwind CSS.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No incorpora Tailwind CSS. (0 puntos) | Usa CDN o lo incorpora en local sin justificar su uso ni compilar. (0,625 puntos) | Incorpora Tailwind CSS en local, pero justifica su uso con argumentos genéricos, sin ligarlo al proyecto ni comparar con ambas alternativas. (1,25 puntos) | Instalación local con npm y Tailwind CLI operativa y justificación razonada, con alguna ventaja o inconveniente poco desarrollado frente a CSS a mano o Bootstrap. (1,875 puntos) | Incorpora Tailwind CSS correctamente (instalación local con npm y Tailwind CLI) y compara ventajas e inconvenientes frente a CSS a mano y frente a Bootstrap con argumentos ligados al Café Central. (2,5 puntos) |
| **Tarea 2 · Maquetación responsive.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No adapta ninguna página. (0 puntos) | Usa Tailwind solo en una página o no se adapta a los distintos anchos. (0,625 puntos) | Ambas páginas usan la rejilla, pero falta el menú móvil o las tarjetas, o falla en algún ancho (desbordes, menú no usable). (1,25 puntos) | Inicio y carta con barra de navegación (menú móvil) y tarjetas adaptadas a los tres anchos, con algún detalle visual menor descuidado. (1,875 puntos) | Inicio y carta maquetados con rejilla y utilidades responsive de Tailwind (incluyendo barra de navegación con menú móvil y tarjetas) adaptados sin fallos a móvil, tablet y escritorio, manteniendo la guía de estilo. (2,5 puntos) |
| **Tarea 3 · Personalización de Tailwind CSS.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No personaliza Tailwind. (0 puntos) | Cambia el aspecto con estilos en línea o editando directamente el CSS generado. (0,625 puntos) | Sobrescribe clases sueltas de Tailwind en lugar de usar `@theme`. (1,25 puntos) | Usa `@theme` (colores, tipografía y radios), con algún valor de la guía fuera de él o algún choque menor con la hoja propia. (1,875 puntos) | Guía de estilo trasladada a `@theme` (colores, tipografía y radios), reutilizada por la hoja propia sin choques de nombres (p. ej. `container`, `grid`) y explicando cómo conviven ambas. (2,5 puntos) |
| **Tarea 4 · Integración y verificación.**<br>CE i) Se han analizado y utilizado tecnologías y frameworks para la creación de interfaces web con un diseño responsive. | No genera el CSS final ni verifica. (0 puntos) | Entrega el proyecto sin el CSS compilado o sin ninguna verificación. (0,625 puntos) | Genera el CSS final, pero no verifica los tres anchos o faltan capturas. (1,25 puntos) | CSS final generado y verificado en tres anchos, con comparación de peso incompleta o algún detalle menor en la entrega (`PDF` / `.zip` o nombres). (1,875 puntos) | CSS final generado, capturas de móvil, tablet y escritorio sin fallos, comparación razonada del peso del CSS generado por Tailwind frente a la hoja propia, y entrega `PDF` + `.zip` limpios con los nombres exactos. (2,5 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |

