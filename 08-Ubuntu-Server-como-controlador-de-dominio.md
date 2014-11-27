### 1-Samba en Ubuntu Server

Gracias a este protocolo, es posible que ordenadores con diferentes SO se vean como servidores o actuen como clientes en redes de Windows.

El potencial de Samba es hacer que un equipo Linux, sea Server o Desktop, pueda funcionar como un controlador de dominio de Directorio Activo e incluso como cliente de otros dominios.

**Verifiación de la instalación samba**  
* Debemos tener instalados los paquetes **samba smbclient samba-common samba-common-bin y smbfs**  
* $ sudo dpkg -l  para comprobar los paquetes instalados  
* $ sudo service smbd stop/start  

**Análisis del fichero de configuración de Samba**

La configuración de este servicio la podemos encontrar en el directorio **/etc/samba/smb.conf** y aplicaremos los cambios que creamos oportunos para su correcto funcionamiento.

**Administración de Samba**

* Localmente desde el terminal, editando el fichero anteriormente indicado  
* Remotamente mediante un navegador, utilizaremos la herramienta SWAT, que la instalaremos así: 

$ sudo apt-get install swat  
$ sudo -s  
$ sudo passwd  
$ sudo service smbd stop
$ sudo service smbd start  

**Consultar Pág 166 y 167 para un pirmer contacto con swat** 


### 2-Ubunutu Server como controlador de dominio

En este apartado vamos a ver la configuración del Server como controlador de dominio, de tal forma que los usuarios de una red puedan conectarse al equipo a través de cliente Windows o Linux y acceder a los recursos de red compartidos y centralizados desde el servidor.

Para configurar Linux Server como controlador de dominio, veremos la pág 169 con el caso práctico 6

**Usuarios samba en un controlador de dominio**

```bash
$ sudo adduser "X"
$ sudo smbpasswd -a
$ sudo pdbedit -L
```

Paso 1: Agregaremos un usuario al sistema Linux  
Paso 2: Agregaremos una contraseña al servicio Samba  
Paso 3: Comprobaremos los usuarios en Samba



