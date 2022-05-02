7. Crear un rol llamado apache y configurarlo con los siguientes archivos:
<br> Crear el directorio roles dentro del espacio de trabajo /home/user/
```
[ansible@tower ansible]$ pwd
/home/ansible/ansible
[ansible@tower ansible]$ mkdir roles
[ansible@tower ansible]$ cd roles/
```

Agregar la directiva roles_path dentro del archivo ansible.cfg del espacio de trabajo
```
[ansible@tower ansible]$ pwd
/home/ansible/ansible
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = ansible
ask_pass = False
roles_path = ./roles:/usr/share/ansible/roles:/etc/ansible/roles

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Crear un rol de nombre apache dentro del espacio de trabajo /home/ansible/ansible/roles

```
[ansible@tower ansible]$ cd roles/

[ansible@tower roles]$ ansible-galaxy init apache
- Role apache was created successfully

[ansible@tower roles]$ tree apache/
apache/
├── defaults
│   └── main.yml
├── files
├── handlers
│   └── main.yml
├── meta
│   └── main.yml
├── README.md
├── tasks
│   └── main.yml
├── templates
├── tests
│   ├── inventory
│   └── test.yml
└── vars
    └── main.yml
```

Dentro del directorio tasks agregar la siguiente información dentro del archivo main.yml:
```
- name: "Install httpd package on prod servers"
  yum:
    name: "{{ web_pkg }}"
    state: present

- name: "Install firewalld package on prod servers"
  yum:
    name: "{{ fw_pkg }}"
    state: present

- name: "Create a custom index.html from jinja2 template"
  template:
    src: index.j2
    dest: /var/www/html/index.html
    owner: apache
    group: apache
    mode: '0644'

- name: "Startup httpd service on prod servers"
  service:
    name: "{{ web_svc }}"
    state: started
    enabled: yes

- name: "Startup firewalld service on prod servers"
  service:
    name: "{{ fw_svc }}"
    state: started
    enabled: yes

- name: "Open port 80/tcp on firewalld"
  firewalld:
   service: "{{ fw_svc_name }}"
   permanent: yes
   immediate: yes
   state: enabled
```

Dentro del directorio templates agregar la siguiente información dentro del archivo index.j2:
```
Testing webserver on {{ ansible_facts.fqdn }} with ip address {{ ansible_facts.default_ipv4.address }}
```

Dentro del directorio vars agregar la siguiente información dentro del archivo main.yml
```
web_pkg: httpd
web_svc: httpd
fw_pkg: firewalld
fw_svc: firewalld
fw_svc_name: http
```

Crear un playbook de nombre main_role_apache.yaml dentro del espacio de trabajo /home/USER/ con la siguiente información:
```
---
- name: Install Apache from roles
  hosts: prueba
  roles:
    - role: apache
```

Ejecutar el playbook main_role_apache.yaml desde el espacio de trabajo /home/ansible/ansible
```
[ansible@tower ansible]$ ansible-playbook main_role_apache.yaml

PLAY [Install Apache from roles] ********************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [apache : Install httpd package on prod servers] ***********************************************************************************************
changed: [prueba01.local]

TASK [apache : Install firewalld package on prod servers] *******************************************************************************************
ok: [prueba01.local]

TASK [apache : Create a custom index.html from jinja2 template] *************************************************************************************
changed: [prueba01.local]

TASK [apache : Startup httpd service on prod servers] ***********************************************************************************************
changed: [prueba01.local]

TASK [apache : Startup firewalld service on prod servers] *******************************************************************************************
ok: [prueba01.local]

TASK [apache : Open port 80/tcp on firewalld] *******************************************************************************************************
changed: [prueba01.local]

PLAY RECAP ******************************************************************************************************************************************
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Validar que el servicio web este accesible en el nodoX4 correspondiente y contenta el mensaje indicado en el template index.j2
```
[ansible@tower ansible]$ curl -si http://prueba01.local
HTTP/1.1 200 OK
Date: Tue, 02 Nov 2021 00:04:28 GMT
Server: Apache/2.4.37 (Red Hat Enterprise Linux)
Last-Modified: Tue, 02 Nov 2021 00:03:02 GMT
ETag: "5e-5cfc30462a921"
Accept-Ranges: bytes
Content-Length: 94
Content-Type: text/html; charset=UTF-8

Testing webserver on prueba01.local.10.168.192.in-addr.arpa with ip address 192.168.10.94
```

