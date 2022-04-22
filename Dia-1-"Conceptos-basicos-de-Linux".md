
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

# Atajos para Vi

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
| :\<numero_de _linea\> | Ir a una linea especifica.|
| dd,D | Borrar una linea.|
| x | Borrar un caracter.|
| yy | Copiar una linea.|
| p | Pegar lineas o palabras copiadas.|
| u | Deshacer un cambio.|




# Laboratorio: Editando archivos de configuración utilizando atajos.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Editar el archivo sshd_config_template ubicado en el home del usuario root, modificar la directiva de #LoginGraceTime 2m yes a LoginGraceTime 5m  utilizando la función de buscar (/), luego edite y grabe sin salir del archivo.
2. Copiar las primeras 10 lineas del archivo sshd_config_template y pegarlas al final del archivo.
3. Modificar la directiva #Banner none a Banner /etc/issue que se encuentra en la linea 123, utilizando el modo de ejecucion :\<number_line\> 
4. Grabar los cambios.


# 3. Instalación de paquetes de software

**1. Habilitación de repositorio local**
```
```
[root@nova ~]# cat /etc/yum.repos.d/rhel84.repo

[rhel8.4-BaseOS]
name=RHEL7 BaseOS Local Repository
baseurl=http://192.168.0.251/rhel84/BaseOS
enabled=1
gpgcheck=0

[rhel84-AppStream]
name=RHEL84 AppStream Local Repository
baseurl=http://192.168.0.251/rhel84/BaseOS
enabled=1
gpgcheck=0

```
**Verificar que el repositorio cargue sin problema**
```
[root@nova ~]# yum repolist
Updating Subscription Management repositories.
Unable to read consumer identity
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
repo id                                                               repo name
rhel84-AppStream                                                      RHEL84 AppStream Local Repository
rhel84-BaseOS                                                         RHEL84 BaseOS Local Repository
[root@nova ~]# yum list all
```
**Instalar software para validar que el repositorio es funcional**
```
[root@nova ~]# yum install -y vim 
```
```


| Directorio | Descripción |
| --- | --- |
| yum list '\<packagename\>'| Muestra los paquetes instalados y disponibles.|
| yum search '\<packagename>\'|Enumera los paquetes por palabras clave que se encuentran solo en los campos de nombre y resume.|
| yum info '\<packagename>\'| Muestra información detallada sobre le paquete en consulta.|
| yum provides '\<pathname>\' | Muestra paquetes que coinciden con el nombre de ruta especificada. |
| yum install '\<packagename>\'| Instala el paquete y sus dependencias de software. |
| yum update '\<packagename>\' | Actualiza el paquete de software y sus dependencias relacionadas.|
| yum remove '\<packagename>\' | Remueve el paquete de software instalado.|
| yum history | Muestra el listado de paquetes instalados y removidos.|
| yum history undo '\<num>\' | Retorna al estando anterior antes de instalar o remover un paquete, esta opción borra incluso las dependencias.|
| yum group list |Lista grupo de paquetes. Si se le agrega la palabra 'hidden' mostrara la lista completa incluida ocultos.|
| yum group info '\<groupname>\'| Muestra la información del grupo de paquetes a instalar.|
| yum group install '\<groupname>\'| Instala el grupo de paquetes indicado.|




# Laboratorio: Configurando repositorio local e instalando software
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar un repositorio local con la iso y/o url proporcionada. El nombre del repositorio deberá ser rhel84.repo y deberá contener las directivas de configuración para los repositorios BaseOS y AppStream.
2. Instalar el paquete bash-completion, sos.
3. Instalar el grupo de paquetes Networking Tools.
4. Instalar el servicio vsftpd.
5. Instalar el servicio httpd
6. Desinstalar el servicio httpd y sus dependencias


# 4. Compresión de archivos y búsquedas.
![](https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/rhel010.png)

**Meta:**
  * Entender los conceptos necesarios para la compresión de archivos y búsquedas 

**Objetivos:** 
  * Describir como se realizan las compresiones y búsquedas dentro del sistema operativo linux.

**Secciones:**
  * Describiendo la herramienta de compresión tar. (Teoría - Demostración)
  * Describiendo las opciones de búsqueda de archivos. (Teoría - Demostración)

**Laboratorio:**
  * Respaldo de directorios y búsqueda de archivos.
  * Generación de SOS Report.

# Describiendo la herramienta de compresión tar. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Gestionar la compresión de archivos con tar en sus diferentes formatos mas utilizados.

# Compresión de archivos TAR (Teoría - Demostración).
![tar1](https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/rhel011.png)
<br>
**Tar** es una herramienta de línea de comando utilizada para crear y manipular archivos de almacenamiento en sistemas Linux y Unix.

**El siguiente cuadro referencial indica en resumen de las opciones y funciones de **tar**.**

