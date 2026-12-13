# instalacion-configuracion-electron

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

**RA1.** Planifica la creación de una interfaz web valorando y aplicando especificaciones de diseño.

> Práctica preparatoria (UT0): deja listo el entorno con el que se trabajará en el resto del módulo.

### Contenido

- UT1-5. Generación de documentos y sitios web.
- UT1-7. Tecnologías para el diseño de documentos web.

### Criterios de evaluación

- e) Se han utilizado y valorado distintas tecnologías para el diseño de documentos web.

## 2. Agrupamiento

Individual. Cada alumno/a instala y configura Electron en su propio equipo.

## 3. Contexto

Una interfaz web no vive solo en el navegador. Muchas aplicaciones de escritorio que usas a diario —Visual Studio Code, Slack, Discord, Figma (versión de escritorio), Obsidian…— están hechas con **HTML, CSS y JavaScript** y empaquetadas con **[Electron](https://www.electronjs.org/es/)**.

Electron junta dos piezas:

- **Chromium**: el motor del navegador Chrome, que dibuja la interfaz (HTML + CSS) y ejecuta el JavaScript de la página.
- **Node.js**: el entorno que permite a JavaScript acceder al sistema (ficheros, ventanas, menús…).

Así, con lo que ya sabes de desarrollo web puedes crear una aplicación de escritorio para Windows, macOS y Linux. En este módulo usaremos Electron como “contenedor” para probar las interfaces que diseñemos.

## 4. Objetivo de la actividad

- Instalar y comprobar los requisitos (Node.js y npm).
- Instalar Electron en un proyecto y comprobar que funciona.
- Crear, ejecutar y entender un proyecto `Hola_mundo` con HTML + CSS + JavaScript.
- Conocer la estructura de carpetas y la función de cada fichero (proceso principal, *preload* y proceso de renderizado).

## 5. Enunciado de la actividad

> **Nota del profesor.** Todos los pasos de esta guía se han ejecutado antes de redactarla, en el equipo del docente (Zorin OS 18 / Linux, Node.js v24.19.0, npm 11.17.0, Electron v45.7.0), sobre un disco NTFS. **La instalación y el proyecto de ejemplo funcionaron sin problemas.** Solo apareció en la terminal un aviso que no impide el funcionamiento (se explica en el apartado *Problemas frecuentes*). Las capturas son de esa ejecución.

### Parte 1 — Instalar y configurar Electron

#### Paso 1. Instalar Node.js (incluye npm)

Electron se instala con **npm**, el gestor de paquetes de Node.js. Instala la versión **LTS** de Node.js:

| Sistema | Cómo instalarlo |
|---|---|
| Windows / macOS | Descarga el instalador **LTS** de <https://nodejs.org/es> y sigue el asistente (deja marcadas las opciones por defecto, incluida *Add to PATH*). |
| Linux (recomendado) | Con **nvm** (Node Version Manager), sin usar `sudo`: sigue la sección *Install & Update Script* de <https://github.com/nvm-sh/nvm>, **cierra y vuelve a abrir la terminal** y ejecuta `nvm install --lts` |

Instala también un editor de código. Recomendado: **Visual Studio Code** (<https://code.visualstudio.com/>).

#### Paso 2. Comprobar los requisitos

Abre una terminal (en Windows, *PowerShell* o la terminal integrada de VS Code) y ejecuta:

```bash
node -v
npm -v
npx -v
git --version   # opcional, para control de versiones
```

Debe aparecer un número de versión en cada línea. Si sale `command not found` / `no se reconoce como un comando`, Node.js no está instalado o no está en el `PATH`: cierra y vuelve a abrir la terminal o reinstala.

![Comprobación de requisitos](capturas/01-versiones.png)

*Captura 1. Versiones de Node.js, npm, npx y git en el equipo de prueba.*

#### Paso 3. Crear una carpeta de prueba y un `package.json`

Electron **no se instala de forma global**: se instala **dentro de cada proyecto**, como dependencia de desarrollo. Crea una carpeta de prueba y entra en ella:

```bash
mkdir prueba-electron
cd prueba-electron
npm init -y
```

`npm init -y` crea el fichero `package.json`, la “ficha” del proyecto (nombre, versión, scripts y dependencias). La opción `-y` acepta todos los valores por defecto.

#### Paso 4. Instalar Electron

```bash
npm install --save-dev electron
```

- `--save-dev` (o `-D`) lo guarda en `devDependencies`: Electron se necesita para **desarrollar y ejecutar** la app.
- Se crean la carpeta `node_modules/` (los paquetes descargados) y el fichero `package-lock.json` (versiones exactas instaladas).

#### Paso 5. Comprobar que Electron funciona

```bash
npx electron --version
```

`npx` ejecuta el Electron instalado **en ese proyecto**. La primera vez muestra `Downloading Electron binary...`: descarga el programa de Electron para tu sistema (unos 100 MB). Es normal y solo ocurre una vez por proyecto.

![Instalación de Electron](capturas/02-instalacion-electron.png)

*Captura 2. `npm init -y`, instalación de Electron y comprobación de la versión (v45.7.0).*

#### Paso 6. Configurar el proyecto para Electron

Para que un proyecto arranque con Electron basta con dos cambios en `package.json`:

1. **`main`**: el fichero que Electron ejecuta al arrancar (el *proceso principal*). Lo llamaremos `main.js`.
2. **`scripts.start`**: un atajo para lanzar la app con `npm start`.

Puedes editarlo a mano en VS Code o desde la terminal:

```bash
npm pkg set main=main.js
npm pkg set scripts.start="electron ."
```

Esta configuración es la que aplicaremos en la Parte 2. Con esto Electron queda **instalado y configurado**.

> **Atención:** no ejecutes todavía `npm start` en `prueba-electron`. Fallará con `Cannot find module '.../main.js'` porque el fichero `main.js` aún no existe: lo crearemos en la Parte 2.

La carpeta `prueba-electron` ya no hace falta. Sal de ella y bórrala:

```bash
cd ..
rm -rf prueba-electron        # Linux / macOS
# Remove-Item -Recurse -Force prueba-electron   # Windows (PowerShell)
```

> **Resultado en el equipo de prueba:** los pasos 1 a 6 se ejecutaron sin errores.

---

### Parte 2 — Proyecto `Hola_mundo`

#### Paso 1. Crear el proyecto e instalar Electron

Asegúrate de **no estar dentro de `prueba-electron`** (si no, el proyecto quedaría anidado). Sitúate en tu carpeta de trabajo del módulo y ejecuta:

```bash
mkdir Hola_mundo
cd Hola_mundo
npm init -y
npm install --save-dev electron
```

![Creación del proyecto Hola_mundo](capturas/03-hola-init.png)

*Captura 3. Creación de `Hola_mundo` e instalación de Electron.*

#### Paso 2. Configurar `package.json`

```bash
npm pkg set main=main.js
npm pkg set description="Mi primera aplicación de escritorio con Electron"
npm pkg set author="Tu nombre"
npm pkg set scripts.start="electron ."
npm pkg delete scripts.test
```

Resultado:

```json
{
  "name": "hola_mundo",
  "version": "1.0.0",
  "description": "Mi primera aplicación de escritorio con Electron",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "keywords": [],
  "author": "Tu nombre",
  "license": "ISC",
  "type": "commonjs",
  "devDependencies": {
    "electron": "^45.7.0"
  }
}
```

![package.json configurado](capturas/04-package-json.png)

*Captura 4. `package.json` con `main` y el script `start`.*

> `npm init` escribe el nombre en minúsculas (`hola_mundo`): npm no admite mayúsculas en el nombre del paquete. La carpeta sí puede llamarse `Hola_mundo`.

#### Paso 3. Crear los ficheros

Abre la carpeta en VS Code: desde la terminal con `code .` o con *Archivo → Abrir carpeta…* (en macOS, `code` solo funciona tras ejecutar en VS Code *Shell Command: Install 'code' command in PATH*). En el explorador de VS Code usa los iconos **Nuevo archivo** y **Nueva carpeta** para crear esta estructura (`node_modules/`, `package.json` y `package-lock.json` ya existen):

```text
Hola_mundo/
├── main.js
├── preload.js
└── src/
    ├── index.html
    ├── styles.css
    └── renderer.js
```

**`main.js`** — proceso principal:

```js
// main.js — Proceso principal (Node.js): crea y controla las ventanas
const { app, BrowserWindow } = require('electron');
const path = require('node:path');

function crearVentana() {
  const ventana = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      // Script que se ejecuta antes de cargar la página, con acceso seguro a Node
      preload: path.join(__dirname, 'preload.js'),
    },
  });

  // Carga la interfaz web (HTML + CSS + JS)
  ventana.loadFile(path.join(__dirname, 'src', 'index.html'));
}

// Cuando Electron termina de iniciarse, creamos la ventana
app.whenReady().then(() => {
  crearVentana();

  // macOS: reabrir una ventana al pulsar el icono del Dock si no hay ninguna
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) crearVentana();
  });
});

// Windows y Linux: cerrar la aplicación al cerrar todas las ventanas
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
```

**`preload.js`** — puente seguro:

```js
// preload.js — Puente seguro entre el proceso principal y la página web
const { contextBridge } = require('electron');

// Expone en la página el objeto window.versiones (solo lectura)
contextBridge.exposeInMainWorld('versiones', {
  node: () => process.versions.node,
  chrome: () => process.versions.chrome,
  electron: () => process.versions.electron,
});
```

**`src/index.html`** — estructura de la interfaz:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <!-- Content-Security-Policy: solo permite recursos del propio proyecto -->
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'self'">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hola mundo</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main class="tarjeta">
    <h1>¡Hola mundo desde Electron! 👋</h1>
    <p>Esta ventana es una página web (HTML + CSS + JavaScript)
       ejecutándose como aplicación de escritorio.</p>
    <p id="info">Cargando versiones…</p>
    <button id="boton" type="button">Saludar</button>
    <p id="saludo" aria-live="polite"></p>
  </main>
  <script src="renderer.js"></script>
</body>
</html>
```

**`src/styles.css`** — aspecto:

```css
/* styles.css — Aspecto de la interfaz */
:root {
  --fondo: #1e2a38;
  --tarjeta: #ffffff;
  --acento: #47848f; /* color corporativo de Electron */
}

body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  font-family: system-ui, sans-serif;
  background: var(--fondo);
}

.tarjeta {
  max-width: 34rem;
  padding: 2rem 2.5rem;
  border-radius: 1rem;
  background: var(--tarjeta);
  box-shadow: 0 10px 30px rgb(0 0 0 / 0.35);
  text-align: center;
}

h1 { color: var(--acento); }

button {
  padding: 0.6rem 1.4rem;
  border: 0;
  border-radius: 0.5rem;
  background: var(--acento);
  color: #fff;
  font-size: 1rem;
  cursor: pointer;
}

button:hover,
button:focus-visible { filter: brightness(1.15); }
```

**`src/renderer.js`** — comportamiento:

```js
// renderer.js — Lógica de la página (proceso de renderizado)
const info = document.getElementById('info');
const boton = document.getElementById('boton');
const saludo = document.getElementById('saludo');

// window.versiones viene del preload.js
info.textContent =
  `Electron v${window.versiones.electron()} · ` +
  `Chromium v${window.versiones.chrome()} · ` +
  `Node.js v${window.versiones.node()}`;

boton.addEventListener('click', () => {
  saludo.textContent = `¡Hola! Son las ${new Date().toLocaleTimeString('es-ES')}.`;
});
```

Si usas git, crea también un **`.gitignore`** para no subir los paquetes:

```text
node_modules/
out/
```

#### Paso 4. Ejecutar la aplicación

```bash
npm start
```

![npm start](capturas/06-npm-start.png)

*Captura 5. Arranque con `npm start`. La línea roja es un aviso sin importancia (ver Problemas frecuentes).*

Se abre una ventana de escritorio con la página:

![Ventana Hola mundo](capturas/10-hola-mundo-ventana.png)

*Captura 6. La aplicación `Hola_mundo` en ejecución: muestra las versiones de Electron, Chromium y Node.js.*

Pulsa **Saludar**:

![Tras pulsar Saludar](capturas/11-hola-mundo-saludar.png)

*Captura 7. El JavaScript de la página responde al clic y escribe la hora.*

Para cerrar la app, cierra la ventana (o pulsa `Ctrl + C` en la terminal). Para abrir las herramientas de desarrollo de Chromium dentro de la ventana: `Ctrl + Shift + I` (macOS: `Cmd + Opt + I`).

> **Resultado en el equipo de prueba:** la aplicación se ejecutó a la primera, sin errores. La ventana y el botón funcionan como se ve en las capturas 6 y 7.

#### Paso 5. Estructura de carpetas y código creado

![Árbol del proyecto](capturas/05-arbol.png)

*Captura 8. Ficheros del proyecto (sin `node_modules`).*

| Fichero / carpeta | Proceso | Para qué sirve |
|---|---|---|
| `package.json` | — | Ficha del proyecto. `main` indica el punto de entrada y `scripts.start` cómo arrancar. Lista las dependencias. |
| `package-lock.json` | — | Versiones exactas instaladas, para que todos tengan lo mismo. No se edita a mano. |
| `node_modules/` | — | Paquetes descargados (Electron y sus dependencias). No se entrega ni se sube a git: se regenera con `npm install`. |
| `main.js` | **Principal** (Node.js) | Arranca la app, crea la ventana (`BrowserWindow`) y gestiona su ciclo de vida (`whenReady`, `window-all-closed`, `activate`). Tiene acceso completo al sistema. |
| `preload.js` | Puente | Se ejecuta antes de cargar la página. Con `contextBridge.exposeInMainWorld` publica en la página **solo** lo que decidimos (`window.versiones`). |
| `src/index.html` | **Renderizado** (Chromium) | Estructura de la interfaz. Incluye una **Content-Security-Policy** que solo permite cargar recursos y scripts del propio proyecto. |
| `src/styles.css` | Renderizado | Aspecto visual: variables CSS, centrado con `grid`, tarjeta y botón. |
| `src/renderer.js` | Renderizado | Comportamiento de la página: lee `window.versiones` y responde al clic del botón. Es JavaScript de navegador normal. |
| `.gitignore` | — | Ficheros que git debe ignorar. |

**Cómo encajan las piezas.** Electron tiene dos tipos de proceso:

```text
            npm start  →  electron .  →  lee "main" de package.json
                                              │
                         ┌────────────────────▼────────────────────┐
                         │  PROCESO PRINCIPAL  (main.js · Node.js)  │
                         │  crea BrowserWindow, menús, ciclo de vida│
                         └────────────────────┬────────────────────┘
                                              │ carga preload.js + src/index.html
                         ┌────────────────────▼────────────────────┐
                         │  PROCESO DE RENDERIZADO  (Chromium)      │
                         │  index.html + styles.css + renderer.js   │
                         │  usa window.versiones (expuesto por      │
                         │  preload.js con contextBridge)           │
                         └─────────────────────────────────────────┘
```

- El **proceso principal** es uno solo; es Node.js y controla la aplicación.
- Cada ventana tiene su **proceso de renderizado**, que es una página web. Por seguridad, la página **no** puede usar `require` ni acceder al sistema directamente: solo ve lo que el *preload* le expone.
- Por eso separamos la interfaz en `src/` (lo que diseñaremos en el módulo: HTML, CSS, JS) del código que controla la ventana (`main.js`, `preload.js`).

#### Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `Downloading Electron binary...` al ejecutar por primera vez | Normal: descarga el programa de Electron la primera vez en cada proyecto. Necesita conexión a internet. |
| Aviso rojo `ERROR:crypto/nss_util.cc ... NSS error code: -8018` (Linux) | Aviso de Chromium sobre certificados del sistema. **No afecta** a la app. Apareció en el equipo de prueba y la app funcionó con normalidad. |
| `Error: Cannot find module '.../main.js'` | `main` de `package.json` no coincide con el nombre del fichero, `main.js` aún no existe, o no estás en la carpeta del proyecto. |
| Linux (Ubuntu 24.04 o posterior): `The SUID sandbox helper binary was found, but is not configured correctly` y la app no abre | El sistema (AppArmor) bloquea el *sandbox* de Chromium. Solo para practicar en tu equipo: `npm start -- --no-sandbox`. No apareció en el equipo de prueba. |
| Ventana en blanco | Ruta mal escrita en `loadFile` o en los `<link>`/`<script>` del HTML. Abre DevTools (`Ctrl + Shift + I`) y mira la pestaña *Console*. |
| `window.versiones is undefined` | El `preload` no se ha cargado: revisa la ruta en `webPreferences.preload`. |
| `npm` no se reconoce (Windows) | Cierra y vuelve a abrir la terminal tras instalar Node.js. En PowerShell, si bloquea scripts: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. |

### Qué tienes que entregar

Un documento PDF con:

1. Captura de tu terminal con las versiones de `node -v`, `npm -v` y `npx electron --version` (Parte 1).
2. Captura de tu `package.json` configurado (Parte 2, paso 2).
3. Captura del árbol de tu proyecto `Hola_mundo` en VS Code.
4. Captura de tu aplicación en ejecución **tras pulsar Saludar**, con tu nombre añadido en el `<h1>` (por ejemplo: `¡Hola mundo, Ana!`).
5. Una explicación breve, **con tus palabras**, de qué hace `main.js`, `preload.js` y `renderer.js`.
6. Los problemas que te hayan surgido y cómo los resolviste (o “ninguno”).

## 6. Material proporcionado al alumnado

- Esta guía.
- Documentación oficial de Electron en español: <https://www.electronjs.org/es/docs/latest/>
- Tutorial oficial “Building your First App”: <https://www.electronjs.org/docs/latest/tutorial/tutorial-first-app>
- Node.js: <https://nodejs.org/es> · nvm (Linux/macOS): <https://github.com/nvm-sh/nvm>
- Visual Studio Code: <https://code.visualstudio.com/>
- El código completo de `Hola_mundo` está en la propia guía (Parte 2, paso 3).

## 7. Entrega

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT0-A1.pdf`

## 8. Rúbrica

**Esta práctica no se evaluará.** La rúbrica sirve de autoevaluación para comprobar que tu entorno está listo.

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| Parte 1. Requisitos y Electron instalados | RA1 e) | No instala Node.js ni Electron. | Instala Node.js pero Electron no funciona. | Electron instalado; falta alguna captura. | Electron instalado y comprobado con capturas. | Todo comprobado y documentado, explicando cada comando. |
| Parte 2. `package.json` configurado | RA1 e) | No existe o no arranca. | `main` o `start` incorrectos. | Arranca con `npm start`. | Arranca y está limpio (descripción, autor). | Configurado y explicado campo a campo. |
| Parte 2. Proyecto `Hola_mundo` en ejecución | RA1 e) | No se ejecuta. | Ventana en blanco o con errores. | Se ejecuta y muestra la página. | Muestra versiones y el botón funciona. | Funciona y está personalizado (nombre, estilos). |
| Parte 2. Estructura y código explicados | RA1 e) | Sin explicación. | Explicación copiada o confusa. | Explica los ficheros principales. | Distingue proceso principal, *preload* y renderizado. | Explica además el papel de `contextBridge` y la CSP. |
| Problemas y soluciones | RA1 e) | No se indica nada. | Solo enumera errores. | Indica errores y alguna solución. | Indica errores y cómo los resolvió. | Detalla causas y soluciones contrastadas. |

<br>

|  | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | - 5 | - 3 | -2 | -1 | 0 |
