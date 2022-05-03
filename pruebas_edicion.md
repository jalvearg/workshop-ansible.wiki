# Integracion con GIT

Git es un sistema de control de versiones distribuido. Esto significa que un clon local del proyecto es un repositorio de control de versiones completo. Estos repositorios locales plenamente funcionales permiten trabajar sin conexión o de forma remota fácilmente. Los desarrolladores confirman su trabajo localmente y, a continuación, sincronizan su copia del repositorio con la copia en el servidor. Este paradigma es distinto del control de versiones centralizado, donde los clientes deben sincronizar el código con un servidor antes de crear nuevas versiones.

La flexibilidad y popularidad de Git lo convierten en una excelente opción para cualquier equipo. Muchos desarrolladores y egresados de la universidad ya saben cómo usar Git. La comunidad de usuarios de Git ha creado muchos recursos para entrenar a los desarrolladores y la popularidad de Git facilita la ayuda cuando es necesario. Casi todos los entornos de desarrollo tienen compatibilidad con Git y las herramientas de línea de comandos de Git se ejecutan en todos los sistemas operativos principales.

<br><strong>Ventajas de Git</strong>

<br>Desarrollo simultáneo
<br>Todos tienen su propia copia local de código y pueden trabajar simultáneamente en sus propias ramas. Git funciona sin conexión, ya que casi todas las operaciones son locales.


<br>Versiones más rápidas
<br>Las ramas permiten un desarrollo flexible y simultáneo. La rama principal contiene código estable y de alta calidad del que se libera. Las ramas de características contienen trabajo en curso, que se combinan en la rama principal tras la finalización. Al separar la rama de versión del desarrollo en curso, es más fácil administrar el código estable y enviar actualizaciones más rápidamente.


<br>Integración integrada
<br>Debido a su popularidad, Git se integra en la mayoría de las herramientas y productos. Cada IDE principal tiene compatibilidad integrada con Git y muchas herramientas admiten integración continua, implementación continua, pruebas automatizadas, seguimiento de elementos de trabajo, métricas e integración de características de informes con Git. Esta integración simplifica el flujo de trabajo diario.


<br>Soporte técnico de la comunidad sólida
<br>Git es de código abierto y se ha convertido en el estándar de facto para el control de versiones, por lo que no hay escasez de herramientas y recursos disponibles para que los equipos los aprovechen. El volumen de compatibilidad de la comunidad con Git en comparación con otros sistemas de control de versiones facilita la ayuda cuando es necesario.


<br>Git funciona con cualquier equipo
<br>El uso de Git con una herramienta de administración de código fuente puede aumentar la productividad de un equipo al fomentar la colaboración, aplicar directivas, automatizar procesos y mejorar la visibilidad y la rastreabilidad del trabajo. El equipo puede establecerse en herramientas individuales para el control de versiones, el seguimiento de elementos de trabajo y la integración e implementación continuas. O bien, pueden elegir una solución como GitHub o Azure DevOps que admita todas estas tareas en un solo lugar.


<br>Solicitudes de incorporación de cambios
<br>Use las solicitudes de extracción para analizar los cambios de código con el equipo antes de combinarlos en la rama principal. Los debates de las solicitudes de extracción son muy valiosos para garantizar la calidad del código y aumentar el conocimiento en todo el equipo. Plataformas como GitHub y Azure DevOps ofrecen una experiencia de solicitud de extracción completa en la que los desarrolladores pueden examinar los cambios de archivos, dejar comentarios, inspeccionar confirmaciones, ver compilaciones y votar para aprobar el código.


<br>Directivas de rama
<br>Los equipos pueden configurar GitHub y Azure DevOps para aplicar flujos de trabajo y procesos coherentes en todo el equipo. Pueden configurar directivas de rama para asegurarse de que las solicitudes de extracción cumplen los requisitos antes de su finalización. Las directivas de rama protegen ramas importantes al evitar inserciones directas, requerir revisores y garantizar compilaciones limpias.



**Creando un usuario en GIT**

