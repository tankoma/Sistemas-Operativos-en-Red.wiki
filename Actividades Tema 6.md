1.**Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.**

    **Ventajas**: Gestionar el inicio de sesión de los clientes / Administrar recursos

    **Desventajas**: Si el servidor se cae, afectará a los equipos clientes de ese server.

2.**¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor en red?**
  No, solo las orientadas en versión servidor. Pero tenemos la opción de instalar los servicios de un server a una versión Desktop

3.**Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware? Indica las características**
   No.
   
   **Ubuntu Desktop**
     
     Procesador Intel™ o compatible a 200 Mhz
     
     56 Mb de RAM
    
     Tarjeta SVGA
    
     3 Gib de espacio libre en el disco duro

  **Ubuntu Server**
   
    256 MB de memoria
  
    2 Gb de espacio en HDD (Incluido swap)
 
    AMD o Intel Procesador de 64-32bits

    Incluido AMD Optaron y Intel EM64T Xeon, para versiones de 64.

4.**Que sistema de archivos utilizaremos normalmente para instalar equipos en entorno Linux?**

   Ext4 para la partición de sistema y swap apra la partición de intercambio.

5.**Si utilizamos el sistema de archivos ext4 en servidores Linux, ¿Que ventajas y desventajas encontraremos respecto al sistema de archivos ext3?**
 - Trabajar con volúmenes de hasta 1 exbibyte y ficheros de tamaño de hasta 16 TB.
 - Ext4 tiene profundidad de los subdirectorios de hasta 64.000 e incluso más
 - Permite escribir más datos de una vez, y un rendimiento superior al ext3

6.**¿De que tipo son las particiones que pueden gestionar los SO de la familia Linux?**
 Primarias, extendidas y lógicas.

7.**¿Que sistemas de archivos pueden gestionar Linux en sus particiones?**
 ext1 , ext2 , ext3 , ext4 , FAT32, NTFS y la SWAP

8.**¿Puedo instalar un SO Linux en una partición que no este activa?**
 Si que se puede, pero el sistema no arrancará. Deberemos indicar en el GRUB que sistema queremos iniciar para que   el sistema active la partición

9.**¿Se puede redimensionar particiones durante el proceso de instalación en Linux Server?**
 No, debe ser antes de la instalación

10.**¿Que diferencia existe entre instalar el SO Linux Server de forma guiada o de forma manual?**
La forma manual es mucho mas completa, ya que tu elijes todo lo que vas a querer instalar, en cambio, la guiada se te aplicarán muchas cosas por defecto, como por ejemplo, el idioma.

11.**¿Es obligatoria la partición del swap para instalar Linux Server?**
Si, ya que vas a tener un mayor rendimiento.

12.**Indica para qué se instalan los siguientes servicios durante la instalación de Linux Server. DNS, Samba, SSH y Print server**

* DNS: Asociar nombres de equipos con una IP
* Samba: Configurar el equipo como controlador de dominio. Comunicación entre sistemas Windows y Linux
* Print Server: Convertir el equipo en un servicio de impresión
* SSH: Permite conectar equipos entre sí de forma segura, para poder trabajar sin la necesidad de tener el PC delante.

13.**¿Que ocurre si durante el proceso de instalación de Linux Server instalamos un servicio que posteriormente no vamos a utilizar?**
Nada, esto no influye en el rendimiento, en todo caso, podremos desinstalarlos desde el terminal.

14.**¿Se pueden instalar posteriormente en Linux Server los servicios no instalados durante el proceso de instalación?**
Si, desde nuestro terminal podremos instalar los servicios que deseemos o mediante el TASKSEL.

15.**¿Puede el usuario root iniciar sesión directamente en el sistema?**
No



17.**¿Que ficheros es necesario retocar par a cambbiar el nombre al equipo?**
Los ficheros host y hostname

18.**¿Qué fichero es el que contiene la configuración del equipo?**
El fichero interfaces, que esta dentro de /etc/apt/interfaces

19.**¿Que dos valores son obligatorios para configurar la IP de un equipo en modo consola?**
address y netmask.

####Videos Linux

* **Particiones**:[Minuto 1:50](http://www.youtube.com/watch?v=3KkZR9ANXxk) 

* **Sistema de archivos**: [Sistema de archivos](http://www.youtube.com/watch?v=ff514r99XKs)

* **Estructura directorio**:[Estructura directorio](http://www.youtube.com/watch?v=hpEkMfQytDk)