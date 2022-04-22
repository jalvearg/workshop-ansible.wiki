
**Contenidos**:
  Después de completar esta sección el estudiante estará preparado para:
*  Estructura de directorios Linux
*  Edición de archivos con vi
*  Manejo de archivos comprimidos
*  Búsqueda de archivos en el sistema de archivos
*  Manejo básico de usuarios
*  Instalación de paquetes




# Sistema de archivos linux conceptos 
![Linux FS](https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/rhel001.png)

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Directorio | Descripción |
| --- | --- |
| / | Jerarquía Principal, conocida como raíz |
| /bin | Binarios y/o programas y/o ejecutables de usuarios regulares |
| /boot | Ejecutables, drivers, archivos de configuración de arranque |
| /dev | Dispositivos físicos y lógicos |
| /etc | Archivos de configuración del sistema operativo |
| /home | Espacio de trabajo de usuarios regulares |
| /lib | Librerías 32 bits |
| /lib64 | Librerías 64 bits |
| /mnt | Directorio sugerido para montar recursos de tipo NAS como cliente |
| /opt | Directorio sugerido para instalación de software de terceros |
| /run | Directorio de datos relevantes de procesos en ejecución (se destruye y recrea al reinicio) |
| /usr | Jerarquía secundaria, destinada a usuarios |
| /root | Espacio de trabajo del usuario root |
| /sbin | Binarios y/o programas y/o ejecutables de super usuario |
| /srv | Data para servicios provistas por el sistema |
| /media | Montaje para dispositivos como usb, cdrom, dvd |
| /sys | Directorio de archivos virtual, exporta información sobre dispositivos y sus controladoras |
| /tmp | Archivos temporales |
| /proc | Directorio de archivos virtual, documenta el kernel y estado de procesos como archivos de texto |
| /var | Archivos Variables |

# Describiendo el sistema de archivos linux conceptos (Test)
1. ¿Que directorio contiene información sobre dispositivos lógicos?
<br> a) /tmp
<br> b) /boot
<br> c) /devs
<br> d) /dev

2. ¿Que directorio contiene archivos de configuración persistentes?
<br> a) /root
<br> b) /etc
<br> c) /mnt
<br> d) /sbin

3. ¿Que directorio contiene la información de logs del sistema?
<br> a) /tmp
<br> b) /srv
<br> c) /var/cache
<br> d) /var/log

4. ¿Que directorio contiene información de procesos en ejecución?
<br> a) /root
<br> b) /opt
<br> c) /ran
<br> d) /run

5. ¿Que directorio es utilizado para la instalación de software de terceros?
<br> a) /bin
<br> b) /opt
<br> c) /media
<br> d) /usr

6. ¿Cuales de los siguientes directorios son temporales?
<br> a) /tmp ; /var/tmp
<br> b) /var/cache ; /var
<br> c) /proc ; /sys
<br> d) /mnt ; /srv

7. ¿Que directorio contiene información de arranque del sistema?
<br> a) /proc
<br> b) /boot
<br> c) /etc
<br> d) /usr/local

8. ¿Que directorio contiene los binarios del super usuario?
<br> a) /var
<br> b) /bin
<br> c) /sbin
<br> d) /dev

9. ¿Que directorio es considerado la raíz del sistema?
<br> a) /
<br> b) /root
<br> c) /home
<br> d) /boot

10. ¿Que directorio es utilizado como sugerencia para publicar recursos de servicios?
<br> a) /srv
<br> b) /mnt
<br> c) /opt
<br> d) /media



# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH.
3. Identificar la ruta donde se encuentran los archivos de log: messages y secure.
4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.


# 2. Creación y edición de archivos

* Manejo de vi para edición de archivos de configuración y conocer atajos para trabajar de forma eficiente.

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

# Editando archivos con Vi
Para poder utilizar el editor vi debemos entender el siguiente flujo basico:
![Vi-Vim2](https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/rhel005.png)

**Modo normal**
  * Es el modo predeterminado.
  * Permite un movimiento rápido por el texto.
  * Modificación rápida de texto.
  * Cambiar a otros modos.