Para completar el capitulo, los alumnos tendran a su disposicion un servidor de GOGS en la direccion url http://192.168.10.190:3000 o http://classroom.opennova.pe:3000. Para crear un nuevo usuario podra ingresar a la pagina y hacer click sobre el boton de registro
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible029.png?raw=true"></p>

Ingresara los datos de su registro
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible030.png?raw=true"></p>

Con el registro listo podra iniciar sesion en la plataforma
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible031.png?raw=true"></p>

Podra crear un nuevo repositorio con el boton +
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible032.png?raw=true"></p>


Nombramos el repositorio, para completar los laboratorios dejamos el repositorio como publico
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible033.png?raw=true"></p>

Con el repositorio creado, copiamos el url del repositorio para administrarlo via comandos en los siguientes pasos
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible034.png?raw=true"></p>

**Inicializando el repositorio GIT**

Para inicializar el repositorio creado en el paso anterior, usaremos la linea de comandos desde el serverX considerando el usuario alumnoX en el repositorio tower.

```
mkdir tower
cd tower
touch README.md
echo "Primer GIT del alumno" > README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin http://192.168.10.190:3000/alumno08/tower.git
git push -u origin master
```
Validamos la inicializacion del git
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible035.png?raw=true"></p>

**Actualizando el repositorio GIT**

Para agregar nuevos archivos al repositorio, usamos el siguiente procedimiento, considerando que quisiera agregar los archivos /etc/hosts y /etc/fstab


```
cd tower
cp /etc/fstab .
cp /etc/hosts .
git add *
git commit -m "Actualizacion 01" *
git push -u origin master
```

Validamos la actualizacion del git
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible036.png?raw=true"></p>

Para borrar archivos del git usamos

```
cd tower
git rm fstab
git commit -m "Actualizacion 02" fstab
git push -u origin master

```
Validamos la actualizacion del git
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible037.png?raw=true"></p>


Si quisieramos obtener la informacion del git usamos los comandos

```
cd /tmp
git clone http://192.168.10.190:3000/alumno08/tower.git
cd tower
ls -l
```

# Laboratorio 01
<br>Cree un usuario alumnoX en el git server http://192.168.10.190:3000 donde X es su nuemro de alumno
<br>Cre un repositorio llamado tower con acceso publico
<br>Agregue los archivos /etc/fstab /etc/hosts /etc/redhat-release en su repositorio
<br>Cree una copia de su repositorio publico en /tmp
<br>Cree un repositorio privado llamado ansible
<br>Agregue algunos playbooks en su repositorio privado(instalacion e desinstalacion de apache)
<br>Cree una copia de su repositorio privado en /tmp
<br>

**Creando proyectos con contenido de GIT**

En lugar de crear espacio de trabajo en la ruta /var/lib/awx/projects podemos importar los playbooks desde un GIT que sea gestionado por un area de desarrollo con experiencia en el formato yaml a fin de facilitar el ciclo de pruebas y certificacion de los playbooks. Ansible Tower permite crear proyectos del tipo GIT para ellos necesatamos un git de preferencia privado. El primer paso es crear una credencial que permita el acceso seguro al GIT. En la seccion credenciales agregamos uno nuevo con el boton +
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible038.png?raw=true"></p>

Creamos la nueva credencial con el tipo FUENTE DE CONTROL y las credenciales de acceso del git
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible039.png?raw=true"></p>

Luego agregamos un nuevo proyecto
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible040.png?raw=true"></p>

Ingresamos los datos del proyecto considerando las credenciales creadas anterioremente y otros datos propios del repositorio GIT
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible041.png?raw=true"></p>

Con el proyecto git listo, creamos una nueva plantilla de trabajo
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible042.png?raw=true"></p>

Al crear la nueva plantilla de trabajo, seleccionamos el proyecto de git y vemos que los playbooks en el ya estan disponibles
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible043.png?raw=true"></p>

Con estos procedimientos ya puede usar el GIT para cargar sus playbooks al proyecto de ansible tower, en caso algun playbooks se actulice pero no aparesca en la plataforma, puede actualizar de forma inmediata con el boton refrescar en el proyecto
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible044.png?raw=true"></p>