8. Instalar roles del paquete rhel-system-roles los cuales habilitara algunos roles:
```
[ansible@tower ansible]$ sudo yum install rhel-system-roles
Updating Subscription Management repositories.
Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)                                                                   25 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                                                 27 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                                              28 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.9 for RHEL 8 x86_64 (RPMs)                                                                  24 kB/s | 2.1 kB     00:00
Dependencies resolved.
=====================================================================================================================================================
 Package                             Architecture             Version                       Repository                                          Size
=====================================================================================================================================================
Installing:
 rhel-system-roles                   noarch                   1.0.1-1.el8                   rhel-8-for-x86_64-appstream-rpms                   1.1 M

Transaction Summary
=====================================================================================================================================================
Install  1 Package

Total download size: 1.1 M
Installed size: 7.0 M
Is this ok [y/N]: y
Downloading Packages:
rhel-system-roles-1.0.1-1.el8.noarch.rpm                                                                             836 kB/s | 1.1 MB     00:01
-----------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                835 kB/s | 1.1 MB     00:01
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                             1/1
  Installing       : rhel-system-roles-1.0.1-1.el8.noarch                                                                                        1/1
  Verifying        : rhel-system-roles-1.0.1-1.el8.noarch                                                                                        1/1
Installed products updated.
Uploading Tracer Profile

Installed:
  rhel-system-roles-1.0.1-1.el8.noarch

Complete!
```
Validar que tengamos los roles accesibles
```
[ansible@tower ansible]$ ansible-galaxy list
# /home/ansible/ansible/roles
- apache, (unknown version)
# /usr/share/ansible/roles
- linux-system-roles.certificate, (unknown version)
- linux-system-roles.crypto_policies, (unknown version)
- linux-system-roles.ha_cluster, (unknown version)
- linux-system-roles.kdump, (unknown version)
- linux-system-roles.kernel_settings, (unknown version)
- linux-system-roles.logging, (unknown version)
- linux-system-roles.metrics, (unknown version)
- linux-system-roles.nbde_client, (unknown version)
- linux-system-roles.nbde_server, (unknown version)
- linux-system-roles.network, (unknown version)
- linux-system-roles.postfix, (unknown version)
- linux-system-roles.selinux, (unknown version)
- linux-system-roles.ssh, (unknown version)
- linux-system-roles.sshd, (unknown version)
- linux-system-roles.storage, (unknown version)
- linux-system-roles.timesync, (unknown version)
- linux-system-roles.tlog, (unknown version)
- rhel-system-roles.certificate, (unknown version)
- rhel-system-roles.crypto_policies, (unknown version)
- rhel-system-roles.ha_cluster, (unknown version)
- rhel-system-roles.kdump, (unknown version)
- rhel-system-roles.kernel_settings, (unknown version)
- rhel-system-roles.logging, (unknown version)
- rhel-system-roles.metrics, (unknown version)
- rhel-system-roles.nbde_client, (unknown version)
- rhel-system-roles.nbde_server, (unknown version)
- rhel-system-roles.network, (unknown version)
- rhel-system-roles.postfix, (unknown version)
- rhel-system-roles.selinux, (unknown version)
- rhel-system-roles.ssh, (unknown version)
- rhel-system-roles.sshd, (unknown version)
- rhel-system-roles.storage, (unknown version)
- rhel-system-roles.timesync, (unknown version)
- rhel-system-roles.tlog, (unknown version)
# /etc/ansible/roles
```

