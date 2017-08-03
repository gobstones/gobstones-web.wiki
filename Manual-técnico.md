# Proyectos

El proyecto consta de varios componentes:
- [gobstones-web](https://github.com/gobstones/gobstones-web) ([producción](https://gobstones.github.io/gobstones-web) - [staging](https://gobstones.github.io/gobstones-web-staging): Componente frontend del IDE, donde se ejecutan las soluciones.
- [gs-board](https://github.com/gobstones/gs-board): Componente que renderiza el tablero
- [gs-element-blockly](https://github.com/program-ar/gs-element-blockly): Componente que renderiza el editor de bloques (creado con [Blockly](https://developers.google.com/blockly/)).
- [Intérprete viejo](https://github.com/gobstones/gs-weblang-core) *(deprecado, pero a 08/2017 todavía en uso)*: Intérprete del lenguaje.
- [Intérprete nuevo](https://github.com/gobstones/gobstones-interpreter) *(nuevo, pero a 08/2017 todavía en construcción)*: Intérprete del lenguaje.

Los componentes de vista usan [Web Components](https://www.webcomponents.org/) con el framework [Polymer](https://www.polymer-project.org/) y manejan las dependencias usando [Bower](https://bower.io/).

Usamos [Travis CI](https://travis-ci.org/) como servidor de integración contínua para automatizar los deploys y/o correr tests.

Todos los proyectos están escritos en *JavaScript* ([ES6](http://es6-features.org/)), salvo el tablero que usa [CoffeeScript](http://coffeescript.org/). 

# Versión desktop
Está hecha con [Electron](https://electron.atom.io/). Hay instrucciones de cómo generar los binarios en el `README` de **gobstones-web**.



