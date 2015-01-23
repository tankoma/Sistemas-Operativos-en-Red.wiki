1.¿Con qué herramienta crearemos usuarios en un equipos Windows que ha sido promovido a controlador de dominio?  
**DA (Directory Active) **

2.¿En que equipo de la red podrán iniciar sesión estos usuarios?  
**En los que estén en el mismo domino y autorizados**

3.Cuando tenemos promovido un equipo Windows Server a controlador de dominio, ¿podemos crear usuarios locales para iniciar sesión en el equipo?  
**Sí**

4.¿Desde dónde podemos crear grupos en el Directory Active(DA)?  
**Desde administración de usuarios y equipos**

5.¿Es necesario crear los grupos en la unidad orgranizativa en la que vienen creados los grupos integrados en el sistema?  
**Sí, ya que ahí daremos los permisos adecuados**

6.¿Cuántos grupos podemos crear en un equipo con Directory Active?  
**Ilimitado**

7.Si eliminamos un grupo de usuarios, ¿eliminamos los usuarios que pertenecen al mismo?  
**No, lo que pasará es que esos usuarios no pertenecerán al mismo grupo**

8.¿Podemos añadir grupos a otros grupos de usuarios?  
**Sí, y esto permite una administración de nivel superior**

9.¿Podemos tener creados dos grupos con el mismo nombre en dos unidades organizativas diferentes?  
**Si esta en diferente dominio sí**

 
10.¿Es obligatorio asignar una contraseña cuando se crea un usuario en Directory Active?  
**Sí, y cuando iniciemos sesión nos pedirá que la cambiemos**

11.¿Para que sirve el nombre NetBios de un usuario de DA?  
**Al nombre de usuario**

12.¿Qué ocurre si modificamos el login de un usuario de DA?  
**No puede modificarse**

13.¿Se pueden crear dos usuarios con el mismo nombre pero con distinto login?  
**No, no pueden haber dos usuarios con el mismo nombre en el mismo dominio**

14.Si una cuenta de usuario está deshabilitada, ¿este podrá inciar sesión el sistema?  
**No**

15.¿Es obligatorio configurar el servicio DNS para que los usuarios se puedan validar en el dominio?  
**Sí**

16.¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?  
**Sí, no es neceario tener relaciones de confianza**

17.¿Quienes pueden establecer relaciones de confianza entre dominios?  


18.Si montamos una relación de confianza bidireccional del D1 con el D2 y del D3, ¿qué implicaciones tendrá este proceso?  
**Nos permitirá el acceso a los recursos de los 3 dominios hasta el punto concedido al usuario por el administrador de cada dominio**
 
19.¿Cuantas plantilla de usuario se pueden crear en DA?  
**Las que consideremos oportunas**

20.Si eliminamos la plantilla de usuario con la que hemos creado otros usuarios, ¿estos se eliminarán también?  
**No, pero ya no podremos aplicar esa plantilla a los usuarios próximos**

21.¿Se puede utilizar el nombre paco\user como nombre de usuario de DA?  
**No, no podemos insertar caracteres especiales en los nombres de usuario, en este caso /**

22.¿Quienes pueden establecer delegaciones de uso y administración de dominios?  
**Usuarios en los que se tenga plena confianza**

23.Una vez realizada la delegación de control, ¿se podrá administrar un dominio desde un cliente?  
**Si es un cliente con los permisos para administrar la delegación, si, en cambio, si no tuviera confianza no podría**
