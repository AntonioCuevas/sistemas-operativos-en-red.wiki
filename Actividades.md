#ÍNDICE
[Tema 1](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-1)  
[Tema 2](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-2)  
[Tema 3](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-3)  
[Tema 4](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-4)  
[Tema 5](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-5)    
[Tema 6](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-6)  
[Tema 7](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-7)  
[Tema 8](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#actividades-tema-8)  

##Actividades Tema 1

**1. Indica al menos dos desventajas de la utilización de equipos en un red con o sin servidor**  

Con servidor que tienes un ordenador que gestiona todos los datos y los usuarios de una red y sin el servidor no hay nadie que lo haga.

**2. ¿Cuantos servicios necesita un SO como mínimo para ser servidor?** 
 
Gestión de usuarios, compartición de recursos y seguridad.  

**3. Indica al menos dos SO en entorno cliente y dos en entorno servidor.** 

sistemas operativos en entorno cliente:  

– Windows XP  
  
– Windows 7  

sistemas operativos en entorno servidor:  

– Windows server 2003  

– Ubuntu server  

**4. ¿Cuantos equipos puedo integrar en una red local con o sin servidor?**  

– Clase A -  
Numero de Direcciones Locales 16.777.216  

– Clase B -  
Numero de Direcciones Locales 65.536   

– Clase C -  
Numero de Direcciones Locales 256  
 
**5. ¿Se puede instalar Windows 2008 R2 Server en cualquier tipo de hardware? Indica los requerimientos minimos de instalación para este sistema operativo.**  

Si que se puede instalar en cualquier hardware, los requerimientos son:

![](http://i.gyazo.com/5e7714afab3409d1dc65d910bc4126d3.png)

**6. ¿Qué sistema de archivos utilizaremos normalmente para instalar equipo en entorno Windows Server?**  

En los viejos FAT, pero en los nuevos usaremos NTFS.  

**7. Si utilizamos el sistema de archivos FAT en servidores Windows, ¿qué ventajas y desventajas encontraremos respecto del sistema de archivos NTFS?** 

Ventajas:  
Que el FAT al formatearlo, pierde menos capacidad que el NTFS
Desventajas:  
El disco duro se divide en bloques y es limitado

**8. ¿De qué tipo son las particiones que pueden gestionar los SO de la familia Server de Windows?** 

Las primarias, la mas importante, es donde se instala el sistema operativo, las extendidas, es una partición de almacenamiento, las unidades lógicas.  

**9. ¿Puedo instalar un SO en una partición que no esta activa?**  

Si, siempre y cuando tengamos en la partición activa un gestor de arranque de particiones, como grub.  

**10. ¿Se pueden redimensionar particiones durante el proceso de instalación en Windows Server? Indica si es el caso, en que versión se puede realizar esta operación.**  

En windows server 2008 si, se puede redimensionar; en windows server 2003, no se puede redimensionar, solo borrar y crear.  

**11. ¿Se puede instalar Windows 2008 R2 Server en particiones de tipo FAT32?**  

Si que se pueden instalar en particiones de tipo FAT32  

**12. Indica que servicios o funciones están instalados en Windows 2008 R2 server al terminar la instalacion del SO.**  

![](http://i.gyazo.com/109bc9a8c335f804552e092ccd4888ae.png)


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

#Actividades Tema 2

**1. ¿Todas las versiones de Windows pueden trabajar en varias plataformas hardware?**  

Si que pueden

**2. ¿Cuál es la característica que determina la potabilidad de estos SO?**  

La multitarea real

**3. ¿Se puede iniciar Windows Server en modo seguro?**  

Si, pulsando f8 antes de que se cargue el sistema operativo, saldrán una serie de características de recuperación del sistema. Entre ellas se encontrará modo seguro

**4. Si suspendemos el equipo y se corta el suministro de corriente eléctrico, ¿qué ocurre en el sistema?**  

Que cuando lo inicias, arranca en modo seguro para resolver los fallos

**5. ¿Es lo mismo un dominio que el Directorio Activo o Active Directory?**  

Si que es lo mismo lo único que esta en ingles

**6. ¿Un grupo se considera unidad organizativa?**  

No se considera una unidad organizativa esta compuesta por un conjunto de objetos o unidades organizatovas y un grupo es un conjunto de objeto del mismo tipo

**7. Pon un ejemplo de un nombre completo de dominio.**  

tamefoantonio.com

**8. ¿Es lo mismo un bosque que un árbol?**  

No es lo mismo, un árbol es un conjunto de dominios y una bosque es un conjunto de arboles de dominio.

**9. ¿Cuándo se crea el dominio raíz en una organización?**  

Cuando se crea el directorio activo, ya que tienes que crear dicho dominio raíz

**10. ¿Quién contiene la configuración del bosque?**  

El directorio activo o Active Directory

**11. Cuando agregamos nuevos dominios, ¿qué tipo de elemento añadimos a la infraestructura de DA?**  

Agregamos subdorminios

**12. Para crear una nueva estructura de dominio, ¿qué pasos tenemos que seguir?**  

Ejecutamos el dcpromo, creamos un dominio nuevo en un bosque nuevo

**13. ¿Se puede instalar un controlador de dominio adicional a un controlador de dominio principal?**  

Añadiendo subdominios

**14. ¿Y un controlador de dominio adicional para un bosque?**  

Añadiendo nuevos arboles al bosque

**15. ¿Qué tipos de objetos se manejas normalmente en DA?**  

Usuarios globales, Grupos, Equipos, Unidades organizativas

**16. ¿De qué forma se reconoce cada objeto en el sistema?**  



**17. ¿Qué tipos de usuarios podemos administrar desde la herramienta Administración de equipos?**  

Los usuarios globales si tenemos instalado el directorio activo

**18. ¿Es necesario configurar el servicio DNS para dar de alta un controlador de dominio en Windows Server?**  

Si que hay que configurarlo.


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

#Actividades Tema 3

**1. ¿Con qué herramienta crearemos usuarios en un equipo Windows Server que ha sido promovido a controlador de dominio?**  

Con herramientas administrativas

**2. ¿En qué equipo de la red podrán iniciar sesión estos usuarios?**  

En el equipo local

**3. Cuando tenemos promovido un equipo de Windows Server a controlador de dominio, ¿Podemos crear usuarios locales para iniciar sesión en el equipo?**  

No, solo globales que también podrán entrar en el equipo

**4. ¿Desde donde podemos crear grupos en el Directorio Activo?**  

En la herramienta Usuarios y grupos

**5. ¿Es necesario crear los grupos en la unidad organizativa en la que vienen creados los grupos integrados en el sistema?**  

No

**6. ¿Cuántos grupos podemos crear en un equipo con Directorio activo?**  

Los que queramos

**7. Si eliminamos un grupo de usuarios, ¿eliminamos los usuarios que pertenecen al mismo?**  

No, solo eliminamos el grupo los usuarios permanecen

**8. ¿Podemos añadir grupos a otros grupos de usuarios?**  

Si que podemos

**9. ¿Podemos tener creados dos grupos con el mismo nombre en dos unidades organizativas diferentes?**  

No puede haber dos grupos con el mismo nombre

**10. ¿Es obligatorio asignar una contraseña cuando se crea un usuario de Directorio Activo?**  

Si que es obligatorio

**11. ¿Para que sirve el nombre NetBios de un usuario de Directorio Activo?**  

Para identificarse

**12. ¿Qué ocurre si modificamos el login de un usuario de Directorio Activo?**  

Que se cambiara el nombre con el que iniciamos sesión

**13. ¿Se pueden crear dos usuarios con el mismo nombre pero con distinto login?**  

No pueden tener el mismo nombre

**14. Si una cuenta de usuario está deshabilitada, ¿este podrá iniciar sesión en el sistema?** 

No, tiene que estar habilitada

**15. ¿Es obligatorio configurar el servicio DNS para que los usuarios se puedan en validar el dominio?**  

No es necesario

**16. ¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?**  

Si que es necesario

**17. ¿Quiénes pueden establecer relaciones de confianza entre dominios?**  

Los administradores

**18. Si montamos ha relación de confianza bidireccional del dominio1 con el dominio2 y del dominio3, ¿qué implicaciones tendrá este proceso?**  



 **19. ¿Cuántas plantillas de usuario se pueden crear en Directorio Activo?**  

Las que queramos

**20. Si eliminamos la plantilla de usuario con la que hemos creado otros usuarios, ¿estos se eliminán también?**  

Los usuarios no se eliminan solo se elimina la plantilla que queramos

**21. ¿Se puede utilizar el nombre paco\user como nombre de usuario de Directorio Activo?**  

No

**22. ¿Quienes pueden establecer delegaciones de uso y administración de dominios?**  

Los administradores de la red

**23. Una vez realizada la delegación de control, ¿se podrá administrar un dominio desde un cliente?**  

Si, si tienes permisos de administrador


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

#Actividades Tema 4

**1. Una vez que tenemos integrado un equipo en un dominio, ¿podemos configurarlo para que forme solamente aparte un grupo de trabajo?**  

No, cuando está integrado en un dominio, no se puede formar parte de un grupo de trabajo

**2. ¿Qué hay que tener en cuenta antes de integrar un cliente en un dominio?**  

El nombre de cada equipo de la misma red física tiene que ser diferente
La dirección ip de cada equipo no debe coincidir
La máscara de subred de los equipos en una misma red física debe ser la misma

**3. ¿De qué formas se pueden unir clientes Windows a un dominio con Windows Server?**  

En mi equipo, en cambiar nombre, hay te sale la opción de dominio.

**4. ¿Es necesario que el clientes que se va a integrar en un dominio cuente con una dirección IP válida?**  

Si que es necesario

**5. ¿Podemos integrar un equipo en dos dominios diferentes?**  

Si, teniendo usuario en cada dominio

**6. ¿Se puede iniciar sesión en modo local si el equipo cliente está unido a un dominio?**  

Si que se puede

**7. ¿El inicio de sesion yaiza@midominio.es es un nombre de inicio de sesión válido?¿En que tipo de cliente Windows?** 

Si que es un inicio de sesión, se usa en Windows XP, Vista y 7

**8. Si hemos iniciado sesión en un dominio, podemos iniciar una segunda sesión con otro usuario en modo local?**  

No, con un cliente solo podemos iniciar una sesión

**9. ¿Y con otro usuario del dominio?**  

No, solo se puede tener una sesión inciada

**10. ¿Se puede iniciar sesión en un dominio con un usuario local del equipo?**  

No, porque primero tiene que estar creado en el dominio

**11. Cuando compartimos un recurso de un controlador de dominio, ¿estamos asignando permisos sobre el mismo?**

No

**12. ¿Es cierto que los permisos sobre un recurso solamente se pueden aplicar cuando este está compartido?**  

No, se pueden asignar en cualquier momento

**13. ¿Qué implica que un usuario tenga concedido el permiso de control total sobre un recurso del controlador de dominio?**  

Que puede modificar todo lo que el quiera

**14. Si un usuario tiene concedido el permiso de lectura sobre una carpeta compartida en el dominio, ¿puede crear nuevas carpetas dentro del mismo?**  

No, únicamente puede ver lo que hay dentro de la carpeta

**15. ¿Qué grupo por defecto tiene concedidos permisos sobre cualquier recurso del dominio?**  

Administradores

**16. ¿Puede cualquier usuario local compartir recursos del equipo cliente con los usuarios del dominio?**  

No

**17. ¿Qué particularidad tiene los recursos compartidos cuyo nombre termina en $?**  

Que no pueden ser vistos en red

**18. ¿Qué recursos se dan a compartir inmediatamente después de la instalación y promoción a controlador de dominio de un equipo con Windows Server?**  



**19. Cuando compartimos un recuso de un cliente. ¿qué usuarios podrán acceder a él: locales o usuarios del dominio?**  

Si ha sido compartido desde el dominio solo los usuario del dominio podrán acceder a el pero si ha sido compartido desde local solo los usuarios locales


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

#Actividades Tema 5

**1. ¿Se pueden asignar perfiles móviles a todos los usuarios del dominio?**  

Si que se puede

**2. ¿Se pueden asignar perfiles móviles a usuarios locales de un cliente Windows integrado en un dominio?**  

No, porque los usuarios locales solo se pueden usar en ese equipo

**3. ¿Dónde se guardan los perfiles móviles de usuario, en equipo cliente o en el servidor?**  

En el servidor

**4. ¿Qué indica la variable de entorno %username%?**  

Que se sustituye por el nombre de usuario. Indicará el nombre con el que se creará el perfil dentro de la carpeta Perfiles

**5. ¿Qué tipo de memoria es la que conviene optimizar en su sistema con Windows Server?**  

La memoria Virtual

**6. ¿Se puede modificar la ubicación del archivo de paginación en Windwos Server?**  

Si que se puede modificar

**7. ¿En qué disco es conveniente ubicar el archivo de paginación de Windows Server?**  

En el más rapido

**8. ¿Qué usuarios pueden administrar la gestión de cuotas de disco?**  

Los administradores

**9. ¿Cuánto espacio de disco puede utilizar cualquier usuario del dominio sobre un recurso compartido que está en el controlador de dominio?**  

Tanto como disponga el dominio

**10. ¿De qué forma podemos saber cuándo un usuario ha excedido la cuota de disco que tiene asignada?**  

Cuando aparezca el limite que le hemos asigando

**11. Si un usuario tiene acceso a dos carpetas del controlador de dominio y tiene una cuota de disco de 1MB, ¿cuánta información podrá almacenar en cada carpeta?**  

0,5MB en cada carpeta

**12. ¿De qué formas podemos ejecutar el administrador de tareas en Windows Server?**  

Ctrl + Alt + Supr o botón derecho sobre la barra de tareas

**13. ¿Cómo se puede detener un proceso en Windows Server?**  

Desde el administrador de tareas

**14. ¿Se pueden detener todos los servicios que están en ejecución en Windows Server?**  

Los procesos del Sistema operativo no se puede

**15. Si un servicio no se puede detener, ¿a qué puede ser debido?**  

A que es un proceso del SO

**16. ¿En qué ubicaciones se pueden hacer copias de seguridad completas de Windows Server?**  

En un DVD, en otro disco o una partición del disco duro

**17. ¿Para qué se etiqueta un disco de copia de seguridad en Windows Server?**  

Para indicar cuando se ha echo la copia de seguridad

**18. ¿Podemos restaurar una copia de seguridad completa en otro equipo distinto pero de idénticas características  a aquel en el que se realizo una copia de seguridad completa de Windows Server?**  

Si que se puede

**19. ¿Es conveniente programar tareas en un equipo que utilizamos muy de vez en cuando?**  

No es conveniente ya que le estas dando un uso casual

**20 ¿Se pueden asociar las tareas programadas a eventos del sistema?**  

Si

*21. ¿Podemos hacer que una tarea programada apague el sistema?**  

Si que podemos hacerlo


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

##Actividades Tema 6

**1. Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.**  

Hay riesgo de perdida de datos y si se cae el servidor le afecta a los dos equipos.

**2. ¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor de red?**  

Si que se puede utilizar cualquier versión lo que pasa que la versión *server* viene ya con todos los programas necesarios para comenzar a usarlo, en cambio con la versión desktop hace falta conseguir los programas necesarios para poder configurarlo como servidor.  

**3.  ¿Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware? Indica los requerimientos mínimos de instalación para estos dos SO comparándolos entre sí.**  

Los requerimiento minimos son:

|Versión Linux|Procesador|Memoria RAM|Disco duro|
|-------------|----------|-----------|----------|
|Ubuntu 12.10 Desktop sin escritorio gráfico|x86 (1GHz)|512MB en plataformas de 32 bits o 1GB en plataformas de 64 bits|1GB|
|Ubuntu 12.10 Desktop con escritorio gráfico|x86 (1GHz)|512MB en plataformas de 32 bits o 1GB en plataformas de 64 bits|4GB|
|Ubuntu 12.10 Server|x86 (1GHz)|512MB en plataformas de 32 bits o 1GB en plataformas de 64 bits|12GB|

**4. ¿Qué sistema de archivos utilizaremos normalmente para instalar equipos en entorno Linux?**  

Utilizaremos el sistema de archivos de ext2, ext3 o ext4 que es la ultima version.

**5. Si utilizamos el sistema de archivos ext4** en servidores Linux, ¿qué ventajas y desventajas encontraremos respecto del sistema de archivos **ext3**?

Las ventajas son que tendremos mas capacidad de almacenamiento, mas velocidad para escribir datos y ext4 permite escribir datos más de una vez, y el *journal* del ext4 esta mas optimizado y va mas rapido que el del ext3.

**6. ¿De qué tipo son las particiones que pueden gestionar los SO dela familia Linux?**

Son de tipo SCSI

[Vídeo explicación particiones Linux](https://www.youtube.com/watch?v=g222ZFkgI4c)

**7. ¿Qué sistemas de archivos puede gestionar Linux en sus particiones?**

Puede gestionar los de tipo ext

[Vídeo sistema de archivos](https://www.youtube.com/watch?v=ff514r99XKs)

**8. ¿Puedo instalar un SO Linux en una partición en una partición que no está activa?**

Si si tiene suficiente capacidad como para almacenar el sistema operativo.

**9. ¿Se pueden redimensionar particiones durante el proceso de instalación en Linux Server? Indica, si es el caso, en qué versión se puede realizar esta operación.**

Si que se pueden redimensionar las particiones, en mitad de la instalación te sale una ventana que te dice si deseas realizar alguna partición. La ventana que aparece es una como esta:  

![](https://camo.githubusercontent.com/2ffbb8b74ef9f61ac5fd843539892bffe903c3cc/687474703a2f2f692e6779617a6f2e636f6d2f65616262323961636135343139323939633434373466303731653431313936632e706e67)  

Se puede realizar en todas las versiones de Ubuntu Server.

**10. ¿Qué diferencia existe entre instalar el SO Linux Server de forma guiada o de forma manual?**

En automático no podemos el elegir el formato de las particiones y en el manual si.

**11. ¿Es obligatoria la partición swap para instalar Linux Server?**

Si que es obligatoria.

**12. ¿Indica para qué se instalan los siguientes servicios durante la instalación de Linux Server: DNS, Samba, SSH y Print Server?**

*DNS*: el servicio de DNS es que asigna nombres a las ip.  
*Samba*: Es para compartir archivos entre linux y windows.  
*SSH*: Es para acceder remotamente a otras maquinas.  
*Printe Server*: Servidor de impresión.  

**13. ¿Qué ocurre si durante el proceso de instalación de Linux Server instalamos un servicio que posteriormente no vamos a utilizar?**  

Se puede desinstalar una vez dentro de la maquina.

**14. ¿Se pueden instalar posteriormente en Linux Server los servicios no instalados durante el proceso de instalación?**

Si que se pueden instalar perfectamente.  



* [Vídeo estructura directorios](https://www.youtube.com/watch?v=E_IHBKMrfOU)


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

##Actividades Tema 7

**1. ¿Puede iniciar root sesión en el equipo en el equipo directamente?**  

Poder se puede pero no es lo mas recomendable porque dejas el equipo expuesto.  

**2. ¿Qué significa un $ al final del prompt del símbolo del sistema en Linux?**  

Indica un login de un usuario sin privilegios de root.  

**3. ¿Y si aparece el carácter #?**  

Que tienes privilegios de root.    

**4. Di al menos dos formas de apagar el equipo si hemos iniciado sesión como root.**  

Con el comando *halt* o *poweroff*.  

**5. ¿Puede cualquier usuario programar el apagado del SO?** 

No, necesitas usar *sudo*.  
 
**6. ¿Los comando shutdown y reboot pueden utilizarse para el mismo?**  

*reboot* únicamente sirve para reiniciar el sistema pero *shutdown* sirve para reiniciar, apagar o programar un reinicio o apagado.  

**7. ¿Qué hay que tener configurado en el equipo Linux Server para poder instalar paquetes adicionales?**  

Hay que tener los repositorios.  

**8. ¿Cómo podemos saber qué puertos están abiertos en un equipo Linux Server?**  

Usaremos el comando *netstat*.  

**9. ¿Qué paquetes son estrictamente necesarios para instalar la compartición de archivos y compatibilidad con Windows?**  

Es necesario tener samba para poder compartir archivos con linux.  

**10. ¿Es necesario reiniciar el equipo tras instalar Samba?**  

No, solo hace falta reiniciar el servicio smb.

**11. ¿Que significa CUPS?**  

Es un sistema de impresión modular para sistemas operativos de tipo Unix que permite que un ordenador actúe como servidor de impresión. Un ordenador que ejecuta CUPS actúa como un servidor que puede aceptar tareas de impresión desde otros ordenadores clientes, los procesa y los envía al servidor de impresión apropiado.  

**12. ¿Es lo mismo iniciar sesión en modo local que en modo remoto?**  

No es lo mismo porque en remoto no estas usando físicamente el ordenador al que te as conectado pero una vez conectado al ordenador que deseas si que es lo mismo que en modo local.  

**13. ¿Cual es el protocolo que se utiliza para iniciar sesión en forma remota en un equipo Linux Server?**

El protocolo utilizado es el SSH (Secure SHell)
  
**14. ¿Qué herramienta se utiliza habitualmente para iniciar sesión en forma remota en Linux Server?**  

Con SSH también.  
**15. ¿Es lo mismo iniciar sesion con el Telnet que con SSH?**  
**16. Si iniciamos sesión con un usuario estándar de forma remota en Linux Server, ¿podremos instalar software en Linux Server?**  
**17. Si eliminamos un grupo , ¿que ocurre con los usuarios que pertenecen al mismo?**  
**18. ¿Que comandos se utilizan para gestionar contraseñas?**  
**19. ¿Que características tieen los usuarios que pertenecen al grupo admin?**  
**20. ¿Puede un grupo contener otros grupos?**  
**21. ¿Puede tener un usuario dos entradas en el fichero /etc/passwd?**  


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  

##Actividades Tema 8

**1. ¿Qué nombre recibe el servicio de Samba?**
El nombre viene de insertar dos vocales al protocolo estándar que Microsoft usa para sus redes, el SMB o server message block.  
**2. ¿Es necesario reiniciar el equipo cuando terminamos de instalar Samba?**
No es necesario reiniciar el equipo cuando terminamos de instalarlo.    
**3. ¿Es necesario el paquete smbclient en el Servidor Linux?**  
No hace falta, porque ese paquete es para el cliente solo.  
**4. ¿Se puede administrar Samba sin instalar SWAT?**  
Si, editando el smb.conf a mano.  
**5. La contraseña de root para administrar SWAT, ¿tiene que ser obligatoriamente la misma que la que se utiliza para entrar en el sistema?**  
Si que tiene que ser la misma.  
**6. ¿Qué usuarios pueden hacer que un equipo Linux se convierta en controlador de dominio?**  
El superusuario.  
**7. ¿Con que comando se establecen contraseñas para los usuarios que desean administrar SWAT?**  
smbpasswd -a  
**8. ¿De que forma se puede administrar SWAT desde otro equipo de la red?**  
Mediante SSH  
**9. ¿En que ubicación podemos encontrar el fichero de configuración smb.conf de Samba?**  
etc/samba/smb.conf  
**10. ¿Qué indican los caracteres # y ; en el fichero smb.conf?**  
  
**11. ¿Qué significa cada una de las partes de esta línea: http://localhost:901?**  
El http:// es el protocolo de navegacion, el localhost la ip y el :901 es el puerto.  
**12. ¿Puede cualquier usuario administrar SWAT?**  
Solo los usuarios autorizados de samba.  
**13. ¿En que parte de SWAT podemos modificar la configuración del servidor samba?**  
En el apartado de configuración.  
**14. ¿Qué significa cada uno de los siguientes parámetros en el fichero smb.conf?**  
Workgroups es para los grupos de trabajo
netbios name es para el nombre de la netbios  
security es para el sistema de seguridad  
preferred master es para los master preferidos  
domain logons es para los dominios    
**15. ¿Cómo se reinician los servicios de Samba?**  
```
[root@ localhost ~]# service smb restart
```  
**16. ¿Qué entrada del fichero smb.conf se utiliza para habilitar el inicio de sesión de sesión de usuarios en el controlador de dominio?**  
domain logons  
**17. ¿Qué comando se utiliza para listar los usuarios de Samba en un equipo?**  
smbclient --list  
**18. ¿Cuántas contraseñas tiene el root si es usuario Linux, administra SWAT y es usuario Samba?**  
Tiene dos la de root y la de samba  
**19. ¿De qué forma se asigna una contraseña Samba a un usuario?**  
```
root@curso:~# smbpasswd -a pepe
New SMB password: ***** // Establecemos contraseña
Retype new SMB password: ***** // Repetimos la contraseña'''
Added user pepe.
```
**20. ¿Qué formas conoces de agregar usuarios Samba al sistema?**  
```
// Creación de un usuario en unix
sudo useradd pepe
Si deseamos que pepe pueda disfrutar de los servicios samba, debemos crear a pepe como usuario de samba ejecutando el siguiente comando:
// Creación de un usuario de samba
sudo smbpasswd -a pepe
```


[Volver al índice](https://github.com/AntonioCuevas/sistemas-operativos-en-red/wiki/Actividades#%C3%8Dndice)  