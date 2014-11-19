### 1-Introducción a los Sistemas operativos en red.   Redes con Linux server

En Linux, tenemos dos distribuciones diferentes, pero con funcionalidades similares.

* **Linux Desktop**

* **Linux Server**

* **Clientes**: Configurados con distribuciones de SO monopuesto que se conectan y validan al servidor para poder empezar a trabajar en red. También son susceptibles de trabajar en una infraestructura de red sin validarse a un servidor e incluso pueden trabajar sin red

* **Servidor**: Configurados con distribuciones de SO en red que normalmente gestionan los usuarios en equipos clientes. Los recursos a los que los clientes tienen acceso están gestionados y administrados de forma centralizada desde el equipo servidor.

Servidores y clientes están coordinados para que todos los elementos de la red funcionen correctamente

Aquí podemos encontrar la diferencia clara entre un servidor y un cliente.
[Cliente-Servidor](https://sites.google.com/site/infor4sanandres/diferencias-entre-cliente-y-servidor)
A continuación, un video explicativo dónde tambien nos muestra la diferencia entre uno y otro
[Video Cliente-Servidor](https://www.youtube.com/watch?v=bQ_OPHasO3w)


![](http://cdn.timerime.com/cdn-4/upload/resized/120188/1339740/resized_image2_05c9e9a1b3b7a7682653f2ea2d2cd87b.jpg)

#### 1.1 Software de un sistema en red.

En el entorno red, los servidores proporcionan recursos a los clientes y el software de red del cliente permite que estos recursos estén disponibles para los equipos clientes.
Normalmente, los SO en red son sistemas multitarea, proporcionan el medio que permite a un equipo procesar más de una tarea a la vez.
Los SO en red actuales están diseñados para poder trabajar con más de un procesador. Las distribuciones de Ubuntu pueden trabajar con hasta dos procesadores de forma simultánea.

En cuanto al software de red necesario para trabajar con estos SO, tenemos que considerar:

* **El software en los clientes**: Estos sistemas vienen preparados para no tener que instalar demasiadas cosas en ellos para conectar con servidores.

* **El software en los servidores**: Los SO servidores traen incorporado todo el software necesario para que los clientes puedan conectarse y validarse a ellos, así como otro tipo de software específico para suministrar servicios a estos clientes.

En general el uso de un SO en red tiene como objetivo optimizar la utilización de recursos de una pequeña o gran red, y sobre todo realizar una gestión centralizada del software y de gran parte de los recursos hardware que se pueden gestionar en una red.
El administrador de red, a diferencia de Windows que se llamaba administrador, en Linux se llamará root.

Las características más importantes que aportan los SO en red, son las siguientes:

1. **Compartir recursos**
2. **Gestión de usuarios**
3. **Gestión de la red**

#### 1.2 Características de Linux Ubuntu Server. Versiones

Vamos a ver las características más importantes de estos SO de red, así como los requisitos hardware y software necesarios para proceder a su instalación.

Dependiendo de la RAM que tengamos en nuestro equipo, instalaremos la distribución de 32 ó 64 bits en el caso de disponer de más de 4 GB de RAM.

|Versión Linux                               | Procesador | Memoria RAM     | Disco Duro     |
|--------------------------------------------|------------|-----------------|----------------:
|Ubuntu 12.10 Desktop sin escritorio gráfico |            |512 MB en 32 bits|1 GB            |
|Ubuntu 12.10 Desktop con escritorio gráfico |  x86 (1GHz)|1 GB de 64 bits  |4 GB            |
|Ubuntu 12.10 Server                         |            |                 |12 GB           |


#### 1.3 Sistema de archivos en Linux Ubuntu Server

Como ya sabemos, los SO Linux gestionan varios tipos diferentes de sistemas de archivos, que determinan de que forma se va a gestionar la seguridad el rendimiento del propio equipo. El sistema de archivos utilizado actualmente en Ubunto es ext4.
La siguiente tabla muestra las características del sistema de archivos ext4.

![Características Sistema de archivos EXT4](http://i.gyazo.com/f07dc143b9f6abc021c227f700aa539d.png)



### 2-Instalación de Linux Ubuntu Server
1. **Seleccionamos que deseamos hacer**
![1er Paso](http://i.gyazo.com/853ac83b21d22edebe197ba40511028a.png)

2. **Aqui elejimos la ubicación donde estamos**
![2º Paso- Ubicación](http://i.gyazo.com/094d1aebd1901fc9cb9d739634b46136.png)

3. **Particionado del disco**
![Particionado del Disco](http://i.gyazo.com/46305c203c742dfe4bf72442b0302ba0.png)

4. **Instalación en curso**
![Instalación en curso](http://i.gyazo.com/0598e37bd6270d568cc32476ad67ea14.png)

5. **Elección de paquetes que deseamos instalar**
![Elección de Programas](http://i.gyazo.com/191fee99557a44ecb644cfac2a754253.png)

6. **Finalización de la instalación**
![Finalización ](http://i.gyazo.com/cd070327f2cace8087682d038a6ef73f.png)

7. **Ya estamos dentro del servidor**
![Dentro](http://i.gyazo.com/29e1bf869b7d18704a78890f1544da77.png)

### 3-Personalización del servidor Linux

**iface eth0 inet static**

**address** 192.168.1.163 (IP en la cual trabajaremos)

**netmask** 255.255.255.0

**gateway** 192.168.1.1   Puerta de enlace que emplea el router                                               

**dns-nameservers** 8.8.8.8 Dirección IP de un servidor de Internet que resuelva los nombres de dominio, en este caso, el de Google

![](http://i.gyazo.com/0416908cb4d50e5025926a4f0b06a084.png)

Después de este proceso, tendremos que reiniciar los servicios de red. Emplearemos dos comandos:
* **sudo /etc/init.d/networking stop** & **sudo /etc/init.d/networking start**

* **sudo /etc/init.d/networking restart** (Este es el menos aconsejado)

A la hora de escoger como queremos conectarnos a internet, elejiremos la opción de hacerlo directamente desde la tarjeta de red física, ya que sino, nos puede dar problemas.

### 4-Actualización del servidor

En el archivo **/etc/apt/sources.list**, encontramos los repositorios disponibles donde el sistema buscará actualizaciones y los programas para instalar.

```bash
$ sudo apt-get update: Esta orden revisa los repositorios en busca de actualizaciones.

$ sudo apt-get upgrade: Se aplica después de la orden anterior, esta instala  las actualizaciones encontradas con la orden anterior.

$ sudo-do release upgrade: Actualiza la versión del sistema operativo.

```

LAMP= http://drupalalsur.org/apuntes/como-instalar-un-servidor-lamp-en-ubuntu-1404
Samba = http://www.howtoforge.com/samba-server-ubuntu-14.04-lts