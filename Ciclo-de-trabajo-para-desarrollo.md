Para trabajar como desarrollador en la tarjeta GPS info patch necesitaras seguir una serie de pasos los cuales te describimos a continuación: 

## Conectar la tarjeta principal al computador. 
La conección al computador se realiza por medio de cualquier puerto USB en este caso necesitaras algun programador JTAG para ello. En nuestro caso estamos haciendo uso de una tarjeta de Nordic Semiconductor y un cable de JTAG el cual ira hacia el puerto JTAG de la tarjeta del GPS info patch, como podras observar en las siguientes ilustraciones: 

**img del esquema electrico con fritzing**

**fotografia del aparato conectado**

## Levantar el entorno de desarrollo en el computador. 
Los pasos a seguir que describiremos solo podras realizarlo si tienes instalado el entorno de desarrollo completo, si ya lo tienes listo es importante mencionar que el orden de los mismos es importante para que todo marche bien. 

make run_jlink
make run_gdb_server

make run_rtt
make run_gdb

monitor reset
load
continue

cancelar: ctrl+c

quitar: ctrl+d o quit

ciclo...
1- load
2- monitor reset x 2
3- continue
4- cancelar

--- modificar codigo

5- make
