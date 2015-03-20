##Objetivo general de la aplicación

El objetivo de la aplicación es crear una agenda de contactos de Super Heroes. 
Para entrar en la aplicación después de dar de alta a un usuario, con nombre y contraseña, se accede a la agenda de Super Heroes. Asi se podrán gestionar los diferentes contactos de la agenda.

## Descarga e instalación
* Descargar el zip del repositorio master.
* Descomprimir
* En un workspace de eclipse, importar el proyecto descomprimido.
* Compilar y ejecutar el proyecto. 
* En la máquina virtual de eclipse o si se quiere, se puede instalar el apk generado en un dispositivo móvil.

##Pantalla de login y dar de alta un usuario
Nada más ejecutar la aplicación se mostrará la típica pantalla de login en que se comprobará el usuario y la contraseña. Si son correctos se accede a la pantalla principal de la aplicación. En caso contrario se notificará que la contraseña no es la correcta.

Para crear un usuario solo hace falta poner un usuario que no esté guardado y poner la contraseña, y dar al botón Entrar. A continuación si todo ha ido bien, aparecerá una notificación en la barra comunicando que el alta del usuario se ha producido de forma correcta. A partir de ese momento se podrá volver a acceder a la aplicación con el usuario y la contraseña dada de alta.

![Pantalla de login](http://ibin.co/1vVhpAPHIrix)

##Pantalla principal y gestión de usuarios
En la pantalla principal se muestra un listado con los contactos que existen actualmente en la base de datos con una foto, su nombre y su dirección. 

###Dar de alta un contacto nuevo
A través del menú de la aplicación, opción Añadir contacto, se puede dar de alta un contacto. Se mostrará una pantalla para rellenar los distintos campos que aparecen (nombre, dirección, teléfono, mail...). Los campos mail y nombre son obligatorios, el resto son optativos. Una vez concluido se pulsa aceptar. Aparecerá una notificación en la barra comunicando que el contacto se ha dado de alta de forma correcta. Seguidamente se regresará a la página principal con el nuevo contacto incluido ya. 

###Eliminar un contacto
También se puede eliminar contactos que no se quieran utilizar más. En la pantalla principal, utilizando el menú contextual sobre el elemento de la lista que se quiera eliminar. Se selecciona eliminar contacto y éste se borrará de la base de datos. 

###Visualizar contacto
También se pueden visualizar todos los datos correspondiente a un contacto: de nuevo en el menú contextual que aparece al presionar sobre el elemento que se desee hasta que aparezca el menú contextual, entonces se selecciona la opción Ver contacto y se podrán visualizar todos los datos del contacto. Para volver a la pantalla principal pulsar el botón Back.

![Mostrar contacto](http://ibin.co/1vVj9u9JOhq4)

##Acerca De
Se puede ver un vídeo descriptivo e información de la aplicación entrando desde la pantalla principal, en el menú de la aplicación, opción Acerca de. Para volver a la pantalla principal pulsar el botón back.

##Salir
Para salir de la aplicación solo se tiene que hacer back desde la pantalla principal.