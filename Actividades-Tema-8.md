1. ¿Qué nombre recibe el servicio Samba?

smbfs

2. ¿Es necesario reiniciar el equipo cuando terminamos de instalar Samba?
Sí  

3. ¿Es necesario el paquete smbclient en el Servidor Linux?
Sí  

4. ¿Se puede administrar samba sin instalar SWAT?


5. La contraseña de root para administrar SWAT, ¿tiene que ser obligatoriamente la misma que utiliza para entrar al sistema? 

No necesariamente.

6. ¿Qué usuarios pueden hacer que un equipo Linux se convierta en controlador de dominio?

El root

7. ¿Con qué comando se establecen contraseñas para los usuarios que desean administrar SWAT?

sudo -s --> password

8. ¿De qué forma se uede adminsitrar SWAT desde otro equipo de la red?

Con el servicio SSH

9. ¿En qué ubicacion podemos encontrar el fichero de configuración smb.conf de Samba?

/etc/samba/smb.conf

10. ¿Qué indican los caracteres # y ; en el fichero smb.conf?

Las líneas que contengan estos caracteres estarán comentadas.

11. ¿Qué significa cada una de las partes de esta línea: http//localhost:901?

http: protocolo

localhost: direción IP del servidor

:901: Indicamos el puerto

12. ¿Puede cualquier usuario administrar SWAT?

No

13. ¿En que parte de SWAT podemos modificar la configuración del servidor samba?

Editando el fichero smb.conf y modificando las líneas equivalentes

14. ¿Qué significa cada uno de los siguientes parámetros? 

**workgroups**: Indicamos el nombre NetBios del dominio

**netbios name**: Indicamos el nombre NetBios del equipo, sin que coincida con el workgroup

**security**: Configuramos Samba como un server de autenticación para los usuarios dados de alta

**preferred master**: Indicamos que Samba será el controlador de dominio maestro. Estatus ALTO

**domain logons**: 

15.¿ Como se reinician los servicios de Samba?

```bash
$sudo service smbd stop
$sudo service smbd start
```

16. ¿Qué entrada de fichero smb.conf se utiliza para habilitar el inicio de sesión de usuarios en el controlador de dominio?


17. ¿Qué comando se utiliza para listar los usuarios de Samba en un equipo?

```bash
$ sudo pdbedit -L
$ sudo pbdedit -Lv
```

18. ¿Cuantas contraseñas tiene root si es usuario Linux, administra SWAT y es usuario Samba?
Una sería suficiente, pero no es lo recomendable

19. ¿ De qué forma se asigna una contraseña Samba a un usuario?

```bash
$ sudo smbpasswd -a
```

20. ¿Qué formas conoces de agregar usuarios Samba al sistema?

```bash
$ sudo adduser NOMBRE
```

21. ¿Cuántas formas conoces de administrar recursos compartidos con Samba?

1, crearemos la carpeta compartida ; $ sudo mkdir /compartidas/word 
Seguidamente le asignaremos permisos con la orden ; $ sudo chmod 777 /compartidas/word
Finalmente, reiniciaremos el servicio samba; $sudo service smbd stop /start

22. ¿Qué parametros hay que indicar para que cualquier usuario de la red pueda acceder a un recurso Samba y pueda escribir en el?

**path**=/compartidas/común
**avalible**= yes #Para que la carpeta esté disponible
**read only**= no

23. ¿Es correcto el comando $ sudo smbclient//192.168.1.0/word?

Es correcto

24. ¿Qué comando se utiliza para saber que equipos hay en la red en entorno comando?

$ sudo nmap -sP (HOST)

25. ¿Con que comando podemos conocer los recursos compartidos de un equipo en la red?


26. ¿De que forma indicamos que cualquier usuario de la red tiene acceso a un recurso compartido?

$ sudo chmod 777

27. ¿Con qué nombre verán los usuarios de la red un recurso compartido en Linux?


28. ¿En que grupo de trabajo se integran por defecto los equipos Linux?


29. ¿Se puede acceder desde un equipo Linux a un equipo Windows directamente?


30. ¿Son iguales los usuarios Linux y los usuarios Samba?

No, el usuario Linux tiene mucho más privilegio que el usuario Samba.

31. ¿De qué forma se gestionan usuarios UNIX?¿Y los usuarios Samba?


32. ¿Puede existir un usuario Samba si no existe su usuario equivalente en UNIX?

No, debes crear el usuario primero, para luego poder "unirlo" a samba.

33. ¿Con que herramienta se administran gráficamente los usuarios y recursos samba?