# Laboratorio 02
<br>Desinstale el apache en el grupo de servidor PROD(node81 y node82) con el comando yum remove httpd
<br>Agregue a su repositorio GIT privado llamado ansible los playboks de instalar y desinstalar apache
<br>Cree una credencial de acceso a su git privado llamado GitUserX con los accesos a su git privado
<br>Cree un proyecto llamado GitAnsibleX que incluya los datos de su repositorio privado
<br>Cree las plantillas de trabajo "Git Install Apache X" y "Git Uninstall Apache X" que puedan ejecutar las tareas desde los playbooks de su git personal
<br>Logueese como un usuario no admin y ejecute las tareas definidas en las plantillas de trabajo
<br>

<strong><h1>¿Qué es una organización?</h1></strong>

<p>Una organización es una colección lógica de usuarios , equipos , proyectos e inventarios , y es el nivel más alto en la jerarquía de objetos de Tower.</p>

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible004.png?raw=true"></p>

<br>Puede crear una nueva organización seleccionando el botón +.
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible005.png?raw=true"></p>

Una organización tiene varios atributos que se pueden configurar:

Ingrese el nombre de su organización (requerido).
Ingrese una descripción para la organización.
Introduzca un grupo de instancias en el que ejecutar esta organización.
Seleccione de la lista del menú desplegable un entorno Ansible virtual personalizado en el que ejecutar esta organización. Este campo solo está presente si se crearon previamente entornos personalizados. Consulte Uso de virtualenv con Ansible Tower en la Guía de actualización y migración de Ansible Tower .

El número máximo de hosts solo lo puede editar un superusuario para establecer un límite superior en la cantidad de hosts de licencia que puede tener una organización. Establecer este valor en 0 significa que no hay límite.

# Laboratorio 02: Crear una organización Tower
<br>- Crear una nueva organizacion llamada LABX donde X es su numero de alumno.
<br>- La organización debera estar limitada a 50 estaciones y debera ser parte de la instancia tower.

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

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible007.png?raw=true"></p>


Al hacer clic en Usuarios (junto a Detalles al ver su organización), se muestran todos los Usuarios asociados con esta Organización. Un usuario es alguien con acceso a Tower con roles y credenciales asociados. Agregar un usuario a una organización lo agrega solo como miembro, la especificación de un rol para el usuario se puede hacer en la pestaña Permisos , como se muestra en el ejemplo a continuación.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible008.png?raw=true"></p>

Al hacer clic en un usuario, aparecen los detalles de ese usuario, lo que le permite revisar, otorgar, editar y eliminar los permisos asociados para ese usuario.

Para agregar un usuario a una organización, el usuario ya debe estar creado en Tower. Para agregar usuarios existentes a la Organización:

Haga clic en el boton +.

Seleccione uno o más usuarios de la lista de usuarios disponibles haciendo clic en la casilla de verificación junto a los usuarios para agregarlos como miembros de la organización.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible009.png?raw=true"></p>

Al hacer clic en Permisos (junto a Usuarios cuando visualiza su organización), le permite administrar fácilmente los permisos para esta organización.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible010.png?raw=true"></p>


# Laboratorio 03: Crear Usuarios
<br>- Crear los siguientes usuarios en su organizacion, considerando que X es su numero de alumno
<br>   - primera letra de su nombre+apellido = Administrador de la plataforma
<br>   - adminX = Administrador de la organizacion LabX
<br>   - userX = Ejecutor de la organizacion LabX

## **Crear el entorno de trabajo entre el servidor y los nodos gestionados**

1. Crear el usuario ansible en el nodo de gestion o tower y asignarle el password redhat, valide el UID del usuario para mantener ese mismo UID en los clientes.
```
[root@server08 ~]# useradd ansible
[root@server08 ~]# id ansible
uid=1000(ansible) gid=1000(ansible) groups=1000(ansible)
[root@server08 ~]# echo "redhat" | passwd --stdin ansible
```


