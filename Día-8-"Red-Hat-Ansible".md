# Respaldo y recuperación de la plataforma
Como parte de las operaciones avanzadas en la plataforma Ansible Tower, es importante respaldar la plataforma de forma programada, para ello usamos el siguiente procedimiento 

```
mkdir /var/backup
cd /root/ansible-automation-platform-setup-bundle-1.2.5-1/
./setup.sh -e 'backup_dest=/var/backup/' -b
```

Luego borramos una plantilla de workflow en la plataforma y procedemos a restaurar desde el respaldo anterior pero ahora apuntando no solo a la carpeta de backup sino hasta el archivo tar.gz

```
cd /root/ansible-automation-platform-setup-bundle-1.2.5-1/
./setup.sh -e 'restore_backup_file=/var/backup/tower-backup-latest.tar.gz' -r
```

# Laboratorio
<br>Respalde su plataforma de ansible tower.
<br>Borre algunos plantillas de trabajo de su infraestructura(sin borrar los archivos .yaml)
<br>Restaure su plataforma desde un respaldo anterior.



<h1>Operaciones avanzadas con Ansible Tower</h1>


, requerir revisores y garantizar compilaciones limpias.

<strong><h1>Usuarios</h1></strong>

<p>Un usuario es alguien que tiene acceso a Tower con permisos y credenciales asociados. Acceda a la página Usuarios haciendo clic en el icono de usuariosicono Usuarios ( ) de la barra de navegación izquierda. La página Usuarios le permite administrar todos los usuarios de Tower. La lista de usuarios puede ordenarse y buscarse por nombre de usuario , nombre o apellido y haga clic en los encabezados para alternar su preferencia de clasificación.</p>

Para crear un nuevo usuario:

Haga clic en el agregarbotón, que abre el cuadro de diálogo Crear usuario.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible006.png?raw=true"></p>


Ingrese los detalles apropiados en los siguientes campos obligatorios:

Primer nombre

Apellido

Organización (elija entre una organización existente; esta es la organización predeterminada si está utilizando una licencia de nivel autosoportado).

Correo electrónico

Nombre de usuario

Contraseña

Contraseña de confirmación

Tipo de usuario


Se pueden asignar tres tipos de usuarios de torre:

Usuario normal : los usuarios normales tienen acceso de lectura y escritura limitado a los recursos (como inventario, proyectos y plantillas de trabajo) para los que se le han otorgado los roles y privilegios adecuados a ese usuario.

Auditor del sistema : los auditores heredan implícitamente la capacidad de solo lectura para todos los objetos dentro del entorno de la torre.

Administrador del sistema : un administrador del sistema de la torre (también conocido como superusuario) tiene privilegios completos de administración del sistema para la torre, con privilegios completos de lectura y escritura en toda la instalación de la torre. Un administrador del sistema suele ser responsable de gestionar todos los aspectos de la torre y de delegar las responsabilidades del trabajo diario a varios usuarios. ¡Asignar con precaución!

<p align="left"><img src=""></p>


Al hacer clic en Usuarios (junto a Detalles al ver su organización), se muestran todos los Usuarios asociados con esta Organización. Un usuario es alguien con acceso a Tower con roles y credenciales asociados. Agregar un usuario a una organización lo agrega solo como miembro, la especificación de un rol para el usuario se puede hacer en la pestaña Permisos , como se muestra en el ejemplo a continuación.

<p align="left"><img src=""></p>

Al hacer clic en un usuario, aparecen los detalles de ese usuario, lo que le permite revisar, otorgar, editar y eliminar los permisos asociados para ese usuario.

Para agregar un usuario a una organización, el usuario ya debe estar creado en Tower. Para agregar usuarios existentes a la Organización:

Haga clic en el boton +.

Seleccione uno o más usuarios de la lista de usuarios disponibles haciendo clic en la casilla de verificación junto a los usuarios para agregarlos como miembros de la organización.

<p align="left"><img src=""></p>

Al hacer clic en Permisos (junto a Usuarios cuando visualiza su organización), le permite administrar fácilmente los permisos para esta organización.

<p align="left"><img src=""></p>


# Laboratorio: Crear Usuarios
<br>- Crear los siguientes usuarios en su organización, considerando que X es su numero de alumno
<br>   - primera letra de su nombre+apellido = Administrador de la plataforma
<br>   - adminX = Administrador de la organizacion LabX
<br>   - userX = Ejecutor de la organizacion LabX



<strong><h1>Credenciales</h1></strong>

<p>Tower utiliza las credenciales para la autenticación al iniciar trabajos en máquinas, sincronizar con fuentes de inventario e importar contenido de proyectos desde un sistema de control de versiones.</p>

