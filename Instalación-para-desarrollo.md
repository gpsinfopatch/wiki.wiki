Al momento de trabajar con la tarjeta principal de GPS info patch en modo desarrollador o development habra que preparar nuestro computador con cierta paqueteria y una que otra configuración asi que tendremos que abrir la terminal y prepararnos a digitar o copiar y pegar como mejor te venga hacerlo en ella. Desde ya avisamos que todo el proceso lo tenemos unicamente documentado para que trabaje con el sistema operativo GNU/Linux en esta ocasión las capturas que veras son de la distribución Linux Mint esto no quiere decir que no puedas trabajarlo en otras distribuciones como es el caso del desarrollo principal que se esta llevando acabo en Slackware. Te aconsejamos realizar todo el proceso en la carpeta home que una forma de ir sincronizados con esta documentación.

### Instalado el repositorio con GIT.
En primera si no tenemos instalado GIT habra que instalarlo, con:

`~$ sudo apt-get install git`

Ya con ello, comenzamos realizado un clon del repositorio del proyecto de GPS Info Patch, haremos uso del siguiente comando: 

`~$ git clone [enlace del repositorio]`

_Como esta es una guia para personas desarrolladoras de GPS Info Patch ellos sabran tomar el enlance de su cuenta asignada, luego de haberles entregado acceso._

Una vez clonado el repositorio nos cambiaremos al directorio del repositorio 

`~$ cd gpsinfopatch/`

El repositorio en este momento se encuentra en la rama `master`, para desarrollo necesitamos realizar `checkout` hacia la rama en `development`, de la siguiente forma:

`~$ git checkout development`

Si todo a marchado bien entonces tendras que tener algo similar a esto dentro de tu carpeta:

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/DirectorioDevelopment.png)

### PHP.
Para instalar hacemos uso del siguiente comando:

`~$ sudo apt-get install php`

La versión que tenemos que instalar es la `7.0.22` puedes verificar la versión de php intalada en terminal digitando `~$ php -v`

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/PHPversion.png)

### Software de J-Link
Para el control y programación de la tarjeta tambien necesitaremos la instalación del software de J-Link, podemos realizar la descarga de la paqueteria según la arquitectura del sistema operativo en nuestro caso tocaria el `.ded` para `64-bits` la selección y descarga la realizas en el siguiente link: [https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack), luego de ello instalas realizando doble clic sobre el archivo en el caso de linux mint.

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/SEGGER%20J-Link.png)

### Toolchaing de GCC para ARM.
Para su instalación tendremos que descargar el toolchain de GCC para ARM del siguiente link: [https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads/6-2017-q2-update](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads/6-2017-q2-update)

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/GNU%20Arm%20Embedded%20Toolchain.png)

Dicha carpeta vamos a descomprimirla en el `/home` y obtendremos el directorio `/gcc-arm-none-eabi-6-2017-q2-update`.

### SDK  de Nordic
Procedemos ahora con la descarga e instalacion de la SDK de Nordic esto es para el control propiamente del bluetooth low energy del modulo que es de la serie **NRF5248**, en el momento que se realizo el sistema se estaba haciendo uso de la version 14.2.0 su descarga la puedes realizar en el siguiente link: [https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF52832/nRF5-SDK-zip](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF52832/nRF5-SDK-zip).

En este punto archivo de extención _.zip_ que descargues tendras que descromprimirlo dentro del directorio `/Vendor` que esta ubicado en dentro del directorio del repositorio de `/gpsinfopatch` la direccion de este directorio deberia ser similar a `/home/gpsinfo/gpsinfopatch/Vendor`, luego de descomprimir no olvides de borrar el archivo con extensión _.zip_ para mantener limpio el proceso.

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/DirectorioVendor.png)

### Modificar el archivo Makefile.posix
Luego de esto habra que ir a la carpeta de gcc en el toolchain en una dirección similar a esta `/gpsinfopatch/Vendor/nRF5_SDK_14.2.0_17b948a/components/toolchain/gcc` todo dependera del directorio en el que estes trabajando cada cosa, cuando ya tengas ubicado el archivo `Makefile.posix` tendras que abrir con el editor de texto de tu preferencia en este caso estamos trabajando con vim:

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/ConfigurarMakefilePosix2.png)

Ahora, tendras que ir a tu navegador de directorios hacia donde se descomprimio anteriormente el archivo de extensión  _.zip_ del **toolchaing de GCC para ARM** e ingresas al directorio de `/gcc-arm-none-eabi-6-2017-q2-update` una vez ahi te ubicas dentro de la carpeta `/bin` y entonces copias y pegas la dirección de `/bin` en el archivo `Makefile.posix` en la primera linea donde lees `GNU_INSTALL_ROOT :=` como usamos vim haremos apretamos `i` para que nos deje insetr la  dirección exactamente un espacio despues, es importante que no olvides completar la linea de la dirección con una pleca (`/`), ya solo resta que guardes los cambios del archivo en el caso de vim le das a la tecla escape (`esc`) y escribe `:wq` y le das enter. 

### Modificación en .bashrc
Tambie tendremos que irnos al home y poner visibles los archivos ocultos, abrir con el editor de texto de tu preferencia el archivo `.bashrc` y al final del archivo escribir o pegar y guardar la siguiente linea:

`PATH=$PATH:/home/gpsinfo/gcc-arm-none-eabi-6-2017-q2-update/bin`

Si todo va bien podemos comprobar que esta modificación trabaja sin problemas estan dentro del repositorio de `/gpsinfopatch` en terminal y hacer uso de la siguiente serie de comandos:

`~$ echo $PATH`

`~$ arm-none-eabi-gdb`

Donde tendremos que visualizar algo similar a lo que ves en la imagen a continuación, de ser asi podemos digitar el comando `quit` y seguir con los siguientes procesos:

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/PATHgdb.png)

### Compilando el Makefile en datacapture_sd
Para realizar esta compilación tendras que irte al directorio de /datacapture_sd esto en terminal deberia estar dentro del repositorio de /gpsinfopatch y la dirección deberia ser /gpsinfopatch/src/datacapture_sd una vez que estes en la carpeta vamos a ejecutar el siguiente comando make. 

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/make.png)

Si haz realizado todas las configuraciones de forma adecuada tendras que comenzar a ver trabajar el proceso de compilado del Makefile, tomara algunos minutos pero no demasiados. Te dejamos una captura del incio y del final de los mensajes de compilación para que te des una idea de que todo a salido bien.
 
![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/makeCompilando1.png)

[...]

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/makeCompilando2.png)

Puede ser que si haz estado compilando el makefile con anterioridad la terminal te entregue el siguiente error: 

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/makeClean1.png)

Si esto llega a suceder basta con ejecutar el comando make clean en la terminal y entonces vuelves a tratr de ejecutar make y veras como inicia a compilar: 

![](https://raw.githubusercontent.com/gpsinfopatch/wiki/master/GPSinfoPatch/img/makeClean2.png)

### Android Studio
Uno de los programas que necesitaremos tambien instalados el Android Studio esto para el desarrollo de la aplicación.
Podemos descargarle en este link: [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html).

**Consideraciones:**
Los tiempos de espera en todo este proceso pueden variar dependiendo de la conexión que se tenga disponible en ese momento.

Estamos realizando todo el proceso de documentación utilizando el sistema operativo GNU/Linux en la distribución Linux Mint, aún asi el desarrollo principal se ha estado llevando acabo en la distribución de Slackware.