2. Configurarle permisos sudo al usuario ansible en el nodo de control
```
[root@server08 ~]# echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible
[root@server08 ~]# cat /etc/sudoers.d/ansible
ansible ALL=(ALL)       NOPASSWD: ALL
```

3. Crear par de llaves ssh para el usuario ansible
```
[root@server08 ~]# su - ansible
[root@server08 ~]# ssh-keygen -t rsa -f ~/.ssh/id_rsa -N ""
```

4. Instalar Python en el nodo administrado

```
[root@node81 ~]# subscription-manager repos --enable=ansible-2.9-for-rhel-8-x86_64-rpms
[root@node81 ~]# yum install platform-python -y
```

5. Crear el usuario ansible en el nodol y asignarle el password redhat, verifique que el UID es el mismo del servidor, en caso de no coincidir pida apoyo al instructor.

```
[root@node81~]# useradd ansible
[root@node81 ~]# id ansible
uid=1000(ansible) gid=1000(ansible) groups=1000(ansible)
[root@node81 ~]# echo "redhat" | passwd --stdin ansible
```

6. Configurarle permisos sudo al usuario ansible en el nodo de control
```
[root@node81 ~]# echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible

[root@node81 ~]# cat /etc/sudoers.d/ansible
ansible ALL=(ALL)       NOPASSWD: ALL
```

Repita los pasos 4 5 y 6 en cada cliente de su infraestructura, nodeX1, nodeX2, nodeX3 y nodeX4

7. Copiar las llaves SSH desde el servidor hacia los clientes ingresando la clave redhat
```
[ansible@server08 ~]# ssh-copy-id ansible@node81.opennova.pe
[ansible@server08 ~]# ssh-copy-id ansible@node82.opennova.pe
[ansible@server08 ~]# ssh-copy-id ansible@node83.opennova.pe
[ansible@server08 ~]# ssh-copy-id ansible@node84.opennova.pe
```

8. Valide la conexion sin contraseña entre el server y los clients
```
[ansible@server08 ~]$ ssh node81.opennova.pe "hostname"
node81.opennova.pe
[ansible@server08 ~]$ ssh node82.opennova.pe "hostname"
node82.opennova.pe
[ansible@server08 ~]$ ssh node83.opennova.pe "hostname"
node83.opennova.pe
[ansible@server08 ~]$ ssh node84.opennova.pe "hostname"
node84.opennova.pe
```

# Laboratorio 04: Configurando clientes ansible
<br>- Prepare los clientes ansible en sus estaciones nodeX1, nodeX2, nodeX3 y nodeX4 para que sean gestionados por el server0X.


<strong><h1>Credenciales</h1></strong>

<p>Tower utiliza las credenciales para la autenticación al iniciar trabajos en máquinas, sincronizar con fuentes de inventario e importar contenido de proyectos desde un sistema de control de versiones.</p>

<p>Puede otorgar a los usuarios y equipos la capacidad de usar estas credenciales, sin realmente exponer la credencial al usuario. Si tiene un usuario que se traslada a un equipo diferente o abandona la organización, no tiene que volver a introducir la clave en todos sus sistemas solo porque esa credencial estaba disponible en Tower.</p>

Para crear una nueva credencial:

Haga clic en el botón + ubicado en la esquina superior derecha de la pantalla Credenciales.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible011.png?raw=true"></p>

Ingrese el nombre de su nueva credencial en el campo Nombre .

Opcionalmente, ingrese o seleccione el nombre de la organización a la que está asociada la credencial.

Ingrese o seleccione el tipo de credencial que desea crear. Para nuestro laboratorio sera credencial del tipo maquina.

<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible012.png?raw=true"></p>

Ingrese los detalles apropiados según el tipo de credencial seleccionado, como se describe en la siguiente sección, Tipos de credenciales. Para nuestro laboratorio usamos el usuario ansible con la clave redhat.

Haga clic en Guardar cuando termine.

# Laboratorio 05: Creando credenciales
<br>- Cree la credencial llamada AnsibleX el cual es del tipo Maquina con usuario ansible, clave redhat y esta asociada a la organizacion LabX