<p>Puede otorgar a los usuarios y equipos la capacidad de usar estas credenciales, sin realmente exponer la credencial al usuario. Si tiene un usuario que se traslada a un equipo diferente o abandona la organización, no tiene que volver a introducir la clave en todos sus sistemas solo porque esa credencial estaba disponible en Tower.</p>

Para crear una nueva credencial:

Haga clic en el botón + ubicado en la esquina superior derecha de la pantalla Credenciales.

<p align="left"><img src=""></p>

Ingrese el nombre de su nueva credencial en el campo Nombre .

Opcionalmente, ingrese o seleccione el nombre de la organización a la que está asociada la credencial.

Ingrese o seleccione el tipo de credencial que desea crear. Para nuestro laboratorio sera credencial del tipo maquina.

<p align="left"><img src=""></p>

Ingrese los detalles apropiados según el tipo de credencial seleccionado, como se describe en la siguiente sección, Tipos de credenciales. Para nuestro laboratorio usamos el usuario root con la clave redhat.

Haga clic en Guardar cuando termine.

# Laboratorio: Creando credenciales
<br>- Cree la credencial llamada **Por Definir** el cual es del tipo Maquina con usuario root, clave redhat y está asociada a la organización creada.

<strong><h1>Inventarios</h1></strong>

<p>Un inventario es una colección de hosts contra los que se pueden iniciar trabajos, al igual que un archivo de inventario de Ansible. Los inventarios se dividen en grupos y estos grupos contienen los hosts reales. Los grupos pueden obtenerse manualmente, ingresando nombres de host en Tower, o desde uno de los proveedores de nube admitidos por Ansible Tower.</p>

Para crear un inventario manual vamos a la sección inventarios y agregamos un inventario nuevo
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/b88c003313bc6227b1905901961a919866cfc843/images/crear_inventario1.png"></p>

Ingresamos a la seccion de servidores y agregamos un servidor
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/b88c003313bc6227b1905901961a919866cfc843/images/host_inventario.png"></p>


# Laboratorio: Creando Inventarios
<br>- Cree un inventario general llamado **Por Definir** que incluya su nodo cliente.
<br>- Valide que el nodo gestionado sea accesible a través del modulo PING


<strong><h1>Proyectos</h1></strong>

<p>Un proyecto es una colección lógica de playbooks representados en Tower.</p>

Creamos un proyecto nuevo, primero debemos definir un espacio de trabajo, para ello creamos una carpeta en nuestro servidor

```
[root@server08 ~]$ cd /var/lib/awx/projects/
[root@server08 ~]$ mkdir prueba01
``` 

Ahora que tenemos el espacio de trabajo del proyecto podemos ingresar a la interface web
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible020.png?raw=true"></p>

Creamos un nuevo proyecto recordando asociarloa una organizacion, siendo el punto critico de este laboratorio que sea un proyecto manual que apuntara al recurso creado en el paso anterior
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible021.png?raw=true"></p>

# Laboratorio: Creando Proyectos
<br>- Utilizando el terminal de linux en su servidor, cree un espacio de trabajo para su proyecto TestX
<br>- Cree el proyecto TestX que pertenesca a su organizacion LabX

<strong><h1>Ejecutando Trabajos</h1></strong>

<p>Una vez creado todos los recursos mínimos dentro de nuestra organización, podemos crear trabajos que agrupen nuestros recursos mínimos, para ello vamos a la seccion de plantillas, pero necesitamos poblar nuestro recurso con algunos playbooks desarrollados en capítulos previos de esta capacitacion, para efectos de este laboratorio cargamos los playbooks de instalar y desinstlar apache</p>

``` 
[root@server08 ]# cd /var/lib/awx/projects/test08
[root@server08 test08]# vi install_apache.yaml
---
- name: This sets up an httpd webserver
  hosts: all
  tasks:
  - name: Install apache packages
    yum:
      name: httpd
      state: present
  - name: ensure httpd is running
    service:
      name: httpd
      state: started
  - name: Open port 80 for http access
    firewalld:
      service: http
      permanent: true
      state: enabled
  - name: Open port 443 for https access
    firewalld:
      service: https
      permanent: true
      state: enabled
  - name: Restart the firewalld service to load in the firewall changes
    service:
      name: firewalld
      state: restarted

```
```
[root@server08 test08]# vi uninstall_apache.yaml
---
- name: This sets up an httpd webserver
  hosts: all
  tasks:
  - name: "Uninstall HTTPD/Apache"
    yum:
      name: httpd
      autoremove: yes
      state: absent
  - name: "Close port 80/tcp ond 443/tcp  firewalld"
    firewalld:
      service: "{{ item }}"
      permanent: yes
      immediate: yes
      state: disabled
    loop:
      - http
      - https

[root@server08 test08]# ls
install_apache.yaml  uninstall_apache.yaml
``` 

