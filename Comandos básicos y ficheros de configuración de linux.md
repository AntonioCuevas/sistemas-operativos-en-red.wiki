# Comandos Linux


**who:** Hace una lista de los usuarios logueados, con nombre de usuario, el tiempo que están conectados y desde donde se conectan.  

**whoami:** Escribe el nombre de usuario de quien lo escribe.  

**finger:** Muestra información de un usuario. 
 
**passwd:** Cambia la contraseña del usuario.
  
**wc:** Cuenta los caracteres, palabras y líneas de un archivo de texto.  

**ls:**  
* ls: Hace una lista de los archivos de un directorio.  
* ls -l: Hace una lista también de los atributos y las propiedades.  
* ls -a: Hace una lista de todos los archivos incluidos los ocultos y los de sistema.  

**chown:** Cambia el propietarios de un fichero.

**chmod:** Se usa para cambiar la protección o permisos de accesos a los archivos. Con un "+"añades permisos con un "-" los quitas. Hay permisos de "w" escritura, "r" lectura y "x" ejecución. Se les puede añadir a "u" usuario, "g" grupo u "o" otros. Tambien se puede añadir mediante números por ejemplo: "chmod 000" seria que el usuario, grupo y otros no tienen permisos ni de escritura, lectura y ejecución. 


# Ficheros de configuración


**/etc/hosts** :arrow_forward: Este fichero se guardan la relación entre dominios de internet y direcciones IP.  

**/etc/hostname** :arrow_forward: En este fichero se guarda el nombre del equipo, el cual puedes editar para poner el que tu quieras.  

**/interfaces** :arrow_forward: Este fichero contiene información sobre la configuración de red.  

**environment** :arrow_forward: para guardar las rutas reestablecidas a los archivos ejecutables y también el idioma con el que trabajaremos.  

**interface loopback** :arrow_forward: Es una direccion IP que suele ser 127.0.0.1

**interface ethernet0** :arrow_forward: Seria la primera interfaz de ethernet.