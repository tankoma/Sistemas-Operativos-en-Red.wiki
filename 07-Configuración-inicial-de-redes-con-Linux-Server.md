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

Todos los usuarios que vamos a gestionar en este SO son **usuarios locales** del sistema, es decir, su gestión, alta, aja y modifiación solamente afectarán al equipo en el eu estemos gestionando estos usuarios, pero no al resto de equipos de red.

Cuando damos de alta estos usuarios, podremos iniciar sesión en este equipo desde el mismo equipo físico o desde otros equipos de la red por SSH

####4.1 Alta de usuarios linux

Linux necesita siempre que un usuario se valide ante el sistema para poder trabajar en él. Cada uno de ellos ejecutará su sesión de trabajo en un terminal y realizará las tareas de administración sobre las que tenga privilegios.

El usuario que se valida en el sistema tiene que haber sido dado de alta previamente por el root o el usuario principal del equipo. Una vez creado el usuario, este podrá iniciar sesión en el ordenador de forma local y , si es el caso, en forma remota por SSH.

Podemos crear usuarios utilizando el comando **useradd**, pero no es posible personalizar nada.

####4.2 Borrado y eliminación de usuarios Linux

El borrado de usuarios, no implica nada más que la eliminación de la cuenta en sí misma y, a menos que se indique lo contrario, no elimina nada más. Para borrar usuarios, primero debemos asegurarnos de tener privilegios suficientes para realizar esta operación, igual que cuando los hemos creado.

```bash

$ sudo deluser xxxx (dónde "x" será el usuario)
$ sudo deluser -remove-all-files xxxx 
$ sudo userdel -r xxxx (Eliminamos el directorio personal de usuario)
$ sudo userdel -f xxxx (permite eliminar usuario con sesión iniciada)

```

####4.3 Modifiación de usuarios

Con los usuarios dados de alta, podemos modificar cualquiera de sus datos, como directorio personal de trabajo, shell por defecto, contraseña, etc. 
Utilizaremos el comando **usermod** con varios parámetros

```bash

$ sudo usermod -d xxx (Creará nuevo directorio de trabajo, añadiendo -m se moverán todos los archivos del home viejo al nuevo.
$ sudo usermod -e xxx (Especificaremos la fecha en la que la cuenta se expirará; AAAA-MM-DD. 
$ sudo usermod -g xxx (Cambiar ID del grupo inicial del usuario.
$ sudo usermod -u xxx (Modificar el UID del usuario).
$ sudo usermod -l xxx (Modificar el login del usuario).
$ sudo usermod -L xxx (Bloquearemos la cuenta del usuario).
$ sudo usermod -U xxx (Desbloquearemos la cuenta del usuario bloqueado).
$ sudo usermod -s ó -shell (Modificamos el shell de inicio de usuario).
```

####4.4 Gestión de contraseñas

El comando **chage** sirve para realizar una administración básica de contraseña

```bash

$ sudo chage -l xxx (Veremos datos de la cuenta)
$ sudo chage -M 60 xxx (Poner el número de días en la cual expirará la contraseña).
$ sudo chage -m 20 xxx (Días para poder cambiar la contraseña).
$ sudo chage -W 10 xxx (Aviso de cambio de contraseña en 10 días).
$ sudo chage -E 2014-12-07 (La cuenta expirará el día especificado).
```

El comando **passwd** nos permite tambien introducir la contraseña del usuario para agregar una o modificarla.

```bash

$ sudo passwd root (Asignar contraseña al root)
$ sudo passwd (El usuario que tiene la sesión iniciada se le solicitará la contraseña antigua y la nueva por duplicado.
$ sudo passwd xxx ( Cambiar la contraseña al usuario)
$ sudo passwd xxx -x 25 -w 7 -i 3 (La clave caduca a los 25 días, se avise de la caducidad a una semana y que pasados tres días sin modificar la clave se bloquee la cuenta.

```

####4.5 Gestión de grupos 

Se entiende por grupo un conjunto de usuarios o incluso otros grupos, de tal forma que todos los privilegios concedidos a ese grupo en el sistema los heredan de forma directa los usuarios o grupos que de él dependen.

Cuando damos de alta a un usuario en Linux, se le hace pertenecer a un grupo que se crea al crear el usuario y que tienen el mismo nombre del usuario.

**root**: A este grupo pertenece el usuario root y aquellos otros usuarios a los que queramos dejar que administren casi por completo el ordenador local.

**users**: Grupo general de usuarios. Normalmente los usuarios que creemos tendremos que asignarlos a este grupo.

**admin o adm**: Los invitados tienen predeterminadamente el mismo acceso que los miembros del grupo _Usuarios_, excepto la cuenta _Invitado_, que tiene mas restricciones.

**ssh**: Grupo al que pertenecerán usuarios a los que se les permita conexión remota al sistema por SSH

**dhcp**: Los usuarios que pertenezcan a este grupo podrán administrar el servicio DHCP del equipo


####4.6 Ficheros para la gestión de usuarios y grupos 

Algunos ficheros relacionados con las cuentas de usuario, contraseñas y otras credenciales son:

**/etc/passwd**:  Contiene información de cada usuario; ID, gurpo principal, descripción, shell, etc.  

**/etc/shadow**  Contiene los passwords encriptados de los usuarios cuando se emplean shadow passwords

**/etc/group**:   Contiene los grupos y los miembros de cada grupo, excepto para el gru. principal      

**/etc/skel**:   Directorio que contiene el contenido del directorio de los nuevos usuarios             
