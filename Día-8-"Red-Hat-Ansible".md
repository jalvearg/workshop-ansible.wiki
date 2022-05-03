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

# Laboratorio 06
<br>Respalde su plataforma de ansible tower.
<br>Borre algunos plantillas de trabajo de su infraestructura(sin borrar los archivos .yaml)
<br>Restaure su plataforma desde un respaldo anterior.



<h1>Operaciones avanzadas con Ansible Tower</h1>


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

# Proyectos en Ansible Tower

Los proyectos son colecciones lógicas de playbooks de ansibles en Ansible Tower. Estos playbooks residen en la instancia de Ansible Tower o en un sistema de control de versiones de código fuente compatible con Tower.

<br><strong>Creación de proyecto Gitlab </strong>

![Creación de proyecto Gitlab](https://github.com/jalvearg/workshop-wiki/blob/0dbb114ed901c7a918c76ec5e48ffca8b1637aef/images/Gitlab1.png)


![Obtencion de URL](https://github.com/jalvearg/workshop-wiki/blob/0dbb114ed901c7a918c76ec5e48ffca8b1637aef/images/Gitlab2.png)



<br><strong>Creación de credencial en ansible tower</strong>

![Creación de credencial en ansible tower](https://github.com/jalvearg/workshop-wiki/blob/0dbb114ed901c7a918c76ec5e48ffca8b1637aef/images/Gitlab-credencial.png)


<br><strong>Creación de proyecto apuntando a git </strong>


![Creación de proyecto apuntando a git](https://github.com/jalvearg/workshop-wiki/blob/0dbb114ed901c7a918c76ec5e48ffca8b1637aef/images/gitlab-proyecto-tower.png)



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