<strong><h1>Inventarios</h1></strong>

<p>Un inventario es una colección de hosts contra los que se pueden iniciar trabajos, al igual que un archivo de inventario de Ansible. Los inventarios se dividen en grupos y estos grupos contienen los hosts reales. Los grupos pueden obtenerse manualmente, ingresando nombres de host en Tower, o desde uno de los proveedores de nube admitidos por Ansible Tower.</p>

Para crear un inventario manual vamos a la seccion inventarios y agregamos un inventario nuevo
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible013.png?raw=true"></p>

Es importante asociar el nuevo invetario a una organizacion y una instancia
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible014.png?raw=true"></p>

Ingresamos a la seccion de servidores y agregamos un servidor
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible015.png?raw=true"></p>

Agregamos al primer cliente de nuestra infra
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible016.png?raw=true"></p>

Repetimos el proceso hasta tener los nodos X1 hasta X4
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible017.png?raw=true"></p>

Validamos la disponibilidad de los nodos seleccionando los 4 nodos y dandole click al boton de ejecutar comandos
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible018.png?raw=true"></p>

Seleccionamos el modulo PING y la credencial de los pasos anteriores
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible019.png?raw=true"></p>

Varifique que la salida del sistema indique que los 4 nodos son alcanzables

# Laboratorio 06: Creando Inventarios
<br>- Cree un inventario general llamado LinuxServers08 que incluya sus 4 nodos clientes
<br>- Valide que los 4 nodos gestionados sean accesibles a traves del modulo PING


<strong><h1>Proyectos</h1></strong>

<p>Un proyecto es una colección lógica de playbooks representados en Tower.</p>

Creamos un proyecto nuevo, primero debemos definir un espacio de trabajo, para ello creamos una carpeta en nuestro servidor

```
[root@server08 ~]$ cd /var/lib/awx/projects/
[root@server08 ~]$ mkdir test08
[root@server08 ~]$ chown awx.awx test08
``` 

Ahora que tenemos el espacio de trabajo del proyecto podemos ingresar a la interface web
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible020.png?raw=true"></p>

Creamos un nuevo proyecto recordando asociarloa una organizacion, siendo el punto critico de este laboratorio que sea un proyecto manual que apuntara al recurso creado en el paso anterior
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible021.png?raw=true"></p>

# Laboratorio 07: Creando Proyectos
<br>- Utilizando el terminal de linux en su servidor, cree un espacio de trabajo para su proyecto TestX
<br>- Cree el proyecto TestX que pertenesca a su organizacion LabX

<strong><h1>Ejecutando Trabajos</h1></strong>

<p>Una vez creado todos los recurosos minimos dentro de nuestra organizacion, podemos crear trabajos que agrupen nuestros recursos minimos, para ello vamos a la seccion de plantillas, pero necesitamos poblar nuestro recurso con algunos playbooks desarrollados en capitulos previos de esta capacitacion, para efectos de este laboratorio cargamos los playbooks de instalar y desinstlar apache</p>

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
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible022.png?raw=true"></p>


Creamos la plantilla de trabajo indicando el nombre,inventario, proyecto, playbook de instalacion de apache y la credencial
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible023.png?raw=true"></p>

Tambien debemos activar el check de elevacion de privilegios
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible024.png?raw=true"></p>

De la misma manera creamos una plantilla de trabajo para la desintalacion de apache, pero con el playbook de desinstalar y con el check de privilegios
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible025.png?raw=true"></p>

Nos deslogueamos con el uuario admin y nos logueamos con el usuaro userX sin privilegios administrativos creado en pasos previos e ingresamos a la seccion de plantillas.

Ejecutamos la plantilla de instalacion
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible026.png?raw=true"></p>

Verificamos la correcta ejecucion de la tarea, tambien podemos abrir navegadores web y validar el acceso del webserver

Ejecutamos la plantilla de desinstalacion
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible027.png?raw=true"></p>

Verificamos que los servidores ya no tienen acceso web

# Laboratorio 08: Ejecutando tareas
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
