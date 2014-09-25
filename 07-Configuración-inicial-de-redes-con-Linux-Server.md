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

### 3-Conexión al servidor Linux por SSH

**SSH**: Es el nombre de un protocolo y del programa que lo lleva, también sirve para acceder a máquinas remotas a través de una red.Usa técnicas de cifrado que hacen que la información que viaja por el medio de comunicación vaya de manera no legible, evitando que terceras personas puedan descubrir el usuario y contraseña de la conexión lo que se escribe durante toda la sesión

**Openssh-server**: Es un conjunto de herramientas para el control remoto de los ordenadores conectados en red y la transferencia de datos entre ordenadores conectados en red, y de forma cifrada

### 4-Usuarios en Linux Server