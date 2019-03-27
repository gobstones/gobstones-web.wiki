# Arquitectura general

El proyecto consta de varios componentes:
- [gobstones-web](https://github.com/gobstones/gobstones-web) ([producción-código](https://gobstones.github.io/gobstones-web) - [producción-junior](https://gobstones.github.io/gobstones-jr) - [staging-código](https://gobstones.github.io/gobstones-web-staging) - [staging-junior](https://gobstones.github.io/gobstones-jr-staging)): Componente frontend del IDE, donde se ejecutan las soluciones.
- [gs-board](https://github.com/gobstones/gs-board): Componente que renderiza el tablero.
- [gs-element-blockly](https://github.com/program-ar/gs-element-blockly): Componente que renderiza el editor de bloques (creado con [Blockly](https://developers.google.com/blockly/)).
- [gobstones-interpreter](https://github.com/gobstones/gobstones-interpreter): Intérprete del lenguaje.
- [gobstones-cli](https://github.com/gobstones/gobstones-cli): Herramienta de línea de comandos para ejecutar el intérprete.
- [gs-weblang-core](https://github.com/gobstones/gs-weblang-core) (**INTÉRPRETE VIEJO - DEPRECADO**): Intérprete del lenguaje.
- [ace-editor](https://github.com/ajaxorg/ace): Componente third party para mostrar un editor con resaltado de sintaxis. ¡Soporta la sintaxis de Gobstones!

Los componentes de vista usan [Web Components](https://www.webcomponents.org/) con el framework [Polymer](https://www.polymer-project.org/) y manejan las dependencias usando [Bower](https://bower.io/). Los deploys se hacen a [Github Pages](https://pages.github.com/).

Usamos [Travis CI](https://travis-ci.org/) como servidor de integración contínua para automatizar los deploys y/o correr tests.

Todos los proyectos están escritos en *JavaScript* ([ES6](http://es6-features.org/)), salvo el tablero que usa [CoffeeScript](http://coffeescript.org/). 

## Versión desktop
Está hecha con [Electron](https://electron.atom.io/). Hay instrucciones de cómo generar los binarios en el `README` de **gobstones-web**.

## Contribución
Toda propuesta de cambio debe ser realizada mediante un pull request, en donde se discutirá la solución entre todos los mantenedores.

# Estructura de un proyecto .gbp

Los archivos de proyecto `.gbp` son en realidad archivos zip encubiertos con el siguiente contenido: 

|Nombre de archivo|Uso|
|--------------------------|-----|
|`content.gbs` y/o `content.gbk`|Código del estudiante (texto y bloques)|
|`backpack.gbs` y/o `backpack.gbk`|Biblioteca del estudiante (texto y bloques)|
|`extra.gbs`|Biblioteca del docente|
|`meta.yml`|Configuración del proyecto|
|`assets/attires/{nombre}/config.yml`|Asociaciones de la vestimenta {nombre}|
|`assets/attires/{nombre}/*.{png-jpg}`|Imágenes de la vestimenta {nombre}|
|`assets/boards/*.gbb`|Tableros iniciales posibles| 
|`assets/solutions/{nombre}.{gbs-gbk}`|Solución al ejercicio|
|`description.md`|Consigna|

La estructura vieja posee algunas diferencias: **(DEPRECADO)**

|Nombre de archivo|Uso|
|--------------------------|-----|
|`projectName.gbs` y/o `projectName.gbjs`|Código del estudiante (texto y bloques)|
|`projectName.gbl` y/o `projectName.gbjl`|Biblioteca del estudiante (texto y bloques)|
|`projectName.gbt`|Biblioteca del docente|
|`projectName.json`|Configuración del proyecto|
|`*.gbb`|Tablero| 
|`attires/{nombre}/config.json`|Asociaciones de la vestimenta {nombre}|
|`attires/{nombre}/*.{png-jpg}`|Imágenes de la vestimenta {nombre}|
|`description.md`|Consigna|
|`image.png`|Imagen de 300x300 para portada|

## Formato *.gbs
Es código gobstones en texto plano.

## Formato *.gbk
Es una representación en XML del workspace de Blockly. Es generada automáticamente por Blockly, y suele ser dependiente de versión.

## Formato *.gbb
Representa a un tablero con el siguiente formato:
```
GBB/1.0
size 9 9
cell 0 0 Azul 0 Negro 0 Rojo 0 Verde 1
cell 1 2 Rojo 23
head 1 2
```

## Formato meta.yml
Contiene metadatos del proyecto en formato [YAML](http://www.yaml.org/start.html). Consta de las siguientes claves:

|Clave|Tipo|Descripción|
|--------------------------|-----|-----|
|`name`|**String**|Nombre del proyecto|
|`library`|**Object**|Opciones de biblioteca (ignoradas en **modo bloques**)|
|`library.visible`|**Boolean**|Mostrar botón de biblioteca|
|`source`|**Object**|Opciones de sección de código|
|`source.visible`|**Boolean**|Mostrar código por default|
|`source.percentage`|**Number**|Porcentaje de visibilidad de la sección de código|
|`board`|**Object**|Opciones de sección de tablero|
|`board.active`|**Number**|Número de tablero seleccionado por default|
|`board.initial_board_source`|`selected` o `random`|Determina el modo de selección de tablero para cada ejecución|
|`board.visible_edition`|**Boolean**|Mostrar la sección de edición|
|`board.collapse_toolbox`|**Boolean**|Mostrar inicialmente colapsada la sección de edición|
|`board.user_permissions`|**Object**|Permisos|
|`board.user_permissions.can_change_initial_board`|**Boolean**|Puede cambiar de tablero inicial, y si tiene *can_edit_board* puede agregar y quitar tableros|
|`board.user_permissions.can_change_initial_board_source`|**Boolean**|Puede cambiar la fuente de tablero inicial (random o seleccionado)|
|`board.user_permissions.can_edit_board`|**Boolean**|Puede editar el tablero inicial|
|`board.user_permissions.can_view_size_section`|**Boolean**|Puede ver la sección de tamaño *(default: true)*|
|`board.user_permissions.can_view_attire_section`|**Boolean**|Puede ver la sección de vestimentas *(default: true)*|
|`execution_speed`|**Object**|Determina la velocidad de ejecución|
|`execution_speed.active`|`low`, `medium`, `high`, `superhigh` o `instantaneous`|Velocidad de ejecución por default|
|`execution_speed.user_permissions`|**Object**|Permisos|
|`execution_speed.user_permissions.can_change_speed`|**Boolean**|Puede cambiar la velocidad de ejecución|
|`attire`|**Object**|Opciones de vestimentas|
|`attire.active`|**String**|Nombre de la vestimenta seleccionada por default|
|`attire.visible`|**Boolean**|Mostrar la vestimenta por default|
|`attire.user_permissions`|**Object**|Permisos|
|`attire.user_permissions.can_toggle_visibility`|**Boolean**|Puede mostrar u ocultar la vestimenta|
|`link`|**String**|URL de un archivo adjunto (por ejemplo, la consigna en PDF).|
|`initialDescription`|**Boolean**|Muestra o no automáticamente la descripción al iniciar *(default: true)*|
|`blocks`|**Object**|Configuración para el editor de bloques. Consultar en [gs-element-blockly](https://github.com/program-ar/gs-element-blockly)|
|`customErrors`|**Object**|Mapeo de errores custom para bloques o código|

## Formato config.yml de vestimentas
Las vestimentas constan de un conjunto de reglas que deben cumplirse para que una celda se "vista" con cierta imagen (o texto). Ejemplo: (en JSON)

```js
{
  "name": "Prueba",
  "rules": [
    { "when": { "blue": 0, "black": 0, "red": 0, "green": 0 }, "image": "Fondo.png" },
    { "when": { "blue": 0, "black": 2, "red": 0, "green": "*", "head": true }, "image": "Otra.png" },
    // exactamente dos negras, cualquier cantidad de verdes, sí o sí tiene que ser el cabezal

    { "when": { "blue": 0, "black": 2, "red": 0, "green": "*", "head": true }, "text": "hol" },
    // muestra el texto "hol" en vez de una imagen

    { "when": { "blue": "*", "black": "+", "red": 5, "green": "*", "head": false }, "image": "Más comodines.png" }
    // por lo menos una negra, cero o más azules y verdes, 5 rojas, y sí o sí tiene que *NO* ser el cabezal
  ]
}
```

## Formato *.md
Es el [Markdown](https://guides.github.com/features/mastering-markdown/) de toda la vida. Se pueden usar emojis escribiendo su identificador entre dos puntos (:) - [Lista completa](https://github.com/iamcal/js-emoji/blob/09465270019295c39f470e855e7a0788185f61c5/lib/emoji.js#L610).

Se pueden poner imágenes usando link a una imagen en base64. Para incluir imágenes que carguen rápido, puedan usarse offline y estén bien centradas, se recomienda poner el contenido en base64 directamente en el .md con `<center>![La imagen en base64](data:image/png;base64,iV...)</center>`. 
Conversor: [https://www.base64-image.de/](https://www.base64-image.de/).

Tableros gobstones pueden ser renderizados usando las vestimentas del ejercicio. Ejemplo:

```html
    <gs-board attire-src="mines">
      GBB/1.0
      size 4 3
      cell 1 2 Azul 0 Negro 1 Rojo 4 Verde 0
      cell 3 2 Azul 1 Negro 0 Rojo 5 Verde 1
      cell 3 1 Azul 1 Negro 0 Rojo 0 Verde 0
      cell 3 0 Azul 0 Negro 1 Rojo 0 Verde 0
      cell 2 2 Azul 0 Negro 0 Rojo 1 Verde 0
      cell 2 0 Azul 0 Negro 0 Rojo 0 Verde 1
      cell 2 1 Azul 0 Negro 6 Rojo 0 Verde 0
      head 2 1
    </gs-board>
```

## Formato extra.gbs
Es código Gobstones con procedimientos y funciones que aparecerán en los ejercicios como "procedimientos primitivos" y "funciones primitivas". Las mismas pueden tener atributos:
- `nonatomic`: Muestra los pasos intermedios en la ejecución paso a paso
- `tooltip`: Descripción que aparecerá al pasar el puntero por encima
- `block_name`: Nombre del bloque (sobreescribe la inferencia de nombres de bloque)
- `block_dropdown`: Datos de opciones para convertir al **único** parámetro en un dropdown
- `block_icon`: Imagen del icono del bloque en base64

### Ejemplo de atributos
```js
/*@ATTRIBUTE@tooltip@Pone una carta de cierto palo de un mazo de cartas españolas@*/
/*@ATTRIBUTE@block_name@JugarUnaDe_@*/
/*@ATTRIBUTE@block_dropdown@[("Bastos", 'Bastos'), ("Copas", 'Copas'), ("Espadas", 'Espadas'), ("Oros", 'Oros')]@*/
/*@ATTRIBUTE@block_icon@data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAoAAAAFACAYA... etc etc etc@*/
procedure PonerCartaDe_(palo) {
  // ...
}
```

### Inferencia de nombres de bloque
Para los procedimientos que no tengan el atributo `block_name`, se generará un nombre convirtiendo de **camelCase** a lenguaje natural. Por ejemplo, `procedure UnProcedimientoDelDocente() {}` generará el nombre de bloque `Un procedimiento del docente`.

### Agujeros para argumentos
En los nombres de bloque se pueden poner guiones bajos (`_`) para representar los argumentos. Los bloques de llamadas a procedimientos/funciones usarán notación infija, y nombres como `Poner_BolitasDeColor_` se traducirán en bloques de llamada como:
![screenshot2](data:image/png;base64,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)

### Bloques invisibles (auxiliares)
Si el nombre del procedimiento/función comienza con `Aux`\`aux`, no será visible para el alumno.

# Ejecución paso a paso
En la ejecución paso a paso las acciones del docente son atómicas, mientras que las del alumno no. Para alterar este comportamiento, se pueden usar los atributos `atomic` y `nonatomic`.

## Ejemplo en Gobstones SR
```js
procedure Poner3Normal(color) {
    repeat (3) { Poner(color) }
}

/*@ATTRIBUTE@atomic@*/
procedure Poner3Atomico(color) {
    Poner3Normal(color)
}

program {
    Poner3Normal(Verde)
    Poner3Atomico(Rojo)
}
```

## Ejemplo en Gobstones JR

```
<xml xmlns="http://www.w3.org/1999/xhtml"><variables></variables><block type="procedures_defnoreturn" id="K,vh!c_c,[5aAu][1N.(" x="316" y="27"><mutation isatomic="false"><arg name="color"></arg></mutation><field name="NAME">Poner3Normal</field><field name="ARG0">color</field><statement name="STACK"><block type="RepeticionSimple" id="9CG{4csXQe[W8bjqx.1J"><value name="count"><block type="math_number" id="6W7p$25K7B5H{8a.P~9o"><field name="NUM">3</field></block></value><statement name="block"><block type="Poner" id="$^%dtY8oN2o1tX;8/_!!"><value name="COLOR"><block type="variables_get" id="KpudN.sX#-B9/bv*X-YN"><mutation var="color" parent="K,vh!c_c,[5aAu][1N.("></mutation></block></value></block></statement></block></statement></block><block type="procedures_defnoreturn" id="s^tuL.~JeTwtfftwrH~a" x="325" y="210"><mutation isatomic="true"><arg name="color"></arg></mutation><field name="NAME">Poner3Atomico</field><field name="ARG0">color</field><statement name="STACK"><block type="procedures_callnoreturn" id="8oYVMe+Beps0PQ_dPi1E"><mutation name="Poner3Normal"><arg name="color"></arg></mutation><value name="ARG0"><block type="variables_get" id="v5smtPSGsJF/*kkUO6%#"><mutation var="color" parent="s^tuL.~JeTwtfftwrH~a"></mutation></block></value></block></statement></block><block type="Program" id="Phen~Gn:!??zS;Na`a$!" deletable="false" x="114" y="354"><mutation timestamp="1548369380888"></mutation><statement name="program"><block type="procedures_callnoreturn" id="/wxIJpk*e.(kZP+#j13L"><mutation name="Poner3Normal"><arg name="color"></arg></mutation><value name="ARG0"><block type="ColorSelector" id="$D=kRH,MlQ]n06%}+2Q!"><field name="ColorDropdown">Rojo</field></block></value><next><block type="procedures_callnoreturn" id="B.Pw(I{vdaVxd/EoonQa"><mutation name="Poner3Atomico"><arg name="color"></arg></mutation><value name="ARG0"><block type="ColorSelector" id="yp2c8in{}Oe+J^3B212f"><field name="ColorDropdown">Verde</field></block></value><next><block type="procedures_callnoreturn" id="!(FLw1ThEvoI.2[=!][t"><mutation name="Poner3Atomico"><arg name="color"></arg></mutation><value name="ARG0"><block type="ColorSelector" id="18tG*#!9WLI;/[-?wNpW"><field name="ColorDropdown">Negro</field></block></value></block></next></block></next></block></statement></block></xml>
```

En Gobstones JR, se puede convertir cualquier procedimiento en atómico haciendo botón derecho en la definición de un procedimiento, y activando o desactivando la opción **Mostrar paso a paso**.

# Bloques disponibles
Hay una lista de bloques disponibles en el siguiente link:

https://github.com/Program-AR/gs-element-blockly/blob/dev/gs-element-blockly.html#L38

## Bloques ocultos
Los siguientes bloques no se encuentran visibles por defecto:

- `DefinicionDeFuncionSimpleDeclarativa`
- `DefinicionDeFuncionSimpleConParametrosDeclarativa`
- `DefinicionDeFuncionDeclarativa`

Se pueden activar usando el atributo `blocks.defaultToolbox` de `meta.yml`.

# Mapeo de errores custom
En el campo `customErrors` de `meta.yml` se pueden transformar errores. Ejemplo:

```yml
  # Lista de transformaciones de errores...
  # Para ver los valores posibles de "block", "error", y los argumentos ("args") entregados por el intérprete, provocar un error y mirar el log en la consola del Chrome. Se puede interactuar con ellos usando el identificador lastError.
  - when:
      block: # (obligatorio) (lista, o string con nombre de bloque, o "*") bloques a los que afecta esta regla
        - Poner
      error: primitive-argument-type-mismatch # (obligatorio) # (lista, o string con código de error, o "*") errores que estamos queriendo capturar
      condition: args[4].typeName === "Dir" # (opcional) condición que tienen que cumplir los argumentos del error para que la regla se ejecute
    transform: args[4] = args[4].toString().replace("Dir:", "") # (opcional) transformación a ejecutar sobre los argumentos del error
    message: Poner recibió un <%=arg4%>, ¡¡cómo le vas a mandar una dirección al Poner!! # (obligatorio) mensaje de error a mostrar, soporta interpolar los argumentos del error (<%=arg0%>, <%=arg1%>, <%=arg2%>, etc
  - when:
      block: RepeticionCondicional
      error: primitive-argument-type-mismatch
    message: Todo mal, el repetir hasta espera una condición, pero le llegó un <%=arg4%>
  - when:
      block: AlternativaSimple
      error: "*"
    message: El if pinchó!!! completalo bien
```

# Cursos

Un curso es un repositorio de GitHub con un `guides.json`. Los cursos pueden tener defaults en la carpeta `assets` que luego los ejercicios pueden heredar. Ejemplo:

- https://github.com/gobstones/demo-herencia-cursos/tree/master/assets
- https://github.com/gobstones/demo-herencia-cursos/blob/master/Unidades/0.Repaso/0.Demo%20de%20defaults/meta.yml#L24

El archivo `guides.json` contiene un array de guías. Cada guía es un objeto:
```json
{
  "name": "Nombre de la guía",
  "repo": "usuario/repositorio",
  "homeLink": "http://link.com/alManualDeLaGuía",
  "exercises": [
    {
      "id": "2.1.1",
      "name": "Simulando repartir caramelos",
      "path": "Proyectos/Cap.2/Simulando repartir caramelos"
    }
  ]
}
```