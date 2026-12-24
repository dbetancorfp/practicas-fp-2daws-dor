# UT01TE01 - Guía de estilo y prototipo de la web del Café Central

<a class="md-button md-button--primary" href="ut01te01-guia-de-estilo-y-prototipo-de-la-web-del-cafe-central.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

RA1. Planifica la creación de una interfaz web valorando y aplicando especificaciones de diseño.

### Contenido

1. Elementos del diseño: percepción visual.
2. Color, tipografía, iconos.
3. Interacción persona-ordenador.
4. Interpretación de guías de estilo. Elementos.
5. Generación de documentos y sitios web.
6. Componentes de una interfaz web.
7. Tecnologías para el diseño de documentos web.
8. Mapa de navegación. Prototipos.
9. Maquetación web. Elementos de ordenación.
10. Plantilla de diseño.

### Criterios de evaluación

- a) Se ha reconocido la importancia de la comunicación visual y sus principios básicos.
- b) Se han analizado y seleccionado los colores y tipografías adecuados para su visualización en pantalla.
- c) Se han analizado alternativas para la presentación de la información en documentos web.
- d) Se ha valorado la importancia de definir y aplicar la guía de estilo en el desarrollo de una aplicación web.
- e) Se han utilizado y valorado distintas tecnologías para el diseño de documentos web.
- f) Se han creado y utilizado plantillas de diseño.

## 2. Agrupamiento

Individual

## 3. Contexto

Rick Blaine, dueño del “Café Central” de Casablanca, quiere tener por fin su propia web: carta, noches de música en directo con Sam al piano, reservas y contacto. Antes de escribir una sola línea de código quiere ver cómo será: pide una guía de estilo, un mapa del sitio y un prototipo que pueda enseñar a sus socios.

## 4. Objetivo de la actividad

El alumno debe planificar la interfaz web del Café Central: analizar referentes, definir la guía de estilo (color, tipografía, iconos), el mapa de navegación, los wireframes, un prototipo navegable y una plantilla de diseño HTML/CSS reutilizable.

## 5. Enunciado de la actividad

Debes realizar un informe de planificación para Rick Blaine que incluya los siguientes seis apartados:

1. **Análisis de referentes (2 webs de cafeterías o restaurantes):**
   - Principios de comunicación visual (jerarquía, contraste, proximidad, alineación, repetición) con ejemplos concretos (captura o descripción precisa).
   - Principios de interacción persona-ordenador (retroalimentación, consistencia, *affordance*).
   - Cómo presentan la información y **qué alternativas de presentación** podrían mejorar la claridad (p. ej., carta en rejilla vs. lista/acordeón, reservas integradas vs. enlace externo).
   - Conclusiones aplicables al diseño del Café Central.

2. **Guía de estilo:**
   - Paleta de colores (primario, secundario, acento, fondos y texto) con códigos HEX/RGB y **comprobación de contraste** (captura o ratio de WebAIM Contrast Checker; mínimo AA para texto normal).
   - Dos tipografías de Google Fonts (una para títulos y otra para cuerpo) justificadas para su visualización en pantalla.
   - Iconografía elegida, indicando fuente y **licencia de uso**.
   - Logotipo provisional y reglas básicas de uso (tamaño mínimo, espacio de respeto y usos no permitidos).
   - **Breve justificación** de por qué definir y aplicar esta guía de estilo ahorra errores e inconsistencias durante el desarrollo web.

3. **Mapa de navegación y arquitectura de la información:**
   - Mapa del sitio con al menos cinco páginas (*Inicio*, *Carta*, *Eventos*, *Reservas*, *Contacto*).
   - Componentes de interfaz presentes en cada página (cabecera, navegación, hero, tarjetas, formularios, pie, etc.).

4. **Wireframes y prototipo navegable:**
   - Wireframes de baja fidelidad de **Inicio** y **Carta**, tanto en versión **móvil** como en **escritorio**.
   - Prototipo navegable en Figma o Penpot que conecte al menos las cinco páginas del mapa (enlace público con permisos de lectura verificados).

5. **Comparativa de tecnologías para el diseño y generación de sitios web:**
   - Tabla comparativa breve de cuatro opciones: *HTML+CSS a mano*, *CMS*, *generador de sitios estáticos* y *herramienta de prototipado*.
   - Ventajas, inconvenientes y **elección razonada** para el proyecto del Café Central.

