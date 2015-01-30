1.Una vez que tenemos integrado un equipo en un dominio, ¿podemos  configurarlo para que forme solamente parte de un grupo de trabajo?  
**No, debemos elegir si queremos un grupo de trabajo o un dominio**  

2.¿Qué hay que tener en cuenta antes de integrar un cliente en un dominio?  
**Que estén dentro de la misma red**  

3.¿De que formas se pueden unir clientes Windows a un dominio con Windows Server?  
**Deberemos agregarlo al dominio del servidor y autenticarse**  

4.¿Es necesario que el cliente que se va a integrar en un dominio cuente con una dirección IP válida?  
**Sí, ya que si no tuviera una IP válida, no tendría conectividad.**

5.¿Podmeos integrar un equipo en dos dominios diferentes?  
**Si cerramos la sesión del primer dominio, podremos conectarnos a otro dominio, pero si se está conectado al dominio, no se podrán conectar a dos simultáneamente**  

6.¿Se puede iniciar sesión en modo local si el equipo cliente está unido a un dominio?  
**Sí, podemos tener un usuario independiente para entrar al equipo en modo local**  

7.¿El inicio de sesión x@x.es es u nombre de inicio de sesión valido? ¿En que tipo de cliente Windows?  
**Sí, en equipos clientes de XP**

8.Si hemos iniciado sesión en un dominio, ¿podemos iniciar una segunda sesión con otro usuario en modo local?  
**Cambiando de usuario**

9.¿Y con otro usuario del dominio?  
**No**  
 
10.¿Se puede iniciar sesión en un dominio con un usuario local del equipo?  
**Si el usuario esta vinculado al dominio, si**

11.Cuando compartimos un recurso de un controlador de dominio, ¿estamos asignando permisos sobre el mismo?  
**No**

12.¿Es cierto que los permisos sobre un recurso solamente se pueden aplicar cuando este está compartido?  
**No, podemos aplicarle permiso a un recurso sin necesidad de esta compartido**  

13¿Qué implica que un usuario tenga concedido el permiso de control total sobre un recurso del controlador de dominio?  
**Este dispondrá del control total del recurso**

14.Si un usuario tiene concedido el permiso de lectura sobre una carpeta compartida en el dominio, ¿puede crear nuevas carpetas dentro del mismo?  
**No, este solo podrá ver y leer los archivos de la carpeta**  


15¿Qué grupo por defecto tiene concedidos permisos sobre cualquier recurso del dominio?  
**El grupo TODOS**  

16.¿Puede cualquier usuario local compartir recursos del equipo cliente con los usuarios del dominio?  
**Si tiene los permisos adecuados, y está dentro del dominio, sí**  

17.¿Qué particularidad tienen los recursos compartidos cuyo nombre termina en $?  
**La carpeta no será visible en la red**  

18.¿Que recursos se dan a compartir inmediatamente después de la instalación y promoción a controlador de dominio de un equipo con Windows Server?  


19.Cuando compartimos un recurso de un cliente, ¿Qué usuarios podrán acceder a el: locales o usuarios del dominio?  