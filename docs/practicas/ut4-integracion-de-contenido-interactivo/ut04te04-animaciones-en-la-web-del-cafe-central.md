# UT04TE04 - Animaciones en la web del Café Central

<a class="md-button md-button--primary" href="ut04te04-animaciones-en-la-web-del-cafe-central.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA4. Integra contenido multimedia en documentos Web valorando su aportación y seleccionando adecuadamente los elementos interactivos.

### Contenido

- UT4-2. Comportamientos interactivos. Comportamiento de los elementos.
- UT4-3. Ejecución de secuencias de comandos.
- UT4-4. Verificación del funcionamiento en distintos navegadores y dispositivos.

### Criterios de evaluación

- CE c) Se han utilizado herramientas gráficas para el desarrollo de contenido multimedia interactivo.
- CE d) Se ha analizado el código generado por las herramientas de desarrollo de contenido interactivo.
- CE f) Se ha añadido interactividad a elementos de un documento web.
- CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos.

## 2. Agrupamiento

Individual.

## 3. Contexto

El Café Central es una cafetería-teatro ficticia que quiere una web con su carta, su programación de eventos y un formulario de reservas. Todas las prácticas del módulo continúan este mismo proyecto, de forma que cada unidad añade una capa nueva sobre lo ya hecho.

Es una de las cuatro tareas evaluables (TE) de la semana: imágenes (`UT04TE01`), vídeo (`UT04TE02`), audio (`UT04TE03`) y animaciones (`UT04TE04`). Se hace en casa, tras estudiar la teoría de forma autónoma, y se entrega antes de la sesión presencial del jueves 11/03/2027, donde servirá como punto de partida de la prueba objetiva.

## 4. Objetivo de la actividad

Integrar en la web del Café Central la animación preparada en la UT3, añadir movimiento e interacción con un propósito claro y respetar a quien prefiere menos movimiento.

## 5. Enunciado de la actividad

Trabajo estimado: unos 30 minutos. Antes de empezar, estudia la teoría (libro ud04, apartados 2, 3 y 4; libro ud03, apartados 7 y 8) y haz el ejemplo `UT04TE04-EJEMPLO`. Los archivos multimedia son los que ya preparaste en la UT3: aquí no se editan ni se convierten, solo se integran.

### Tarea 1 · Generar con una herramienta gráfica y analizar el código.

Usa una herramienta gráfica (por ejemplo, un generador de animaciones CSS, Genially o H5P) para crear un elemento animado o interactivo. Intégralo y explica el código generado: estructura, dependencias y propiedades que anima.

### Tarea 2 · Animación e interactividad.

Publica tu animación de la UT3. Añade una transición o animación CSS (`transform` u `opacity`) y un botón con JavaScript (`addEventListener()`), por ejemplo modo oscuro o filtro de la carta. Respeta `prefers-reduced-motion`, también en la imagen animada.

### Tarea 3 · Verificar.

Comprueba los movimientos y el botón, con y sin movimiento reducido en dos navegadores y en un móvil (o en el modo de diseño adaptable). Rellena una tabla con navegador y dispositivo, resultado, errores de consola y observaciones, y añade capturas.

## 6. Material proporcionado al alumnado

- Tu web del Café Central y la animación preparada en la UT3 (`UT03TE04`).
- Ejemplo guiado `UT04TE04-EJEMPLO`.
- Libro de teoría: ud03 y ud04.
- Herramienta gráfica de animación o contenido interactivo, dos navegadores y un móvil o el modo de diseño adaptable.

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT04TE04.pdf`

Adjunta además una carpeta comprimida con el mismo nombre: `tuNombre_Apellido1_Apellido2_UT04TE04.zip`, con el código y los recursos que hayas añadido o modificado. El PDF recoge, por tareas, las capturas, tablas y explicaciones pedidas.

Plazo: antes del jueves de la sesión presencial.

## 8. Rúbrica

| Apartado de la Actividad | Mal | Regular | Bien | Muy Bien | Excelente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tarea 1 · Generar con una herramienta gráfica y analizar el código.**<br>CE c) Se han utilizado herramientas gráficas para el desarrollo de contenido multimedia interactivo.<br>CE d) Se ha analizado el código generado por las herramientas de desarrollo de contenido interactivo. | No genera ni integra ningún elemento. (0 puntos) | Genera un elemento con herramienta gráfica sin integrarlo ni analizarlo. (0,75 puntos) | Lo integra, pero el análisis es superficial o deja sin tratar estructura, dependencias o propiedades animadas. (1,5 puntos) | Integrado y con análisis correcto (estructura, dependencias y propiedades), con algún fragmento sin explicar o sin propuestas de mejora. (2,25 puntos) | Integrado y con el código explicado por completo (estructura, dependencias y propiedades que anima), incluyendo qué mejorarías. (3 puntos) |
| **Tarea 2 · Animación e interactividad.**<br>CE f) Se ha añadido interactividad a elementos de un documento web. | No publica la animación ni añade interactividad. (0 puntos) | Solo publica la animación de la UT3, sin transición/animación CSS ni botón JS. (1,25 puntos) | Falta la transición/animación CSS (`transform`/`opacity`) o el botón con `addEventListener()`, o no funciona. (2,5 puntos) | Animación, transición/animación CSS y botón con `addEventListener()` operativos, pero no respeta `prefers-reduced-motion` (o lo omite en la imagen animada). (3,75 puntos) | Animación de UT3, transición/animación CSS (`transform`/`opacity`) y botón con `addEventListener()` operativos, respetando `prefers-reduced-motion` también en la imagen animada. (5 puntos) |
| **Tarea 3 · Verificar.**<br>CE g) Se ha verificado el funcionamiento de los elementos multimedia e interactivos en distintos navegadores y dispositivos. | No verifica ni aporta tabla o capturas. (0 puntos) | Prueba en un solo navegador o sin comprobar movimiento ni botón. (0,5 puntos) | Dos navegadores sin móvil/diseño adaptable, sin probar con/sin movimiento reducido o tabla incompleta. (1 punto) | Dos navegadores y móvil/diseño adaptable (con y sin movimiento reducido) y capturas, pero tabla incompleta, fallos sin explicar o detalle menor en `PDF`/`.zip`. (1,5 puntos) | Dos navegadores y móvil/diseño adaptable (con y sin movimiento reducido), tabla completa (resultado, consola y observaciones), capturas, fallos explicados y entrega `PDF` + `.zip` limpios con nombres exactos. (2 puntos) |

<br></br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Entrega tarea en plazo** | -5 | -3 | -2 | -1 | 0 |
