## 1.Conocimientos básicos

### 1.1 Que es BASH?

**NU Bash** o simplemente Bash (Bourne-again shell) es un intérprete de comandos y un lenguaje de programacion en scripts utilizado principalmenteen **GNU/Linux** y **Mac OS X**.

### 1.2 Que es un scritp?

Un script es un programa o conjunto de instrucciones que se almacenan en un archivo de texto. Está compuesto por una serie de comandos que pueden ser ejecutados secuencialmente para realizar una tarea específica o una serie de tareas relacionadas.

PlayOnLinux tiene funciones avanzadas en Bash para facilitar el proceso de creación de scripts.

### 1.3 Requisitos minimos para la realización de un script.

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

### 1.4 Ejecutando el script

Antes de ejecutar su script, es necesario que guarde su script en su editor de texto
favorito con la extensión "**pol**" o "**sh**" (En este sitio usaremos la extension "**sh**" para mantener compatibilidad con la ejecucion en la terminal), luego use la función Ejecutar un script local desde el menú Herramientas de PlayOnLinux.

![image](https://github.com/user-attachments/assets/175112e5-0ea3-4f44-ace6-122d95174577)
![image](https://github.com/user-attachments/assets/e55c9766-5dee-4378-bea0-e4ffc58daca0)

### 1.5 Firma del script

PlayOnLinux utiliza firma digital (autenticación) en los scripts para certificar que los scripts han sido validados por los programadores de PlayOnLinux. Todos los scripts disponibles desde la ventana de Instalación de PlayOnLinux están validados. Cada vez que intente ejecutar un script que no haya sido validado por los scripters de PlayOnLinux, recibirá un mensaje de advertencia que le informará que el script no tiene una firma válida.

Debe hacer clic en el botón Siguiente para que PlayOnLinux le muestre la fuente del script, luego hacer clic en la casilla Acepto, antes de que pueda (finalmente) ejecutar el script.

![image](https://github.com/user-attachments/assets/1a9631fa-2038-4389-b372-a371c510eda1)
![image](https://github.com/user-attachments/assets/59d3931c-f23b-4307-b749-52914ed37723)