Con estos recursos .yaml podemos ir a la seccion de plantillas y agregamos una nueva plantilla de trabajo
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/b88c003313bc6227b1905901961a919866cfc843/images/crear_plantilla1.png"></p>


Creamos la plantilla de trabajo indicando el nombre,inventario, proyecto, playbook de instalacion de apache y la credencial
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/b88c003313bc6227b1905901961a919866cfc843/images/plantilla.png"></p>

Tambien debemos activar el check de elevacion de privilegios
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/b88c003313bc6227b1905901961a919866cfc843/images/privilegios.png"></p>


# Laboratorio: Ejecutando tareas
<br>- Cree 2 plantillas de trabajo, una para instalar el servicio apache y otra para desinstalarlo en sus 4 nodos
<br>- Las plantillas deberan ejecutarse con el usuario ansible y deberan ser ejecutadas por un usuario de ansible tower que no tenga permisos para editar las tareas, solo ejecutarlas


# Laboratorio Propuesto
<br>Con lo aprendido hasta ahora, cree las siguientes plantillas de trabajo considerando que X es su numero de alumno
<br>
<br>A01 - Instalar el servicio apache en el inventario ProdX el cual contiene el servidor nodeX1 y nodeX2
<br>A02 - Instalar el servicio vsftpd con el inventario DevX el cual contiene el servidor nodeX3
<br>A03 - Instalar los servicios apache y vsfptd con el inventario QAX el cual contiene el servidor nodeX4
<br>B01 - Desinstalar el servicio apache en el inventario ProdX el cual contiene el servidor nodeX1 y nodeX2
<br>B02 - desinstalar el servicio vsftpd con el inventario DevX el cual contiene el servidor nodeX3
<br>B03 - Desinstalar los servicios apache y vsfptd con el inventario QAX el cual contiene el servidor nodeX4
<br>
<br>Todos los recursos seran parte del proyecto AlumnoX con su espacio de trabajo propio
<br>La plantillas deberan ser ejecutada por el usuario alumnoX solo con permisos de ejecucion

<br>
<br>
Playbook de instalaciond de vsftpd

``` 
---
- name: This sets up an vsftp webserver
  hosts: all
  tasks:
  - name: Install vsftpd packages
    yum:
      name: vsftpd
      state: present
  - name: ensure vsftpd is running
    service:
      name: vsftpd
      state: started
  - name: Open port 21 for ftp access
    firewalld:
      service: ftp
      permanent: true
      state: enabled
  - name: replace line
    lineinfile:
      path: /etc/vsftpd/vsftpd.conf
      regexp: '^anonymous_enable='
      line: anonymous_enable=YES
  - name: Restart the firewalld service to load in the firewall changes
    service:
      name: firewalld
      state: restarted
  - name: Restart vsftpd
    service:
      name: vsftpd
      state: restarted

``` 

Para instalar apache y vsftpd considerar crear un nuevo playbook que involucre ambos contenidos por ejemplo crear un playbook de nombre **install_apache_and_vsftpd.yaml** con el siguiente contenido:

```
---
- name: This sets up an httpd webserver
  hosts: all
  tasks:
  - name: Install apache packages
    yum:
      name: httpd
      state: present
  - name: ensure httpd is running
    service:
      name: httpd
      state: started
  - name: Open port 80 for http access
    firewalld:
      service: http
      permanent: true
      state: enabled
  - name: Open port 443 for https access
    firewalld:
      service: https
      permanent: true
      state: enabled
  - name: Restart the firewalld service to load in the firewall changes
    service:
      name: firewalld
      state: restarted

- name: This sets up an vsftp webserver
  hosts: all
  tasks:
  - name: Install vsftpd packages
    yum:
      name: vsftpd
      state: present
  - name: ensure vsftpd is running
    service:
      name: vsftpd
      state: started
  - name: Open port 21 for ftp access
    firewalld:
      service: ftp
      permanent: true
      state: enabled
  - name: replace line
    lineinfile:
      path: /etc/vsftpd/vsftpd.conf
      regexp: '^anonymous_enable='
      line: anonymous_enable=YES
  - name: Restart the firewalld service to load in the firewall changes
    service:
      name: firewalld
      state: restarted
  - name: Restart vsftpd
    service:
      name: vsftpd
      state: restarted
```