6. **Plantilla de diseño en HTML5 y CSS:**
   - Estructura semántica común (`header`, `nav`, `main`, `footer`) y hoja de estilos externa (`styles.css`) que aplique las variables de color, tipografía y ordenación de tu guía de estilo.
   - Entregable mínimo reutilizable: un archivo **`index.html`** (Inicio) y **`carta.html`** (Carta) compartiendo la misma plantilla base y CSS, con navegación funcional entre ambos y sin errores de validación HTML/CSS.

## 6. Material proporcionado al alumnado

- Logotipo provisional y textos de la carta del Café Central (aula virtual).
- Figma o Penpot (cuenta gratuita), Google Fonts, Adobe Color o Coolors, WebAIM Contrast Checker.
- VS Code y navegador.

## 7. Entrega

- **Informe en PDF** con: portada (título, nombre, módulo y fecha), índice, contenido organizado según los 6 apartados del enunciado y bibliografía/webgrafía.
- **Carpeta del proyecto web en `.zip`** con los archivos `index.html`, `carta.html`, `styles.css` y carpeta `img/` o `assets/` (si procede). No incluyas archivos innecesarios ni capturas sueltas fuera del PDF.
- **Plazo:** antes del jueves de la sesión presencial.
- **Nombre de los ficheros:**
  - `tuNombre_Apellido1_Apellido2_UT01TE01.pdf`
  - `tuNombre_Apellido1_Apellido2_UT01TE01.zip`

