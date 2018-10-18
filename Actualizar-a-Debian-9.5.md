Los hosts corren Debian 8.

Unas ligas útiles para la actualización:
 - Oracle Java 8 en Debian Stretch: https://tecadmin.net/install-java-8-on-debian/

````
   apt-key adv --keyserver keyserver.ubuntu.com --keyserver-options http-proxy=http://patung:8080 --recv-keys EEA14886
````

 - Guía concisa de actualización: https://linuxconfig.org/how-to-upgrade-debian-8-jessie-to-debian-9-stretch
 - versión estable de HT-Condor en Debian 9: https://research.cs.wisc.edu/htcondor/instructions/debian/9/stable/


## Firmware en blades

Tras la actualización, antes de reiniciar, activar non-free en los repos para instalar

````
    sed -i 's/main/main non-free/g' /etc/apt/sources.list
    apt-get update
    apt-get install firmware-bnx2x
````
Eso o dejar en algún lado este paquete:

http://cdimage.debian.org/cdimage/unofficial/non-free/firmware/stretch/20180714/