**Modo de inserción**
  * Modificar el archivo insertando nuevo texto

**Modo visual**
  * Seleccionar parte del texto para operar sobre él.

**Modo de comando o ejecución de comando**
  * Operación básica del editor (abrir, cerrar, escribir ...)
  * Edición masiva a través de `comandos ex`

# Atajos para Vim (Teoria)

**Atajos de Edición**
| Key | Descripción |
| --- | --- |
| i | Cambie al modo de inserción y comience a insertar antes de la posición actual del cursor.|
| I | Mueva el cursor al inicio de la línea actual y cambie al modo de inserción.|
| a | Cambie al modo de inserción y comience a insertar después de la posición actual del cursor.|
| A | Mueva el cursor al final de la línea actual y cambie al modo de inserción.|
| o | Abra una nueva línea debajo de la actual y cambie al modo de inserción.|
| O | Abra una nueva línea sobre la actual y cambie al modo de inserción.|
| R | Cambie al modo de reemplazo, comenzando en el carácter debajo del cursor.|

**Atajos de Movimiento**
| Key | Descripción |
| --- | --- |
| h | Mover el cursor hacia la izquierda.|
| j | Mover el cursor hacia abajo.|
| k | Mover el cursor hacia arriba.|
| l | Mover el cursor hacia la derecha.|
| H | Mover el cursor al inicio.|
| M | Mover el cursor al medio.|
| L | Mover el cursor al final.|
| w | Mover el cursor una palabra hacia la derecha.|
| b | Mover el cursor una palabra hacia la izquierda.|
| e | Mover el cursor hasta el último carácter de la palabra actual.|
| ^ | Mover el cursor al inicio de la linea.|
| $ | Mover el cursor al final de la linea.|

**Atajos para guardar**
| Key | Descripción |
| --- | --- |
| :wq | Guarde y salga del archivo actual.|
| :x | Guarde el archivo actual si hay cambios sin guardar, luego salga.|
| :w | Guarde el archivo actual y permanezca en el editor.|
| :w <filename> | Guarde el archivo actual con un nombre de archivo diferente.|
| :q | Salga del archivo actual (solo si no hay cambios sin guardar).|
| :q! | Salga del archivo actual, ignorando los cambios no guardados.|

**Atajos Varios**
| Key | Descripción |
| --- | --- |
| / | Buscar una palabra dentro de un archivo.|
| :set nu | Poner numeración a las lineas en un archivo.|
| :set nonu | Quitar numeración a las lineas en un archivo.|
| :\<numero_de _linea\> | Ir a una linea especifica.|
| ciw,caw | Cambiar una palabra.|
| cc,c$,C | Reemplazar una linea.|
| r | Reemplazar un carácter.|
| ~ | Cambiar de Lower a Upper Case y viceversa.|
| dd,D | Borrar una linea.|
| x | Borrar un caracter.|
| yy | Copiar una linea.|
| yiw,yaw | Copiar una palabra.|
| p | Pegar lineas o palabras copiadas.|
| u | Deshacer un cambio.|
| Ctrl + r | Recuperar un cambio.|
|:%s/\<old>\/\<new>\/g| Reemplazar una palabra por una nueva.|



# Laboratorio: Editando archivos de configuración utilizando atajos.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Editar el archivo sshd_config_template ubicado en el home del usuario root, entre al archive y coloque el modo de numeración de linea.
2. Modificar la directiva de #LoginGraceTime 2m yes a LoginGraceTime 5m  utilizando la función de buscar (/), luego edite y grabe sin salir del archivo.
3. Modificar la directiva #ListenAddress 0.0.0.0 a ListenAddress <ipv4_asignada> utilizando el modo de ejecución :%s/\<old\>/\<new\>/g
4. Copiar las primeras 10 lineas del archivo sshd_config_template y pegarlas al final del archivo.
5. Modificar la directiva #Banner none a Banner /etc/issue que se encuentra en la linea 123, utilizando el modo de ejecucion :\<number_line\> 
6. Grabar los cambios en un nuevo archivo que se llame sshd_config_template_final.