## 8. Rúbrica

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| 1. Análisis de referentes (visual e IPO) | (a) Comunicación visual | No lo realiza o es incorrecto. (0,00 puntos) | Analiza solo 1 web, o enumera principios visuales sin relacionarlos con ejemplos concretos ni IPO. (0,75 puntos) | Analiza 2 webs aplicando principios visuales básicos (jerarquía, contraste, proximidad, alineación, repetición), pero con mención superficial a IPO (retroalimentación, consistencia, *affordance*) o conclusiones genéricas. (0,95 puntos) | Analiza 2 webs aplicando todos los principios visuales e IPO con ejemplos concretos (captura o descripción), aunque con alguna imprecisión o conclusiones poco aplicadas al Café Central. (1,20 puntos) | Analiza 2 webs de cafeterías/restaurantes aplicando todos los principios visuales e IPO con ejemplos concretos y conclusiones directamente transferibles al diseño del Café Central. (1,50 puntos) |
| 2. Color, tipografía e iconos | (b) Color y tipografía | No lo realiza o es incorrecto. (0,00 puntos) | Falta la comprobación de contraste, los códigos HEX/RGB, una de las dos tipografías de Google Fonts o la licencia de los iconos. (1,00 puntos) | Incluye paleta (primario, secundario, acento, fondos, texto), 2 tipografías de Google Fonts e iconos, pero con justificación escasa o algún contraste por debajo de AA sin comentar ni corregir. (1,30 puntos) | Todo lo anterior completo y correcto para pantalla (incluyendo ratio/captura de WebAIM Contrast Checker ≥ AA), con una imprecisión menor en códigos, justificación tipográfica o fuente/licencia de iconos. (1,60 puntos) | Paleta completa con códigos HEX/RGB y contraste comprobado (mínimo AA para texto normal en WebAIM); 2 Google Fonts (títulos y cuerpo) justificadas para pantalla; iconos con fuente y licencia indicadas. (2,00 puntos) |
| 3. Arquitectura y presentación de la información | (c) Alternativas de presentación | No lo realiza o es incorrecto. (0,00 puntos) | Mapa incompleto (<5 páginas), componentes sin identificar por página o sin analizar alternativas de presentación en los referentes. (0,75 puntos) | Mapa de 5 páginas coherente y componentes básicos identificados, pero sin valorar alternativas de presentación (o solo las menciona sin comparar ventajas/claridad). (0,95 puntos) | Mapa de ≥5 páginas (*Inicio*, *Carta*, *Eventos*, *Reservas*, *Contacto*) con componentes por página identificados y valoración de alternativas de presentación breve o poco concreta. (1,20 puntos) | Mapa completo y coherente (≥5 páginas) con todos los componentes de interfaz detallados por página y alternativas de presentación de la información (p. ej. rejilla vs. lista/acordeón, reservas integradas vs. externas) valoradas con criterio. (1,50 puntos) |
| 4. Guía de estilo (identidad y valor en desarrollo) | (d) Guía de estilo | No lo realiza o es incorrecto. (0,00 puntos) | Faltan varios elementos propios de la guía: logotipo provisional, sus reglas de uso o la justificación de por qué aplicar una guía de estilo. (0,75 puntos) | Integra la guía con el logotipo provisional, pero las reglas de uso (tamaño mínimo, espacio de respeto, usos no permitidos) están incompletas o la justificación sobre ahorro de errores/inconsistencias es muy breve. (0,95 puntos) | Guía cohesiva y aplicable con logotipo y sus 3 reglas básicas de uso definidas, aunque con algún detalle menor mejorable en su aplicación o en la justificación de su valor durante el desarrollo. (1,20 puntos) | Guía completa, coherente y aplicable que integra paleta, tipografía, iconos y logotipo provisional con sus 3 reglas de uso (tamaño mínimo, espacio de respeto y usos no permitidos), además de una justificación clara de cómo evita errores e inconsistencias en el desarrollo. (1,50 puntos) |
| 5. Tecnologías, wireframes y prototipo | (e) Tecnologías y prototipo | No lo realiza o es incorrecto. (0,00 puntos) | Compara menos de 4 tecnologías, faltan los wireframes en una vista (móvil o escritorio) / página (*Inicio* o *Carta*), o el enlace al prototipo es privado/roto. (0,75 puntos) | Tabla comparativa con las 4 opciones pero sin ventajas/inconvenientes claros o sin elección razonada; o bien wireframes correctos con prototipo navegable incompleto (<5 páginas conectadas). (0,95 puntos) | Tabla comparativa de las 4 opciones con elección razonada; wireframes móvil y escritorio de *Inicio* y *Carta*; prototipo en Figma/Penpot de ≥5 páginas funcional y accesible, con fallos menores de enlace o consistencia. (1,20 puntos) | Comparativa rigurosa de las 4 tecnologías (HTML+CSS a mano, CMS, generador estático y herramienta de prototipado) con ventajas, inconvenientes y elección razonada; wireframes móvil/escritorio de *Inicio* y *Carta*; prototipo navegable de ≥5 páginas accesible con permisos públicos verificados. (1,50 puntos) |
| 6. Plantilla de diseño HTML5 y CSS | (f) Plantillas de diseño | No lo realiza o es incorrecto. (0,00 puntos) | HTML sin semántica, entrega solo 1 página aislada, no usa hoja externa `styles.css` o ignora por completo la guía de estilo. (0,75 puntos) | Estructura semántica básica (`header`, `nav`, `main`, `footer`) en `index.html` y `carta.html` compartiendo `styles.css`, pero sin variables CSS, con navegación rota o con desajustes claros frente a la guía/validación. (0,95 puntos) | Plantilla semántica reutilizada en ambas páginas con navegación funcional y variables CSS que aplican la guía, presentando fallos menores de maquetación o algún aviso/error leve en la validación HTML/CSS. (1,20 puntos) | Plantilla HTML5 semántica y `styles.css` limpio con variables de color, tipografía y ordenación fieles a la guía; reutilizada en `index.html` y `carta.html` con navegación funcional entre ambas y sin errores de validación HTML/CSS. (1,50 puntos) |
| 7. Formato y entrega | Formal (Trazabilidad y formato) | No entrega o los archivos están corruptos / ilegibles. (0,00 puntos) | Faltan varios apartados formales del PDF (portada, índice o bibliografía/webgrafía), incluye capturas sueltas fuera del PDF o no entrega el `.zip`. (0,25 puntos) | Entrega PDF y `.zip`, con alguna carencia menor en portada (título, nombre, módulo, fecha), índice, bibliografía, limpieza del `.zip` o nombre de fichero. (0,35 puntos) | Todo presente (PDF con portada, índice, 6 apartados y bibliografía; `.zip` limpio con `index.html`, `carta.html`, `styles.css` y carpeta de recursos) con un detalle menor en el nombrado exacto de los ficheros. (0,40 puntos) | PDF completo (portada, índice, 6 apartados y bibliografía/webgrafía) y `.zip` limpio con los archivos requeridos; ambos nombrados exactamente `tuNombre_Apellido1_Apellido2_UT01TE01.pdf` y `.zip`. (0,50 puntos) |

<br>

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | -5 | -3 | -2 | -1 | 0 |