| Opción | Descripción |
| --- | --- |
| -c, --create | Crea un nuevo archivo.|
| -x, --extract | Extrae de un archivo existente.|
| -t, --list | Lista la tabla de contenido de un archivo.|
| -v, --verbose | Muestra que archivos son archivados o extraidos|
| -f, --file= | Nombre del archivo.|
| -p, --preserve-permissions | Preserva los permisos de los archivos cuando estos son extraidos.|
| -z, --gzip | Usa gzip para compresion (.tar.gz).|
| -j, --bzip2 | Usa bzip2 para compresion (.tar.bz2). |
| -J, --xz | Usa xz para compresion (.tar.xz).|

**Ejemplos .tar**
<br>
<br>
**Crear archivo .tar**
```
[root@nova ~]# tar -cvf etc.tar /etc
[root@nova ~]# ls -l /root/etc.tar
```
**Listar archivo .tar**
```
[root@nova ~]# tar -tvf /root/etc.tar
```
**Extraer archivo .tar**
```
[root@nova ~]# tar -xvf etc.tar
```
**Ejemplo .tar.gz**
<br>
<br>
**Crear archivo .tar.gz**
```
[root@nova ~]# tar -zcvf etc.tar.gz /etc
[root@nova ~]# ls -l /root/etc.tar.gz
```
**Listar archivo .tar.gz**
```
[root@nova ~]# tar -tvf /root/etc.tar.gz
```
**Extraer archivo .tar.gz**
```
[root@nova ~]# tar -zxvf etc.tar.gz
```
**Ejemplos .tar.bz2**
**NOTA:Validar que el paquete bzip2 este instalado**
<br>
<br>
**Crear archivo .tar.bz2**
```
[root@nova ~]# tar -jcvf etc.tar.bz2 /etc
[root@nova ~]# ls -l /root/etc.tar.bz2
```
**Listar archivo .tar.bz2**
```
[root@nova ~]# tar -tvf /root/etc.tar.bz2
```
**Extraer archivo .tar.bz2**
```
[root@nova ~]# tar -jxvf etc.tar.gz
```

**Ejemplos .tar.xz**
<br>
<br>
**Crear archivo .tar.xz**
```
[root@nova ~]# tar -Jcvf etc.tar.xz /etc
[root@nova ~]# ls -l /root/etc.tar.xz
```
**Listar archivo .tar.xz**
```
[root@nova ~]# tar -tvf /root/etc.tar.xz
```
**Extraer archivo .tar.xz**
```
[root@nova ~]# tar -Jxvf etc.tar.xz
```
**Verificar los pesos para determinar cual tiene mejor compresion**
```
[root@nova ~]# du -sh etc.*
21M     etc.tar
3.6M    etc.tar.bz2
5.0M    etc.tar.gz
3.1M    etc.tar.xz
```
**Instalando sosreport para recolectar datos para soporte**
```
[root@nova ~]# yum install sos -y
[root@nova ~]# sosreport

sosreport (version 3.8)

This command will collect diagnostic and configuration information from
this Red Hat Enterprise Linux system and installed applications.

An archive containing the collected information will be generated in
/var/tmp/sos.kh8e48bc and may be provided to a Red Hat support
representative.

Any information provided to Red Hat will be treated in accordance with
the published support policies at:

  https://access.redhat.com/support/

The generated archive may contain data considered sensitive and its
content should be reviewed by the originating organization before being
passed to any third party.

No changes will be made to system configuration.

Press ENTER to continue, or CTRL-C to quit.

Please enter the case id that you are generating this report for []: 100203040

 Setting up archive ...
 Setting up plugins ...
[plugin:networking] skipped command 'ip -s macsec show': required kernel modules or services not present (kmods=[macsec] services=[]). Use '--allow-system-changes' to enable collection.
[plugin:networking] skipped command 'ss -peaonmi': required kernel modules or services not present (kmods=[tcp_diag,udp_diag,inet_diag,unix_diag,netlink_diag,af_packet_diag] services=[]). Use '--allow-system-changes' to enable collection.
 Running plugins. Please wait ...

  Finishing plugins              [Running: yum]                                           ]
  Finished running plugins
Creating compressed archive...

Your sosreport has been generated and saved in:
  /var/tmp/sosreport-nova-100203040-2020-08-24-whaaabp.tar.xz

The checksum is: e51bed0ebdbc593f2dc1802bc336bcb7

Please send this file to your support representative.
```
# Describiendo las opciones de búsqueda de archivos. (Teoría - Demostración)
**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Utilizar los comandos de búsqueda locate y find.

# Búsquedas con locate y find (Teoría - Demostración).
![tar1](https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/rhel012.png)

