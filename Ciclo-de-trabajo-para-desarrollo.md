Para trabajar como desarrollador en la tarjeta GPS info patch necesitaras seguir una serie de pasos los cuales te describimos a continuación: 

## Conectar la tarjeta principal al computador. 
La conección al computador se realiza por medio de cualquier puerto USB en este caso necesitaras algun programador JTAG para ello. En nuestro caso estamos haciendo uso de una tarjeta de Nordic Semiconductor y un cable de JTAG el cual ira hacia el puerto JTAG de la tarjeta del GPS info patch, como podras observar en las siguientes ilustraciones: 

**img del esquema electrico con fritzing**

**fotografia del aparato conectado**

## Levantar el entorno de desarrollo en el computador. 
Los pasos a seguir que describiremos solo podras realizarlo si tienes instalado el entorno de desarrollo completo, si ya lo tienes listo es importante mencionar que el orden de los mismos es importante para que todo marche bien. 

`make run_jlink`

`make run_gdb_server`

`make run_rtt`

`make run_gdb`

Los comandos ingresables en la terminal que tiene levantado `make run_gdb` son:

*** load:**
*** continue:**
*** monitor reset:**
*** ctrl+c:**
*** quit o ctrl+d:**
*** make:** 

Para reprogramar las tarjetas GPS lleva una serie de pasos para poder visualizar e interactuar con los registro que guarda en memoria, estando en `make run_gdb` tendremos que realizar en el orden que se presenta a continuación y por cada modificación que deseeamos habra que reiniciar por lo mismo le nombramos ciclo de trabajo:

1. load
1. monitor reset (es posible que sea necesario repetir este paso dos veces)
1. continue
1. cancelar
1. modificar el código según lo que se va necesitando
1. make
