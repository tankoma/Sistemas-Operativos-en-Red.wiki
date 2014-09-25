### 1-Inicio de sesión y cierre de Ubuntu Server

####1.1 Cambiar nombre equipo




####1.2 Cierre del sistema 

**halt & poweroff** --> Si deseamos apagar el equipo, podemos hacerlo de estas dos maneras

**reboot** --> Con este comando reiniciaremos el equipo.

**shutdown** --> Este comando es el más configurable a la hora de apagar e incluso reiniciar el sistema.
               
```bash
$ #Apaga el equipo inmediatamente / #Reinicia el equipo inmediatamente
$  shutdown -h now / $ shutdown -r now

$ #Apaga el equipo en X minutos /  #Reinicia el equipo en X minutos
$ shutdown -h X   / $ shutdown -r X

$ #Apaga el equipo a una hora determinada (En este caso a las 13:00)  / #Reincia el equipo a una hora 
$ shutdown -h 13:00  / $ shutdown -r 00:00 

$ #Si queremos cancelar un apagado, o un reinicio usaremos este comando
$ sudo shutdown -c

```
                             
               
              
                 

### 2-Instalación de software de red en Ubuntu Server

**OpenSSH**: Es el nombre de un protocolo y del programa que lo implementa, se utiliza normalmente para acceder remotamente a otros equipos de la red a través de TCP/IP por el puerto de comunicaciones 22. Permite manejar un euqipo remotamente mediante un intérprete de comandos.

**Samba**: Reimplementación del protocolo de compartición de archivos e impresoras de Windows. SMB y renombrado recientemente CIFS, ahora se utiliza en sistemas de UNIX. Se utiliza basicamente para que equipos Linux y Windows puedan trabajar en red con todos sus servicios de forma transparente.

**DNS**: Sistema de nombres de dominio, es un sistema de nomenclatura jerárquica para ordenadores, servicios o cualquier recurso conectado a Internet o a una red privada que asocie nombres de euqipos y dominios con direcciones IP y a la inversa.

**Print Server**: Servicio que permite hacer que un equipo sea el que administre de forma centralizada de las impresoras de una red. Además, permite administrar los trabajos de impresión que llegan a las posibles impresoras conectadas y configuradas en el servidor de impresión.


### 3-Conexión al servidor Linux por SSH

**SSH**: Es el nombre de un protocolo y del programa que lo lleva, también sirve para acceder a máquinas remotas a través de una red.Usa técnicas de cifrado que hacen que la información que viaja por el medio de comunicación vaya de manera no legible, evitando que terceras personas puedan descubrir el usuario y contraseña de la conexión lo que se escribe durante toda la sesión

**Openssh-server**: Es un conjunto de herramientas para el control remoto de los ordenadores conectados en red y la transferencia de datos entre ordenadores conectados en red, y de forma cifrada

### 4-Usuarios en Linux Server