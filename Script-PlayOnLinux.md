## Conocimientos básicos

### Que es BASH?

**NU Bash** o simplemente Bash (Bourne-again shell) es un intérprete de comandos y un lenguaje de programacion en scripts utilizado principalmenteen **GNU/Linux** y **Mac OS X**.

### Que es un scritp?

Un script es un programa o conjunto de instrucciones que se almacenan en un archivo de texto. Está compuesto por una serie de comandos que pueden ser ejecutados secuencialmente para realizar una tarea específica o una serie de tareas relacionadas.

PlayOnLinux tiene funciones avanzadas en Bash para facilitar el proceso de creación de scripts.

### Requisitos minimos para la realización de un script.

Cada script de POL debe contener este código en cada uno de ellos:


```
#!/usr/bin/env playonlinux-bash
[ "$PLAYONLINUX" = "" ] && exit 0
source "$PLAYONLINUX/lib/sources"

POL_SetupWindows_Init

POL_SetupWindows_Close
exit 0
```

`#!/usr/bin/env`: Esta linea del codigo es estandar para todos los scritps shell, esta es llamada shebangs. Indica quee el interprete debe ser buscado en la ruta de retorno del sistema.

`playonlinux-bash`: Especifica el intérprete de Bash que debe ser utilizado. En el contexto de POL, este intérprete específico puede tener configuraciones o funciones adicionales adaptadas para trabajar en el entorno de POL.

`[ "$PLAYONLINUX" = "" ] && exit 0`: Verifica que la ejecucion se realice en en el entorno de POL, de lo contrario proceda a cerrarse.

`source "$PLAYONLINUX/lib/sources"`: Carga las librerias de POL el cual contiene los comandos y funciones que se usaran en el script.

`POL_SetupWindows_Init`: Funcion que inicia la ventana de instalacion en POL.

`POL_SetupWindows_Close`: Funcion que cierra la ventana de instalacion en POL.

`exit 0`: Termina la ejecución del script. esta sera la ultima linea del script.