<h1>Qué es Ansible Tower</h1>
<p>
<strong>Meta:</strong>
<br>- Entender el proceso de instalación de la solución Red Hat Ansible Tower así como el diseño sugerido para una correcta implementación.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Instalación de Red Hat Ansible(Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Validación de pre-requisitos para la instalación de Red Hat Ansible Tower.(Teórico)
<br>- Instalación de Red Hat Ansible. (Demostración)
</p>
<p>
<strong>Laboratorios:</strong>
<br>- Instalación de Red Hat Ansible Tower
</p>

# Validación de pre-requisitos para la instalación de Red Hat Ansible Tower

Ansible Tower tiene los siguientes requisitos:

Sistemas operativos compatibles:

Red Hat Enterprise Linux 6 de 64 bits

Red Hat Enterprise Linux 7 de 64 bits

Red Hat Enterprise Linux 8 de 64 bits

CentOS 6 de 64 bits

CentOS 7 de 64 bits

CentOS 8 de 64 bits

Ubuntu 12.04 LTS de 64 bits

Ubuntu 14.04 LTS de 64 bits



La última versión estable de Ansible


2 GB de RAM como mínimo (se recomiendan más de 4 GB de RAM)

2 GB de RAM (mínimo y recomendado para instalaciones de prueba de Vagrant)
Se recomiendan 4 GB de RAM por cada 100 bifurcaciones
Disco duro de 20 GB

Se requiere soporte de 64 bits (kernel y tiempo de ejecución)



Para Amazon EC2:

Tamaño de instancia de m3. Mediano o mayor
Un tamaño de instancia de m3.xlarge o mayor si hay más de 100 hosts
Para configuraciones HA MongoDB:

Si planea ejecutar MongoDB, las siguientes pautas proporcionan una estimación aproximada de la cantidad de espacio requerido. El cálculo básico es:

(number of hosts in inventory) * (number of scans) * (average module fact size) * (number of modules scanning)

Por ejemplo:

hosts = 1,000

número de escaneos = 365 (1 escaneo por día durante un año)

tamaño medio de los hechos del módulo = 100 kb

número de módulos = 4 (ansible, paquetes, servicios, archivos)

= 146 GB

La operación de escaneo predeterminada tiene los cuatro (4) módulos enumerados, pero puede agregar los suyos propios. Dependiendo de los tipos de módulos y del tamaño de los datos que esté recopilando, ese tamaño puede ser mayor.

**Requerimientos de puertos y firewall**

Puertos para la comunicación de satélite a Red Hat CDN
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 80 | TCP |HTTP|Servicios de administración web|
| 443 | TCP |HTTPS|Servicios de administración web seguro|
| 22| TCP |SSH|Servicios de administración remota via ssh|
| 5432| TCP | DB |Servicios de conexion a la base de datos|



# Instalación de Red Hat Ansible Tower. (Demostración)
**Verificando conectividad y resolución DNS**
```
[root@server08 ~]# ping -c1 localhost
```
```
[root@server08 ~]# ping -c1 $(hostname -f)
```
```
[root@server08 ~]# ping -c1 $(hostname -s)
```
```
[root@server08 ~]# nslookup server08.opennova.pe
Server:         192.168.10.178
Address:        192.168.10.120#53

Name:   server08.opennova.pe
Address: 192.168.10.178
```
```
[root@server08 ~]# nslookup 192.168.10.178
178.10.168.192.in-addr.arpa      name = server08.opennova.pe
```

Es buena idea indicar el el archivo /etc/hosts
<br>**\<IP\> \<FQDN Ansiblee\> \<Short name Ansible\>**
```
192.168.10.178 server08.opennova.pe server08
```
**Habilitación de conexiones de un cliente a un servidor satélite**
```
[root@server08 ~]# firewall-cmd \
--add-port="80/tcp" --add-port="443/tcp" \
--add-port="22/tcp" --add-port="5432/tcp"
```
```
[root@server08 ~]# firewall-cmd --runtime-to-permanent
```
```
[root@server08 ~]# firewall-cmd --list-all
```
<br>**Instalacion**

Registrar el servidor a un sistema que permita el acceso a repositorios de paquetes como Satellite
```
[root@server08 ~]# curl --insecure --output katello-ca-consumer-latest.noarch.rpm https://satellite.opennova.pe/pub/katello-ca-consumer-latest.noarch.rpm
[root@server08 ~]# yum localinstall katello-ca-consumer-latest.noarch.rpm
[root@server08 ~]# subscription-manager register --org="OpenNova" --activationkey="RHEL8"
[root@server08 ~]# subscription-manager attach --auto
[root@server08 ~]# subscription-manager repos --enable=ansible-2.9-for-rhel-8-x86_64-rpms
```
**Borrar metadata yum**
```
[root@server08 ~]# yum clean all
```
**Verificar repositorios configurados**
``` 
[root@server08 ~]# yum repolist enabled
```

Validamos que el sistema tenga al menos los siguientes repositorios

ansible-2.9-for-rhel-8-x86_64-rpms

rhel-8-for-x86_64-appstream-rpms

rhel-8-for-x86_64-baseos-rpms


**Realizar una lista de paquetes necesarios para la administración de la maquina virtual.**

```
[root@server08 ~]# yum install ansible git
```


**Actualizar el sistema en conjunto y reiniciar**

```
[root@server08 ~]# yum update
```

```
[root@server08 ~]# reboot
```

**Instalar Red Hat Ansible Tower**

Descargamos desde el ftp del salon el instalador de Ansible Tower y descomprimirlo

<br>`[root@server08 ~]# wget ftp://classroom.opennova.pe/ansible-automation-platform-setup-bundle-1.2.5-1.tar.gz`
<br>`[root@server08 ~]# tar -xzvf ansible-automation-platform-setup-bundle-1.2.5-1.tar.gz`
<br>`[root@server08 ~]# cd ansible-automation-platform-setup-bundle-1.2.5-1`

Modificar el archivo inventory para que pueda uztomizar las claves de admin y de awx a redhat

<br>`[root@server08 ~]# vi inventory`


Ejecutar el instalador con

<br>`[root@server08 ~]# ./setup.sh`

**Nota: Para evitar problemas de perdida de conectividad hacia la terminar virtual se recomienda ejecutar elprocedimiento de instalación por screen**
<br>**Instalar screen**
```
[root@satellite ~]# yum install -y screen
```
**Generar un alias de conexión screen**
```
[root@satellite ~]# screen -S jaime 
```
**Listar conexión screen, identificar el id ejemplo: 3081**
```
[root@satellite ~]# screen -ls
There is a screen on:
        3081.jaime      (Attached)
1 Socket in /var/run/screen/S-root.
```
**En caso de des-conexión abrir otro terminal y ejecutar el comando indicado para restablecer la conexión, recordar poner el id que se genere en su terminal**
```
[root@server08 ~]# screen -r 3081
```

**Abrir puertos de firewall**

Abrir los puertos del firewall correspondiente al acceso HTTP, HTTPS y SSH, opcionalmente el puerto 5432 es necesario solo si se trabaja con bases de datos externas

```
[root@server08 ~]# firewall-cmd \
--add-port="80/tcp" --add-port="443/tcp" \
--add-port="22/tcp" --add-port="5432/tcp"
```

En este punto indicar a su instructor que active la plataforma de Ansible Tower con una suscripcion de prueba, luego ingresar con un navegador web para validar su instalacion
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans02.png?raw=true"></p>



# Laboratorio: Instalando Red Hat Ansible Tower

<br>**1. Instalar Red Hat Ansible Tower utilizando el procedimiento INSTALACIÓN**
<br>- Utilizar el procedimiento indicado en la explicación.
<br>- Solicite a su instructor la activacion de su instalacion.
<br>- Una vez finalizada la instalación logearse con el usuario: admin password: redhat



<h1>Operaciones avanzadas con Ansible Tower</h1>
<p>
<strong>Meta:</strong>
<br>- Entender los proceso avanzados con Ansible tower, como la integracion con GIT, formularios, worksflows, etc.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Realizar operaciones avanzadas con Red Hat Ansible Tower(Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- GIT y worksflows.(Teórico)
<br>- Instalación de Red Hat Ansible. (Demostración)
</p>
<p>
<strong>Laboratorios:</strong>
<br>- Operaciones avanzadas con Ansible Tower 
</p>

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




**Creando proyectos con contenido de GIT**



# Uso de formularios

**Creando un formulario con variables**

Podemos inyectar variables a los playbooks desde ansible tower, para ello tenemos la facilidad del uso de formularios, asi la ejecucion se hace mas dinamica, para ello primero creamos un playbook que cree un archivo de configuracion en el servidor ansible

```
[root@server08 ~]# cd /var/lib/awx/projects/test08/
[root@server08 test08]# vi apache_content.yaml
---
- name: Index content
  hosts: all
  tasks:
    - copy:
        content: |
                 WebServer estatico
        dest: /var/www/html/index.html
```

Ahora creamos una nueva plantilla de trabajo llamada Apache Content el cual apuntara a nuestro playbook
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible045.png?raw=true"></p>

Ejecutamos la tarea y vemos que el index del servidor web se actualizo
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible046.png?raw=true"></p>

En este punto podemos modificar el playbook para que su contenido sea dinamico a traves de variable, en este ejemplo vamos preparar el playbook para recibir las variables nombre y apellido
```
[root@server08 test08]# vi apache_content.yaml
---
- name: Index content
  hosts: all
  tasks:
    - copy:
        content: |
                 WebServer dinamico preparado por {{ nombre }} {{ apellido }}
        dest: /var/www/html/index.html

```

Luego regresamos a la plantilla de trabajo y añadimos un formulario
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible047.png?raw=true"></p>

Agregamos la variable nombre
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible048.png?raw=true"></p>

Agregamos la variable apellido
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible049.png?raw=true"></p>

Ejecutamos la plantilla y esperemos que nos pregunte las variables a traves del formulario
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible050.png?raw=true"></p>

Verificamos el webserver
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible051.png?raw=true"></p>


Podemos modificar el playbook para que cuente con mas variables que seran enviadas por el formulario pero con variables predefinidas con lista de opciones
```
[root@server08 test08]# vi apache_content.yaml
---
- name: Index content
  hosts: all
  tasks:
    - copy:
        content: |
                 WebServer dinamico preparado por {{ nombre }} {{ apellido }} para el ambiente de {{ ambiente }}
        dest: /var/www/html/index.html

```

Modificamos el formulario para incluir la variable ambiente
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible052.png?raw=true"></p>

Ejecutamos de nuevo ingresando los datos
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible053.png?raw=true"></p>

Verificamos el servidor web
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible054.png?raw=true"></p>


# Laboratorio 03
<br>Cree una nueva plantilla de trabajo que modifique un web server, debera modificar la pagina index.html con el contenido
<br>La plantilla debera tener el check de "Preguntar al ejecutar" en el campo INVENTARIO donde debera escoger entre los inventarios PROD, DESA y QA de ejercicios anteriores
<br>EL webserver debera ser identificado por navegador si el servidor fue entregado para los ambientes de PROD, DESA o QA a traves de variables ingresadas por formulario y el nombre del alumno, se recomienda que el nombre sea una variable de texto y el ambiente de una lista de opciones
<br>Desplegar el contenido a los 4 nodos gestionados disponibles
<br>Validar la correcta ejecucion de su trabajo a traves de la consulta web a sus servidores clientes

# Laboratorio 04
<br>Cree una plantilla de trabajo que permita crear el grupo testers, devops y cualquie otro grupo en los servidores de QA a traves de un formulario donde la variable de entrada sea el grupo deseado.

Utilice el siguiente playbook
**create_group.yaml**
```
---
- name: Create Group
  hosts: all
  tasks:
  - name: Ensure group exists
    group:
      name: "{{ grupo }}"
      state: present
```

<br>Cree usuarios a traves de un formulario el cual pida el ingreso del nombre y la contraseña del usuario, apoyese en el siguiente playbook
**create_user.yaml**
```
---
- name: Create User
  hosts: all
  tasks:
  - name: Creating user
    user:
      name: "{{ user }}"
      password: "{{ password | password_hash('sha512') }}"

```

Finalmente agregue un usuario en un grupo a traves de un formulario donde se deba ingresar el usuario y el grupo, apoyse en el siguiente playbook
**add_user_to_group.yaml**
```
---
- name: add user to group
  hosts: all
  tasks:
  - name: adding existing user to group sudo
    user:
      name: "{{ user }}"
      groups: "{{ grupo }}"
      append: yes
```

Con los 3 playboos creados, proceda a crear 3 plantilla de trabajo con formularios que permitan:
<br>Crear usuarios a traves de un formulario, definiendo las variables user y password
<br>Crear un grupo a traves de un formulario, definiendo la variable grupo
<br>Asignar un grupo a un usuario a traves de un formulario, definiendo las variables user y grupo



# WorkFlows

**Que es un workflow**

Los flujos de trabajo le permiten configurar una secuencia de plantillas de trabajo dispares (o plantillas de flujo de trabajo) que pueden o no compartir inventario, guías o permisos. Sin embargo, los flujos de trabajo tienen permisos de "administración" y "ejecución", similares a las plantillas de trabajo. Un flujo de trabajo cumple la tarea de rastrear el conjunto completo de trabajos que fueron parte del proceso de liberación como una sola unidad.

Las plantillas de trabajo o flujo de trabajo se vinculan entre sí mediante una estructura en forma de gráfico denominada nodos. Estos nodos pueden ser trabajos, sincronizaciones de proyectos o sincronizaciones de inventario. Una plantilla puede formar parte de diferentes flujos de trabajo o usarse varias veces en el mismo flujo de trabajo. Se guarda una copia de la estructura del gráfico en un trabajo de flujo de trabajo cuando inicia el flujo de trabajo.

El siguiente ejemplo muestra un flujo de trabajo que contiene los tres, así como una plantilla de trabajo de flujo de trabajo:
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible061.png?raw=true"></p>

A medida que se ejecuta el flujo de trabajo, los trabajos se generan a partir de la plantilla vinculada del nodo. Los nodos que unen a una plantilla de trabajo que tiene campos-prontas conducido ( job_type, job_tags, skip_tags, limit) pueden contener esos campos, y no se le pedirá en el lanzamiento. Las plantillas de trabajo con credenciales y / o inventario solicitables, SIN valores predeterminados, no estarán disponibles para su inclusión en un flujo de trabajo.


Cree el nuevo flujo de trabajo
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible055.png?raw=true"></p>

Ingrese los datos de la plantilla
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible056.png?raw=true"></p>

Al momento de guardar la plantilla, se abrira un asistente grafico, mire como el instructor crea la plantilla con el editor grafico, donde podra ver que hay trabajos secuenciales como crear usuario y crear grupo
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible057.png?raw=true"></p>

Tambien hay trabajos paralelos como la instalacion del webserver y el ftpserver
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible058.png?raw=true"></p>

Solo cuando ambas tareas finalicen se continua con el flujo principal
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible059.png?raw=true"></p>

Cada una de las tareas independientes del flujo de trabajo tienen variables, estan deben consolidarse en un gran formulario con todas las variables
<p align="left"><img src="https://github.com/workshopopennova/workshopclaropr/blob/main/images/ansible/ansible060.png?raw=true"></p>

Antes de ejecutar el workslow, validemos que no se encuentre instalado el apache, ftp ni existen los usuarios y grupos en el inventorio seleccionado y que todos las tareas individuales del worksflow apunten al mismo inventario

Podra observar que el flujo de trabajo se completa de forma exitosa, haciendo mas facil la concentenacion de tareas


# Laboratorio 05
<br>Al igual que su instructor, cree un plantilla de flujo de trabajo compleja, se recomienda clonar sus plantillas individuales y modificar el inventario a servidores de produccion.
<br>Realice el siguiente flujo de tareas: inicie con la creacion de un usuario, luego de un grupo, luego en paralelo la instalacion de apache con su webcontent custonizado y la instalacion del ftp, cuando terminen el ftp y el web recien asigne el usuario al grupo
<br>Realice todas las operacion con variables ingresadas con formularios y en los servidores de PROD
<br>Antes de iniciar el workslow desintale el servicio httpd y vsftp e intente con usuarios y grupos que no existan en los servidores de PROD

# Respaldo y recuperacion de la plataforma
Como parte de las operaciones avanzadas en la plataforma Ansible Tower, es importante respaldar la plataforma de forma programada, para ello usamos el siguiente procedimiento 

```
mkdir /var/backup
cd /root/ansible-automation-platform-setup-bundle-1.2.5-1/
./setup.sh -e 'backup_dest=/var/backup/' -b
```

Luego borramos una plantilla de workflow en la plataforma y procedemos a restaurar desde el respaldo anterior pero ahora apuntanto no solo a la carpeta de backup sino hasta el archivo tar.gz

```
cd /root/ansible-automation-platform-setup-bundle-1.2.5-1/
./setup.sh -e 'restore_backup_file=/var/backup/tower-backup-latest.tar.gz' -r
```

# Laboratorio 06
<br>Respalde su plataforma de ansible tower
<br>Borre algunos plantillas de trabajo de su infraestructura(sin borrar los archivos .yaml o del git)
<br>Restaure su plataforma desde un respaldo anterior

# Laboratorio Propuesto
<br>Poblar su GIT privado con todos los playbooks usados en clase
<br>Crear un workflow nuevo, similar al realizado en el Laboratorio 5 pero con todos los playbooks usados desde su GIT personal, no use los playbooks desde el proyecto TestX
<br>Ejecute su workflow pero asegurandose que el servicio apache y ftp no esten instalados, en caso de estar instalado puede removerlos con yum remove httpd vsftpd y cree usuarios y grupos nuevos.


