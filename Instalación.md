Al momento de trabajar con la tarjeta principal de GPS info patch en modo desarrollador o develoment habra que preparar nuestro computador con cierta paqueteria y una que otra configuración asi que abre terminal y preparate a digitar o copiar y pegar como mejor te venga hacerlo.

En primera comenzamos realizado un clon del repositorio del proyecto de GPS Info Patch, para utilizaremos los siguientes comandos: 

`~$ git clone [enlace del repositorio]`

*como esta es una guia para desarrolladores de GPS Info Patch ellos sabran tomar el enlance de su cuenta, luego de haberles entregado acceso.

ahora nos moveremos hacia dentro de la carpeta de nuestro clon con:

`~$ cd gpsinfopatch/

Y ahora si realizaremos checkout hacia la rama de desarrollo:

`~$ git checkout develoment`

Ademas, tendras que asegurarte de tener installado php:

`~$ sudo apt-get install php`

Ya que utilizamos hasta el momento utilizamos php7.0-cli, con ello tambien sera necesario instalar el [toolchain de gcc para arm](https://launchpad.net/gcc-arm-embedded) de lo haremos por medio de ppa así que:

Ingresamos a terminal y digitamos o copias y pegas:

`~$ sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`

Ahora actualizamos repositorios:

`~$ sudo apt-get update`

Y ahora nos disponemos a instalar el toolchain propiamente con:

`~$ sudo apt-get install gcc-arm-embedded`

Uno de los programas que necesitaremos tambien instalados el Android Studio esto para el desarrollo de la aplicación.
Podemos descargarle en este link: [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html).

Realizar tambien la descarga he instalacion del SDK de nordic esto es para el control del bluetooth low energy del modulo de NRF5248 version 14.0.0 en el siguiente link: [https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF52832/nRF5-SDK-zip](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF52832/nRF5-SDK-zip).

**Consideraciones:**
Los tiempos de espera en todo este proceso pueden variar dependiendo de la conexión que se tenga disponible en ese momento.


