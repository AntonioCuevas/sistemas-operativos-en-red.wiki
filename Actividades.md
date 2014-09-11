##Actividades Tema 6

**1. Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.**  

La privacidad es menor  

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

**5. Si utilizamos el sistema de archivos **ext4** en servidores Linux, ¿qué ventajas y desventajas encontraremos respecto del sistema de archivos **ext3**?

Las ventajas son que tendremos mas capacidad de almacenamiento, mas velocidad para escribir datos y ext4 permite escribir datos más de una vez, y el *journal* del ext4 esta mas optimizado y va mas rapido que el del ext3.

**6. ¿De qué tipo son las particiones que pueden gestionar los SO dela familia Linux?**

Son de tipo SCSI

**7. ¿Qué sistemas de archivos puede gestionar Linux en sus particiones?

Puede gestionar los de tipo ext

**8. ¿Puedo instalar un SO Linux en una partición en una partición que no está activa?**

Si si tiene suficiente capacidad como para almacenar el sistema operativo.

**9. ¿Se pueden redimensionar particiones durante el proceso de instalación en Linux Server? Indica, si es el caso, en qué versión se puede realizar esta operación.