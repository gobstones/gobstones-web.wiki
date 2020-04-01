*(Actualizado a Abril 2019)*

**Ver también**: [Manual técnico para usuarios](https://github.com/gobstones/gobstones-web/wiki/Manual-t%C3%A9cnico-para-usuarios) y el `README.md` de cada proyecto.

# Introducción

## Arquitectura del proyecto

El proyecto consta de varios componentes:
- [gobstones-web](https://github.com/gobstones/gobstones-web) ([producción-código](https://gobstones.github.io/gobstones-sr) - [producción-junior](https://gobstones.github.io/gobstones-jr) - [staging-código](https://gobstones.github.io/gobstones-sr-staging) - [staging-junior](https://gobstones.github.io/gobstones-jr-staging)): Componente frontend del IDE, donde se ejecutan las soluciones.
- [gs-board](https://github.com/gobstones/gs-board): Componente que renderiza el tablero.
- [gs-element-blockly](https://github.com/program-ar/gs-element-blockly): Componente que renderiza el editor de bloques (creado con [Blockly](https://developers.google.com/blockly/)).
- [gobstones-code-runner](https://github.com/gobstones/gobstones-code-runner): El botón de play (correr ejercicio) y su lógica.
- [gobstones-interpreter](https://github.com/gobstones/gobstones-interpreter): Intérprete del lenguaje.
- [gobstones-cli](https://github.com/gobstones/gobstones-cli): Herramienta de línea de comandos para ejecutar el intérprete.
- [ace-editor](https://github.com/ajaxorg/ace): Componente third party para mostrar un editor con resaltado de sintaxis. ¡Soporta la sintaxis de Gobstones!

Otros repositorios importantes:
- [gobstones-web-desktop](https://github.com/gobstones/gobstones-web-desktop): Acá se suben los binarios de la versión Desktop compilados por el servidor de integración contínua. Es un repositorio sin código, solo se usa la parte de **Releases**.
- [gobstones.github.io](https://github.com/gobstones/gobstones.github.io): Landing page del proyecto visible en https://gobstones.github.io
- [gobstones-issues](https://github.com/gobstones/gobstones-issues): Issue tracker de usuarios. Desde Gobstones Web se pueden crear issues mediante un formulario y los mismos terminan creándose en este repositorio.
- Repos con el slug gobstones-MODO-AMBIENTE: ([ejemplo](https://github.com/gobstones/gobstones-teacher-staging)): Son páginas de Github Pages que redireccionan a la versión correcta de Gobstones Web, en el modo correcto (bloques, código o teacher) para un ambiente (si no dice -staging es producción).

El resto de los repositorios de [la organización](https://github.com/gobstones) son viejos o pueden considerarse deprecados.

## Tecnologías usadas

Los componentes de vista usan [Web Components](https://www.webcomponents.org/) con el framework [Polymer](https://www.polymer-project.org/) y manejan las dependencias usando [Bower](https://bower.io/). Los deploys se hacen a [Github Pages](https://pages.github.com/).

La versión desktop de Gobstones Web está hecha con [Electron](https://electron.atom.io/).

Todos los proyectos están escritos en *JavaScript* ([ES6](http://es6-features.org/)), salvo el tablero que usa [CoffeeScript](http://coffeescript.org/).

## Manejo del proyecto

Hay dos issue trackers importantes:
- Gobstones Web (UI): https://github.com/orgs/gobstones/projects/1
- Interpreter: https://github.com/gobstones/gobstones-interpreter/issues

Usamos [Travis CI](https://travis-ci.org/github/gobstones/gobstones-web) como servidor de integración contínua para automatizar los deploys y/o correr tests.

🌟 Toda propuesta de cambio debe ser realizada mediante un pull request, en donde se discutirá la solución entre todos los mantenedores.

# Desarrollando

## Instalando el entorno

Para empezar, tenemos que tener instalado [node.js 8.17.0](https://nodejs.org/dist/latest-v8.x/). En node >= 10 no anda, así que hasta que esté solucionado el error vamos a tener que usar la 8.17.0. Al ser una versión vieja, no conviene instalarlo directamente sino mediante [nvm](https://github.com/nvm-sh/nvm), un gestor de versiones de nodejs. Si usás Windows podés usar [nvm-windows](https://github.com/coreybutler/nvm-windows).

Una vez instalado node vamos a instalar algunas dependencias necesarias:

```
npm install -g gulp-cli grunt-cli polymer-cli bower yarn
```

## Gobstones-Web (UI)

### Instalando
Para empezar, clonamos el repositorio de Gobstones Web:

```
git clone https://github.com/gobstones/gobstones-web
cd gobstones-web/
```

Luego, instalamos las dependencias del cliente con:

```bash
npm install # dependencias para desarrollo
bower install # dependencias client side
```

Al ejecutar estos comandos se crearán los directorios **node_modules/** y **app/bower_components/**. Una vez creados se podrá ejecutar:

```
gulp serve
```

...y la app estará ejecutando en http://localhost:5000 y deberías ver algo como esto:

![image](https://user-images.githubusercontent.com/1631752/78072320-4f7a3b80-7375-11ea-9860-24da93c99bf0.png)

Al modificar algún archivo, el servidor se reiniciará aplicando automáticamente los cambios.

⚠️ Algunas tecnologías utilizadas como Polymer 1.x, HTML Imports y Bower actualmente están siendo deprecadas. Se recomienda migrar a algo más reciente.

### Introducción a Polymer 1.x

La idea de Polymer es que uno pueda crear sus propios componentes (con código JS, estilos CSS y maquetado HTML) y reutilizarlo en otras partes o incluso en otras aplicaciones web.

Para hacer andar Polymer en un sitio web, agregar:
```html
<script src="bower_components/webcomponentsjs/webcomponents.min.js"></script>
<link href="bower_components/polymer/polymer.html" rel="import" />
```

Para crear un componente:
```html
<dom-module id="greeting-box">
  <template>
   <!-- Estilos -->
    <style>
      .greetingDiv {
          background-color: red;
      }
    </style>
    
    <!-- Maquetado -->
    <div class="greetingDiv">{{greeting}}</div>
  </template>
  
  <!-- Código -->
  <script>
    Polymer({
      is: "greeting-box",
      properties: {
        greeting: {
          type: String,
          value: "Hello!"
        }
      }
    });
  </script>
</dom-module>
```
Esto tiene que ir en un archivo `greeting-box.html`.

Para usar nuestro componente custom, hacemos un [HTML Import](https://developer.mozilla.org/en-US/docs/Web/Web_Components/HTML_Imports) y lo agregamos como si fuese un tag HTML más:

```html
<link rel="import" href="../../bower_components/polymer/polymer.html">
<greeting-box greeting="Hola!!"></greeting-box>
```

Consideraciones:
- No usar self-closing tags (`<greeting-box />` en vez de `<greeting-box></greeting-box>`): No va a funcionar.
- El nombre de los componentes custom siempre tiene que tener un guión (**-**). El componente del ejemplo no podría llamarse simplemente `greeting`.
- Al compilar un proyecto Polymer se suele usar un binario llamado **vulcanize** que une todos los componentes en un solo archivo para evitar que el browser haga muchos requests. Podría decirse que *vulcanize* es el *webpack* de *Polymer*™.

➡️ Para más información leer la [documentación](https://polymer-library.polymer-project.org/1.0/docs/devguide/feature-overview) y seguir los tutoriales.

### Directorios importantes

- **build/**: Archivos necesarios para la versión Desktop.
- **app/elements**: Componentes de Polymer de la aplicación, uno por carpeta. El archivo `elements.html` contiene imports para todos ellos.
- **app/images**: Imágenes
- **app/scripts**: Archivos sueltos de JS. Como los HTML imports esperan, bueno... HTML, hay varios archivos que wrappean libraries externas como `showdown.html` o `tweenjs.html`. ¡Pero también hay archivos nuestros como `stylist.html` o el directorio `loaders`!
- **app/styles**: Estilos que no pertenecen a ningún componente.

### Mapa de componentes

![select-mode](https://user-images.githubusercontent.com/1631752/78075096-48a1f780-737a-11ea-8447-a969f042bf9b.PNG)
![main-app 1](https://user-images.githubusercontent.com/1631752/78075097-493a8e00-737a-11ea-8b33-7287677c1cb9.PNG)
![main-app 2](https://user-images.githubusercontent.com/1631752/78075099-493a8e00-737a-11ea-81ab-0dd778b88fce.PNG)
![main-app 3](https://user-images.githubusercontent.com/1631752/78075092-4770ca80-737a-11ea-8fc8-226c1f9f2b49.PNG)
![main-app 4](https://user-images.githubusercontent.com/1631752/78075095-48a1f780-737a-11ea-87a8-d6c535f16f5e.PNG)

### Componentes importantes

#### gobstones-ide

El punto de entrada de la aplicación puede ser `view-blocks`, `view-code` o `view-teacher`. Luego, cada una de estos componentes renderiza un `main-app`, que se encarga de configurar el drawer y algunas cosas de layout globales, y por último dibuja un `gobstones-ide`. Este es el componente principal de la aplicación.

Acá hay cosas como:
- Los modals
- Parsers de URL
- Carga inicial de ejercicios
- Tour

#### event-bus

Los componentes de la aplicación se comunican (casi*) siempre por un event bus global definido en `window.BUS`.

Para emitir un evento se usa:
```js
window.BUS.fire("nombre-del-evento", objetoConDatosOpcional);
```

Para recibirlo, los componentes deben implementar el `BusListenerBehavior` de la siguiente forma:

```html
<link rel="import" href="{PATH_A_scripts}/behaviors/busListenerBehavior.html">
```

```js
Polymer({
  is: 'componente-que-escucha-eventos',
  behaviors: [
    Polymer.BusListenerBehavior,
    ...
  ],
  ready: function() {
    this.subscribeTo("nombre-del-evento", datosOpcionales => {
      // ...
    })
  }
});
```

*casi = A veces se usa el bus y otras variables globales que comienzan con `window.GBS_`

### Archivos importantes

#### app/scripts/loaders/loader.html

Un **Loader** es cualquier cosa que permita abrirse o guardarse dentro de Gobstones Web. Un entorno de Gobstones puede tener varios archivos como:
- Texto
- Bloques
- Tableros iniciales
- Metadata (configuración del ejercicio)
- Biblioteca del docente

Cada uno de estos lo llamamos **componente** y hay loaders para cada uno de ellos en **app/scripts/loaders/components/**.

La mayoría hereda de **TextLoader** que es una versión simplificada de **Loader** con una interfaz más simple diseñada para archivos de texto. Los componentes que sean de un solo archivo usan el mixin **SingleFileComponent**.

#### app/scripts/loaders/project{Blocks|Teacher}Loader.html

Este es un loader que representa al [proyecto](https://github.com/gobstones/gobstones-web/wiki/Manual-t%C3%A9cnico-para-usuarios#estructura-de-un-proyecto-gbp), compuesto por otros loaders. Se encarga de delegar en cada componente la tarea de armar o procesar el archivo y codificar/decodificar el archivo ZIP del proyecto.

#### app/scripts/loaders/remote/{gitHub|url}Loader.html

Puede descargar una carpeta de un repositorio GitHub / una URL cualquiera, crear un archivo ZIP ficticio y pasárselo a un **ProjectLoader** para que siga su curso de carga normal.

⚠️ Las credenciales de GitHub están hardcodeadas. Apenas exista un Backend oficial de Gobstones hay que migrarlas allí.

#### app/scripts/loaders/remote/gitHubGuideLoader.html

Sabe leer guías y [cursos](https://github.com/gobstones/gobstones-web/wiki/Manual-t%C3%A9cnico-para-usuarios#cursos) de un repositorio de GitHub y armar un listado de ejercicios.

#### app/scripts/stylist.html

Clase que maneja estilos generales del editor de tableros y los paneles deslizables. Lo más importante acá es el escalado automático del tablero al tamaño de la pantalla.

#### app/scripts/behaviors/aOnFirstLoad.html

Se llama así ¯\_(ツ)_/¯. Contiene helpers varios de JS.

## gs-board (Tablero)

### Instalando

Si instalaste el entorno para Gobstones Web, deberías tener casi todo listo. Cloná el proyecto e instalá las dependencias locales:

```
git clone https://github.com/gobstones/gs-board
cd gs-board/
npm install
bower install
```

Ahora ya podés correr el proyecto con:

```
grunt
```

...y deberías tener el servidor corriendo, **si no usás Windows** ⚠️.

Lamentablemente, el servidor de desarrollo usa comandos de Linux para arrancar. Una de las tareas pendientes es adaptarlo para que levante ahí también.

Una vez instalada la distro de Linux (?) podés modificar los archivos que quieras. No hay muchos, pero están distribuídos de una forma que no es la estándar de Polymer. Se dividen en:

- `component.json`: Nombre e imports
- `script.coffee`: Código CoffeeScript 1.x
- `style.scss`: Estilos en SASS
- `template.html`: El markup

### Dominio

Los componentes son:
-  **gs-board**: Tablero con muchas celdas
-  **gs-cell**: Celda con 4 bolitas
-  **gs-stone**: Bolita clickeable con el número adentro.
-  **key-tracker**: Detecta teclas presionadas para poder hacer CTRL+click y cambiar el cabezal.
-  **cell-dresser**: Vestidor con las vestimentas para las celdas - en realidad, no - Es un mal nombre. Es una clase que sabe detectar la regla más adecuada de la vestimenta para una celda.
- **board-demo**: Demo para desarrollo.

### Deploy

Ejecutar `grunt dist` y se generarán los archivos compilados. Estos **se commitean en el control de versiones**. Luego, crear un tag con `./tag.sh <VERSION_DESEADA>` y el script hará el script, actualizando también el wrapper en Ruby utilizado por [Mumuki](https://mumuki.io/home/).

___
🛈 ¡Todo esto también aplica para [gobstones-code-runner](https://github.com/gobstones/gobstones-code-runner)!
___

## gs-element-blockly (canvas de bloques)

### Instalando

Cloná el proyecto e instalá las dependencias locales:

```
git clone https://github.com/Program-AR/gs-element-blockly
cd gs-element-blockly/
npm install
bower install
```

Ahora ya podés correr el proyecto con:

```
polymer serve
```

### Estructura

No hay. Son tres archivos de **muchísimas** líneas de código con customizaciones de Blockly para que tenga bloques que generen código Gobstones.

En `gobstones-blocks.js` están definidos los bloques, `gobstones-language-generator.js` el generador que traduce de Bloques a código Gobstones, y en `gs-element-blockly.html` el wrapper de Polymer que interactúa con la aplicación.

Esta integración usa una sublibrary llamada [proceds-blockly](https://github.com/program-ar/proceds-blockly) que monkey-patchea Blockly para mejorar y agregar features a los bloques de Procedimientos y Funciones.

Podés aprender el resto en la [documentación](https://developers.google.com/blockly/guides/get-started/web).

### Deploy

Ejecutando `tag.sh <VERSIÓN_DESEADA>` se generará un tag y [Travis](https://travis-ci.org/program-ar/gs-element-blockly) hará el resto. "El resto" no aplica para *Gobstones Web*, solo para *Mumuki*. Es decir, que una vez creado el tag ya se puede actualizar la dependencia en *Gobstones Web*.

# FAQ

### ¿Cómo es la interfaz de gobstones-interpreter?

Lo más fácil es [probarlo en un REPL](https://github.com/gobstones/gobstones-interpreter#example-of-usage), pero también podés leer la [documentación de la interfaz](https://github.com/gobstones/gobstones-interpreter/wiki/Interfaz-para-el-desarrollo).

### ¿Para qué sirve cada dependencia de gobstones-web?

```json
{
    "iron-elements": "Elementos varios para Polymer",
    "neon-elements": "Elementos varios para Polymer",
    "page": "Ruteador",
    "paper-elements": "Elementos varios para Polymer",
    "platinum-elements": "Elementos varios para Polymer",
    "polymer": "El framework de vista",
    "ace-widget": "Wrapper del editor de texto Ace para Polymer",
    "gs-board": "Tablero de Gobstones con soporte de vestimentas",
    "lodash": "La standard library que le falta a js",
    "webcomponentsjs": "Polyfill de webcomponents v0",
    "jquery": "Library de UI",
    "jquery-ui": "Library de UI",
    "app-localize-behavior": "Localizador de strings de Polymer",
    "jszip": "Compresor y descompresor de archivos ZIP utilizados por los proyectos",
    "file-saver": "Permite guardar archivos de la misma forma en todos los browsers. No estoy seguro de que se esté usando",
    "app-router": "Ruteador de Polymer",
    "async": "Helpers para código asincrónico utilizado en los Loaders",
    "gs-element-blockly": "Editor de Blockly para bloques Gobstones",
    "showdown": "Parser de Markdown",
    "js-emoji": "Colección de emojis",
    "js-yaml": "Parser de YAML",
    "material-walkthrough": "Library para el tour inicial",
    "tweenjs": "Library de animaciones para scrollear suavemente a los errores de bloques",
    "juicy-jsoneditor": "Editor de JSON. Creo que está sin uso",
    "simplemde": "Editor de Markdown usado por Gobstones Teacher",
    "gobstones-code-runner": "Botón y lógica para correr ejercicios de Gobstones Web",
    "paper-tristate-checkbox": "Checkbox de 3 estados usado por el blocks-toolbox-selector",
    "ace-builds": "Highlighter de Gobstones para el editor de texto Ace"
  }
```

### ¿Cómo pruebo Gobstones Desktop?

En la consola podés ejecutar:
```
yarn start
```

...y se abrirá una ventana de Electron con Gobstones Web adentro, *ligeramente modificado*.

Las modificaciones son:
- En vez de `GithubGuideLoader` se usará `DesktopGuideLoader` y en vez de `GitHubLoader` o `UrlLoader` se usará `FsLoader`, que carga los ejercicios de disco en vez de por red.
- El selector de cursos (`course-selector`) tendrá una UI distinta y permitirá descargar los cursos al disco.
- Cualquier otra que en el código aparezca como `if (window.GBS_DESKTOP) ...`
- Las partes de código que dependan de node.js usan la función `window.GBS_REQUIRE(...)` y pueden incluir cualquiera de los módulos definidos en el `package.json` de la aplicación.

### ¿Cómo actualizo una dependencia?

Pedile a **bower** que la actualice (`bower update gs-board`, por ejemplo). Luego, borrá los directorios que cachean las libraries (`rm -rf .tmp dist`) y corré la aplicación de vuelta (`gulp serve`).

### ¿Cómo hago un deploy?

- Correr `gulp` a secas va a generar el sitio en la carpeta `dist/`.
- Para deployar a GitHub Pages manualmente se puede usar el script [deploy.js](https://github.com/gobstones/gobstones-web#deploying).
- Para deployar una versión Desktop manualmente se puede usar el script `release_desktop.sh` pasándole como argumento un token de GitHub.

...pero todo esto no es necesario. [Travis](https://travis-ci.org/github/gobstones/gobstones-web) se encarga de deployar a *staging* en cada push a `master`, y a *producción* cuando se crea un nuevo tag en el repositorio. Además, crea las versiones Desktop y las sube a la parte de Releases de `gobstones-web-desktop`.

### ¿Cómo funcionan la ejecución paso a paso, el resaltado de bloques y la atomicidad?

1) Se le pide a `gs-element-blockly` que genere código a partir de los bloques: `gsElementBlockly.generateCode(true);`. El `true` significa "mandámelo con regions".
2) Lo anterior devuelve algo como:
```js
/*@BEGIN_REGION@),95gMaKm~w]!oI=YevV@*/
program {
  /*@BEGIN_REGION@1Z?hy-;8RDDM=zXZT/Dy@*/
  Poner(/*@BEGIN_REGION@J4~RIna`ugqcJqueI6o$@*/Rojo/*@END_REGION@*/)
  /*@END_REGION@*/
  /*@BEGIN_REGION@FQc1]toJiq{-nGOjvmxH@*/
  Sacar(/*@BEGIN_REGION@|1OU_Nx}4:[L7awoeT8M@*/Verde/*@END_REGION@*/)
  /*@END_REGION@*/
}
/*@END_REGION@*/
```
3) Se le pide a `gobstones-code-runner` que corra ese código.
4) Este último le pide a `gobstones-interpreter` que parsee e interprete el programa. El mismo devuelve un resultado final y un array de snapshots con estados intermedios [de esta forma](https://github.com/gobstones/gobstones-interpreter/wiki/Interfaz-para-el-desarrollo#7-snapshots).
5) Por cada estado intermedio, `gobstones-code-runner` produce un `onResult(...)` (un callback pasado cuando se lo invoca por primera vez) por cada snapshot recibido (con cierto delay según la velocidad del paso a paso). De cada estado intermedio se sabe el estado del tablero y **su región**, así que con eso se puede ir resaltando cada bloque con `gsElementBlockly.highlightBlock(regionName)`.
6) Si la ejecución de un procedimiento está marcada como atómica (esto ocurre por default en la biblioteca del docente pero [se puede sobreescribir](https://github.com/gobstones/gobstones-web/wiki/Manual-t%C3%A9cnico-para-usuarios#ejecuci%C3%B3n-paso-a-paso)), algunos snapshots se omitirán en el paso a paso. Esta lógica [se encuentra acá](https://github.com/gobstones/gobstones-code-runner/blob/779af4c2e06e415009566bdd87d8e284fad69c61/components/runners/normalRunner.html#L81).