**locate**, es un utilitario que permite hacer búsquedas rápidas dentro del sistema operativo.
Para utilizar locate debemos tener instalado el paquete mlocate.
```
[root@nova ~]# yum install -y mlocate
```
```
[root@nova ~]# updatedb
[root@nova ~]# locate sshd_config
/etc/ssh/sshd_config
/root/etc/ssh/sshd_config
/usr/share/man/man5/sshd_config.5.gz
```
Con la opcion **-i** podemos ignorar el case-sensitive
```
[root@nova ~]# locate -i message
...
/usr/share/vim/vim80/lang/zh_TW.UTF-8/LC_MESSAGES
/usr/share/vim/vim80/lang/zh_TW.UTF-8/LC_MESSAGES/vim.mo
/usr/share/vim/vim80/syntax/messages.vim
/usr/share/vim/vim80/syntax/msmessages.vim
```

**find**, es un utilitario que permite hacer búsquedas avanzadas dentro del sistema operativo.
**Su estructura es:**
<br>
**find \<startingdirectory\> \<options\> \<search term\>**

**Ejemplos:**
**Búsqueda en directorios específicos en tiempo real**
```
[root@nova ~]# find /etc -name sshd_config
/etc/ssh/sshd_config
```
**Ingorar case-sensitive**
```
[root@nova ~]# find / -iname message
/var/log/MESSAGE
/usr/lib/modules/4.18.0-193.el8.x86_64/kernel/drivers/message
/usr/share/mime/message
```
**Busqueda basada en propietario**
<br>
**user**
```
[root@nova ~]# find / -user nova 2> /dev/null
/var/spool/mail/nova
/home/nova
/home/nova/.bash_logout
/home/nova/.bash_profile
/home/nova/.bashrc
```
**group**
```
[root@nova ~]# find / -group nova 2> /dev/null
/home/nova
/home/nova/.bash_logout
/home/nova/.bash_profile
/home/nova/.bashrc
```
**uid**
```
[root@nova ~]# find / -uid 1000 2> /dev/null
/var/spool/mail/nova
/home/nova
/home/nova/.bash_logout
/home/nova/.bash_profile
/home/nova/.bashrc
```
**gid**
```
[root@nova ~]# find / -gid 1000 2> /dev/null
/home/nova
/home/nova/.bash_logout
/home/nova/.bash_profile
/home/nova/.bashrc
```
**user and group**
```
[root@nova ~]# find / -user root -group mail 2> /dev/null
```

**Busquedas basadas en permisos**
<br>
**perm**
```
[root@nova ~]# find /root/find -perm 600
/root/find/file600
[root@nova find]# ls -l /root/find/file600
-rw-------. 1 root root 0 Aug 24 02:16 /root/find/file600
```
```
[root@nova ~]# find /root/find -perm -644
/root/find
/root/find/file644
/root/find/file664
[root@nova find]# ls -l
total 0
-rw-------. 1 root root 0 Aug 24 02:16 file600
-rw-r--r--. 1 root root 0 Aug 24 02:16 file644
-rw-rw-r--. 1 root root 0 Aug 24 02:17 file664
[root@nova find]# ls -ld /root/find/
drwxr-xr-x. 2 root root 51 Aug 24 02:20 /root/find/
```
```
[root@nova ~]# find /root/find -perm /004
/root/find
/root/find/file644
/root/find/file664
[root@nova find]# ls -ld /root/find/
drwxr-xr-x. 2 root root 51 Aug 24 02:20 /root/find/
```
**Busquedas basadas en tamaño**
<br>
**size**
```
[root@nova ~]# dd if=/dev/urandom of=/root/find/size10M bs=1M count=10
```
```
[root@nova ~]# find /root/find -size 10M
/root/find/size10M
```
```
[root@nova ~]# find /root/find -size -10M
/root/find
/root/find/file600
/root/find/file644
/root/find/file664
```
```
[root@nova ~]# find /root/find -size +10M
[root@nova ~]#
```
**Busquedas basadas en minutos**
<br>
**mmin**
```
[root@nova ~]# find / -mmin 60
```
```
[root@nova ~]# find / -mmin -60
```
```
[root@nova ~]# find / -mmin +60
```

**Busquedas basadas en tipo**
<br>
**f - file**
```
[root@nova find]# find /etc -name sshd -type f
/etc/pam.d/sshd
/etc/sysconfig/sshd
```
**d - directory**
```
[root@nova find]# find /etc -name ssh -type d
/etc/ssh
```
**b - bloque**
```
[root@nova find]# find /dev -type b
/dev/sda2
/dev/sda1
/dev/sda
```

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Ubicar archivos que tengan la palabra sshd en todo el sistema.
2. Ubicar archivos que tengan la palabra networkmanager.conf y que ignoren el case-sensitive.
3. Ubicar dentro de /dev los dispositivos de tipo bloque.
4. Ubicar los archivos que le pertenecen al usuario nova.
5. Ubicar en /etc los archivos que tengan la extensión .repo.
6. Crear un respaldo con tar del directorio /etc el formato de compresión utilizado sera xz. El respaldo deberá ser guardado en /root.
7. Crear un sosreport para atención del caso de soporte 1000203040. Una vez creado desempaquetar e inspeccionar.


