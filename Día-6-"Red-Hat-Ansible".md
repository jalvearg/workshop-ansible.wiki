<p align="center"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans01.png?raw=true" alt="ANS logo">
</p>
<h1 align="center">Red Hat Ansible</h1>
<p align="center">
<br>Workshop elaborado para el cliente TIGO - Honduras
  <br><a href="https://www.redhat.com"><strong>Red Hat</strong></a>
  <br>
  <br>
</p>

<h2>Alcance</h2>

Manual de procedimientos del workshop de la solución Red Hat Ansible versión 2.9 sobre plataforma Red Hat Enterprise Linux 8.5

<h2>Tabla de contenidos</h2>
<br>- Qué es Ansible
<br>- Qué es un playbook y como funciona un playbook
<br>- Que es Ansible Tower
<br>- Operaciones avanzadas con Ansible Tower



<h1>Ansible Automation</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans100.png?raw=true"width="800" height="400"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento Ansible Automation y Red Hat Automation Platform.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Conceptos de Ansible y Arquitectura (Teórico)
</p>
<p>
<strong>Secciones:</strong>
<br>- Introducción a Ansible. (Teórico)
<br>- Introducción a Red Hat Ansible Automation Platform. (Teórico)
<br>- Planificar setup inicial Ansible. (Demostración) 
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Introducción a Ansible. (Teórico)
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans100.jpg?raw=true"width="800" height="400"></p>

### **¿Qué es la Automatizacion de TI?**
<br>La automatización de TI o automatización de infraestructura consiste en utilizar un software para crear políticas y procesos que reduzcan o reemplacen la interacción manual con sistemas de TI.

Beneficios:
- Ahorro de costos operativos.
- Mitigar el error humano.
- Simplificar tareas repetitivas.
- Facilitar despliegues e integraciones.
- Reducción del tiempo de ejecución de tareas.
---

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans101.png?raw=true"width="600" height="400"></p>

### **¿Qué es Infraestructura como código?**
<br>
<br>La infraestructura como código (IaC) es un enfoque para la gestión de infraestructuras de sistemas de TI que se basa en el uso de archivos de configuración repetibles para generar entornos de implementación consistentes para el desarrollo de CI/CD

Tipos de IaC:
- [Terraform](https://www.terraform.io)
- [CloudFormation](https://aws.amazon.com/es/cloudformation)
- [Azure ARM](https://azure.microsoft.com/es-es/services/arm-templates/)
- [Ansible](https://www.ansible.com)
- [Chef](https://www.chef.io/products/chef-infra)
- [Puppet](https://puppet.com)
- [Saltstack](https://saltproject.io)
- otros
---
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans105.png?raw=true"width="500" height="230"></p>

### **¿Qué es Ansible?**
<br>**Ansible** es una plataforma de automatización de código abierto. Es un lenguaje de automatización simple que puede describir perfectamente una infraestructura de aplicaciones de TI en Ansible Playbooks.

- Ansible es simple.
- Ansible es potente.
- Ansible no necesita agentes.
<br>

**Arquitectura Ansible**
<br>
<br>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans103.jpg?raw=true"width="700" height="400"></p>

---

# Introducción a Red Hat Ansible Automation Platform. (Teórico)

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans102.jpg?raw=true"width="800" height="400"></p>

### **¿Qué es Red Hat Ansible Automation Platform?**
Ansible Automation Platform ofrece un marco empresarial para diseñar y gestionar la automatización de la TI según sea necesario. Además, proporciona un panel visual, control de acceso basado en funciones y herramientas de automatización que incluyen sistemas de análisis y contenido certificado y reutilizable, para que los usuarios puedan centralizar y controlar su infraestructura.

Ansible Automation Platform utiliza YAML, un lenguaje de automatización comprensible para las personas que permite que los usuarios de una empresa compartan, evalúen y gestionen el contenido de automatización. Colabore con todos los equipos y ponga en marcha sus sistemas rápidamente, gracias a los conjuntos de funciones y módulos creados previamente en los que se pueden realizar búsquedas, para que cualquier persona logre implementar la automatización.

### **Características y Beneficios**
Red Hat Ansible Automation Platform ayuda a las organizaciones a adoptar una cultura de automatización colaborativa al brindar una experiencia coherente en todas partes, basada en características adaptadas a las necesidades de todo el equipo de TI. Con la plataforma de automatización Ansible:

- Los administradores y arquitectos de TI pueden expandir más fácilmente la automatización en toda la empresa, mientras administran la política de automatización y el gobierno con el catálogo de servicios de automatización y obtienen informes en tiempo real en toda la pila con Red Hat Insights for Ansible Automation Platform.

- Los desarrolladores conservan la libertad de construir, sin la sobrecarga operativa de mantener muchas herramientas y marcos. Los entornos de ejecución brindan una experiencia consistente similar a un contenedor para la automatización de construcción y escalado, con nuevas herramientas incluidas para ayudar a construirlos y administrarlos. Las colecciones de contenido de Ansible ofrecen contenido de automatización prediseñado de más de 100 socios certificados, con soluciones disponibles para casi todos los casos de uso.

- Los administradores y operadores tienen herramientas poderosas en el controlador de automatización y el centro de automatización para administrar y compartir proyectos de automatización de manera más eficiente, con un lenguaje común y una combinación ampliamente accesible de interfaces de línea de comandos (CLI), interfaces gráficas de usuario (GUI) y interfaces de usuarios basados ​​en texto (TUI).

- Su organización puede abordar los desafíos de automatización, desde la automatización de la seguridad y la red, hasta el aprovisionamiento de infraestructura en la nube, la gestión de la configuración, la integración continua y la entrega continua (CI / CD), contenedores y más.

| Componentes de la plataforma  | Usos y beneficios |
| --- | --- |
| Ansible Core| Ansible Automation Platform está alineada con la comunidad global detrás del proyecto Ansible, con capacidades fundamentales adicionales y garantía de Red Hat que ayudan a su empresa a adoptar cómodamente la automatización en toda la organización a cualquier escala. |
| Automation controller| El plano de control de Ansible Automation Platform se denomina controlador de automatización (renombrado Ansible Tower). Incluye una interfaz de usuario (UI), control de acceso basado en roles (RBAC), flujos de trabajo y CI / CD para ayudar a su equipo a escalar. El controlador de automatización ayuda a estandarizar cómo se implementa, inicia, delega y audita la automatización. Administre el inventario, inicie y programe flujos de trabajo, realice un seguimiento de los cambios e integre en los informes, todo desde una interfaz de usuario centralizada y una interfaz de programación de aplicaciones (API) RESTful. |
| Automation execution environments| Empaquetados como contenedores, los entornos de ejecución de automatización (que reemplazan a Ansible Engine) son entornos definidos, consistentes y portátiles para ejecutar playbooks y roles de Ansible. Los entornos de ejecución ofrecen una forma sencilla y flexible de crear, reutilizar y escalar contenido de automatización.|
| Ansible Content Collections| Las colecciones de contenido de Ansible facilitan a los creadores y desarrolladores de contenido de Ansible poner en marcha la automatización más rápido. Las colecciones de contenido certificadas de Ansible están respaldadas por Red Hat y un sólido ecosistema de socios. Son bloques de construcción de contenido de automatización flexibles y confiables para una variedad de casos de uso.|
| Automation hub| El centro de automatización proporciona un lugar para que los clientes de Ansible Automation Platform encuentren, usen y extiendan rápidamente contenido que sea compatible con Red Hat y sus socios tecnológicos, para brindar tranquilidad adicional en los entornos más exigentes. El centro de automatización privado también está disponible y ofrece a los clientes un repositorio de imágenes de contenedor de sus entornos de ejecución como una instancia local de centro de automatización. |
| Ansible content tools | Ansible Automation Platform 2 incluye dos nuevas herramientas diseñadas para ayudar a que la creación y la implementación de entornos de ejecución sean una experiencia de creación más fluida. Se incluirán herramientas de contenido adicionales de Ansible en futuras versiones de la plataforma. El generador de entornos de ejecución (ansible-builder) es una herramienta de línea de comandos que ayuda a construir entornos Ansible en contenedores usando podman. Permite a los creadores y operadores de automatización crear entornos de ejecución personalizados con el contenido exacto de Ansible necesario para su automatización. El navegador de contenido de automatización (ansible-navigator) proporciona una interfaz de plataforma de nivel superior (a través de CLI o TUI) para los creadores de automatización de Ansible. Proporciona una experiencia de creación de contenido de automatización de nivel superior más coherente, coherente y predecible, diseñada para ayudar al desarrollador empresarial de Ansible. |
| Red Hat Insights for Ansible Automation Platform| Red Hat Insights for Ansible Automation Platform permite a los arquitectos rastrear y solucionar problemas de éxito en el trabajo y medir cómo los equipos coordinan los procesos de automatización en los dominios de TI. También ayuda a los operadores y administradores a mantener Red Hat Ansible Automation Platform funcionando de manera eficiente y óptima, a identificar dónde fallan trabajos específicos e informar sobre proyectos de automatización en toda la infraestructura de un extremo a otro.|
| Automation services catalog| El catálogo de servicios de automatización es un medio para que los usuarios administren, aprovisionen y retiren los recursos de automatización, para facilitar el modelado y la entrega. Brinda a los creadores de automatización y usuarios comerciales acceso de autoservicio en entornos físicos, virtuales, en la nube y de contenedores, lo que facilita la ejecución de proyectos de automatización. Simultáneamente brinda a los usuarios de automatización empresarial y de línea de negocios la gobernanza que necesitan para cumplir con los requisitos de cumplimiento y adquisiciones.|

---

# Planificar setup inicial Ansible. (Demostración)

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans106.png?raw=true"width="800" height="400"></p>
<p>

## **Requerimientos previos**

### **Control Node**

- Suscripcion valida de Red Hat Ansible Automation Platform.
- Registrarse al canal **ansible-2-for-rhel-8-x86_64-rpms** e instalar el paquete ansible con **yum install ansible**.
- Python:2 (version:2.7 o superior) o Python:3 (version:3.5 o superior), para Red Hat Enterprise Linux 8 se puede utilizar **"yum install platform-python"** del AppStream.

### **Managed Node**

- Suscripcion valida de Red Hat Enterprise Linux.
- Python:2 (version:2.6 o superior) o Python:3 (version:3.5 o superior), para Red Hat Enterprise Linux 8 se puede utilizar **"yum install platform-python"**. También se puede utilizar **"yum module install python36"**.
- Si, selinux esta habilitado en los managed nodes asegurarse que el paquete **python3-libselinux** esta instalado.

---
## **Instalar Ansible en el Control Node**

1. Listar repositorios disponibles y validar que contamos con ansible-2.9-for-rhel-8-x86_64-rpms

```
[root@tower ~]# subscription-manager repos --list

```

2. Habilitar en el nodo de control el repositorio **ansible-2.9-for-rhel-8-x86_64-rpms**
```
[root@tower ~]# subscription-manager repos --enable=ansible-2.9-for-rhel-8-x86_64-rpms
Repository 'ansible-2.9-for-rhel-8-x86_64-rpms' is enabled for this system.

[root@tower ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                   repo name
ansible-2.9-for-rhel-8-x86_64-rpms                        Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)
rhel-8-for-x86_64-appstream-rpms                          Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                             Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
satellite-tools-6.10-for-rhel-8-x86_64-rpms                Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)
```

3. Instalar Python en el nodo de control
```
[root@tower ~]# yum install platform-python -y
Updating Subscription Management repositories.
Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)                                                                  7.9 MB/s | 2.0 MB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                                                 26 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                                              43 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)                                                                  25 kB/s | 2.1 kB     00:00
Package platform-python-3.6.8-37.el8.x86_64 is already installed.
Dependencies resolved.
=====================================================================================================================================================
 Package                           Architecture             Version                            Repository                                       Size
=====================================================================================================================================================
Upgrading:
 platform-python                   x86_64                   3.6.8-38.el8_4                     rhel-8-for-x86_64-baseos-rpms                    84 k
 python3-libs                      x86_64                   3.6.8-38.el8_4                     rhel-8-for-x86_64-baseos-rpms                   7.8 M

Transaction Summary
=====================================================================================================================================================
Upgrade  2 Packages

Total download size: 7.9 M
Downloading Packages:
(1/2): platform-python-3.6.8-38.el8_4.x86_64.rpm                                                                     818 kB/s |  84 kB     00:00
(2/2): python3-libs-3.6.8-38.el8_4.x86_64.rpm                                                                         55 MB/s | 7.8 MB     00:00
-----------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                 55 MB/s | 7.9 MB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                             1/1
  Upgrading        : platform-python-3.6.8-38.el8_4.x86_64                                                                                       1/4
  Running scriptlet: platform-python-3.6.8-38.el8_4.x86_64                                                                                       1/4
  Upgrading        : python3-libs-3.6.8-38.el8_4.x86_64                                                                                          2/4
  Cleanup          : python3-libs-3.6.8-37.el8.x86_64                                                                                            3/4
  Cleanup          : platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
  Running scriptlet: platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
  Verifying        : python3-libs-3.6.8-38.el8_4.x86_64                                                                                          1/4
  Verifying        : python3-libs-3.6.8-37.el8.x86_64                                                                                            2/4
  Verifying        : platform-python-3.6.8-38.el8_4.x86_64                                                                                       3/4
  Verifying        : platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
Installed products updated.
Uploading Tracer Profile

Upgraded:
  platform-python-3.6.8-38.el8_4.x86_64                                      python3-libs-3.6.8-38.el8_4.x86_64

Complete!
```

4. Instalar ansible en el nodo de control
```
[root@tower ~]# yum install -y ansible
Updating Subscription Management repositories.
Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)                                               28 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                             29 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                          37 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)                                              29 kB/s | 2.1 kB     00:00
Dependencies resolved.
=================================================================================================================================
 Package                         Architecture      Version                   Repository                                     Size
=================================================================================================================================
Installing:
 ansible                         noarch            2.9.26-1.el8ae            ansible-2.9-for-rhel-8-x86_64-rpms             17 M
Installing dependencies:
 python3-babel                   noarch            2.5.1-5.el8               rhel-8-for-x86_64-appstream-rpms              4.8 M
 python3-cffi                    x86_64            1.11.5-5.el8              rhel-8-for-x86_64-baseos-rpms                 238 k
 python3-cryptography            x86_64            3.2.1-4.el8               rhel-8-for-x86_64-baseos-rpms                 559 k
 python3-jinja2                  noarch            2.10.1-2.el8_0            rhel-8-for-x86_64-appstream-rpms              538 k
 python3-markupsafe              x86_64            0.23-19.el8               rhel-8-for-x86_64-appstream-rpms               39 k
 python3-ply                     noarch            3.9-9.el8                 rhel-8-for-x86_64-baseos-rpms                 111 k
 python3-pycparser               noarch            2.14-14.el8               rhel-8-for-x86_64-baseos-rpms                 109 k
 python3-pytz                    noarch            2017.2-9.el8              rhel-8-for-x86_64-appstream-rpms               54 k
 python3-pyyaml                  x86_64            3.12-12.el8               rhel-8-for-x86_64-baseos-rpms                 193 k
 sshpass                         x86_64            1.06-3.el8ae              ansible-2.9-for-rhel-8-x86_64-rpms             27 k
Installing weak dependencies:
 python3-jmespath                noarch            0.9.0-11.el8              rhel-8-for-x86_64-appstream-rpms               45 k

Transaction Summary
=================================================================================================================================
Install  12 Packages

Total download size: 24 M
Installed size: 124 M
Downloading Packages:
(1/12): sshpass-1.06-3.el8ae.x86_64.rpm                                                          288 kB/s |  27 kB     00:00
(2/12): python3-pyyaml-3.12-12.el8.x86_64.rpm                                                    1.7 MB/s | 193 kB     00:00
(3/12): python3-pycparser-2.14-14.el8.noarch.rpm                                                 2.4 MB/s | 109 kB     00:00
(4/12): python3-cffi-1.11.5-5.el8.x86_64.rpm                                                     5.2 MB/s | 238 kB     00:00
(5/12): python3-cryptography-3.2.1-4.el8.x86_64.rpm                                               14 MB/s | 559 kB     00:00
(6/12): python3-ply-3.9-9.el8.noarch.rpm                                                         2.6 MB/s | 111 kB     00:00
(7/12): python3-jmespath-0.9.0-11.el8.noarch.rpm                                                 1.4 MB/s |  45 kB     00:00
(8/12): python3-pytz-2017.2-9.el8.noarch.rpm                                                     1.6 MB/s |  54 kB     00:00
(9/12): python3-markupsafe-0.23-19.el8.x86_64.rpm                                                897 kB/s |  39 kB     00:00
(10/12): python3-jinja2-2.10.1-2.el8_0.noarch.rpm                                                 12 MB/s | 538 kB     00:00
(11/12): ansible-2.9.26-1.el8ae.noarch.rpm                                                        52 MB/s |  17 MB     00:00
(12/12): python3-babel-2.5.1-5.el8.noarch.rpm                                                     45 MB/s | 4.8 MB     00:00
---------------------------------------------------------------------------------------------------------------------------------
Total                                                                                             64 MB/s |  24 MB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                         1/1
  Installing       : python3-markupsafe-0.23-19.el8.x86_64                                                                  1/12
  Installing       : python3-pytz-2017.2-9.el8.noarch                                                                       2/12
  Installing       : python3-babel-2.5.1-5.el8.noarch                                                                       3/12
  Installing       : python3-jinja2-2.10.1-2.el8_0.noarch                                                                   4/12
  Installing       : python3-jmespath-0.9.0-11.el8.noarch                                                                   5/12
  Installing       : python3-ply-3.9-9.el8.noarch                                                                           6/12
  Installing       : python3-pycparser-2.14-14.el8.noarch                                                                   7/12
  Installing       : python3-cffi-1.11.5-5.el8.x86_64                                                                       8/12
  Installing       : python3-cryptography-3.2.1-4.el8.x86_64                                                                9/12
  Installing       : python3-pyyaml-3.12-12.el8.x86_64                                                                     10/12
  Installing       : sshpass-1.06-3.el8ae.x86_64                                                                           11/12
  Installing       : ansible-2.9.26-1.el8ae.noarch                                                                         12/12
  Running scriptlet: ansible-2.9.26-1.el8ae.noarch                                                                         12/12
  Verifying        : ansible-2.9.26-1.el8ae.noarch                                                                          1/12
  Verifying        : sshpass-1.06-3.el8ae.x86_64                                                                            2/12
  Verifying        : python3-pyyaml-3.12-12.el8.x86_64                                                                      3/12
  Verifying        : python3-pycparser-2.14-14.el8.noarch                                                                   4/12
  Verifying        : python3-cffi-1.11.5-5.el8.x86_64                                                                       5/12
  Verifying        : python3-cryptography-3.2.1-4.el8.x86_64                                                                6/12
  Verifying        : python3-ply-3.9-9.el8.noarch                                                                           7/12
  Verifying        : python3-jmespath-0.9.0-11.el8.noarch                                                                   8/12
  Verifying        : python3-pytz-2017.2-9.el8.noarch                                                                       9/12
  Verifying        : python3-markupsafe-0.23-19.el8.x86_64                                                                 10/12
  Verifying        : python3-jinja2-2.10.1-2.el8_0.noarch                                                                  11/12
  Verifying        : python3-babel-2.5.1-5.el8.noarch                                                                      12/12
Installed products updated.
Uploading Tracer Profile

Installed:
  ansible-2.9.26-1.el8ae.noarch               python3-babel-2.5.1-5.el8.noarch         python3-cffi-1.11.5-5.el8.x86_64
  python3-cryptography-3.2.1-4.el8.x86_64     python3-jinja2-2.10.1-2.el8_0.noarch     python3-jmespath-0.9.0-11.el8.noarch
  python3-markupsafe-0.23-19.el8.x86_64       python3-ply-3.9-9.el8.noarch             python3-pycparser-2.14-14.el8.noarch
  python3-pytz-2017.2-9.el8.noarch            python3-pyyaml-3.12-12.el8.x86_64        sshpass-1.06-3.el8ae.x86_64

Complete!
```

Adicionalmente instalar las herramientas de trabajo con las que este familiarizado incluir vim y wget para el laboratorio.
```
[root@tower ~]# yum install net-tools bash-completion bind-utils git vim tree wget -y
```

## **Instalar Requerimientos en el Managed Node**
1. Instalar Python en el nodo administrado
```
[root@workshop-client1 ~]# yum install platform-python -y
Updating Subscription Management repositories.
Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)                                                                  7.9 MB/s | 2.0 MB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                                                 26 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                                              43 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)                                                                  25 kB/s | 2.1 kB     00:00
Package platform-python-3.6.8-37.el8.x86_64 is already installed.
Dependencies resolved.
=====================================================================================================================================================
 Package                           Architecture             Version                            Repository                                       Size
=====================================================================================================================================================
Upgrading:
 platform-python                   x86_64                   3.6.8-38.el8_4                     rhel-8-for-x86_64-baseos-rpms                    84 k
 python3-libs                      x86_64                   3.6.8-38.el8_4                     rhel-8-for-x86_64-baseos-rpms                   7.8 M

Transaction Summary
=====================================================================================================================================================
Upgrade  2 Packages

Total download size: 7.9 M
Downloading Packages:
(1/2): platform-python-3.6.8-38.el8_4.x86_64.rpm                                                                     818 kB/s |  84 kB     00:00
(2/2): python3-libs-3.6.8-38.el8_4.x86_64.rpm                                                                         55 MB/s | 7.8 MB     00:00
-----------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                 55 MB/s | 7.9 MB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                             1/1
  Upgrading        : platform-python-3.6.8-38.el8_4.x86_64                                                                                       1/4
  Running scriptlet: platform-python-3.6.8-38.el8_4.x86_64                                                                                       1/4
  Upgrading        : python3-libs-3.6.8-38.el8_4.x86_64                                                                                          2/4
  Cleanup          : python3-libs-3.6.8-37.el8.x86_64                                                                                            3/4
  Cleanup          : platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
  Running scriptlet: platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
  Verifying        : python3-libs-3.6.8-38.el8_4.x86_64                                                                                          1/4
  Verifying        : python3-libs-3.6.8-37.el8.x86_64                                                                                            2/4
  Verifying        : platform-python-3.6.8-38.el8_4.x86_64                                                                                       3/4
  Verifying        : platform-python-3.6.8-37.el8.x86_64                                                                                         4/4
Installed products updated.
Uploading Tracer Profile

Upgraded:
  platform-python-3.6.8-38.el8_4.x86_64                                      python3-libs-3.6.8-38.el8_4.x86_64

Complete!
```
Repetir los pasos del **1 al 3** para los clientes: **workshop-client2, workshop-client3, workshop-client4**.


## **Configurar espacio de trabajo y recursos en el nodo de control**

Se debe definir un usuario de automatización para toda la infraestructura, en nuestro taller el usuario ansible será el usuario de automatización, el mismo requiere cierta configuración tanto en el nodo de control como en los nodos administrador.

1. Crear el usuario ansible en el nodo de control y asignarle el password redhat
```
[root@tower ~]# useradd ansible
[root@tower ~]# id ansible
uid=1000(ansible) gid=1000(ansible) groups=1000(ansible)

[root@tower ~]# echo "redhat" | passwd --stdin ansible
```

2. Configurarle permisos sudo al usuario ansible en el nodo de control
```
[root@tower ~]# echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible

[root@tower ~]# cat /etc/sudoers.d/ansible
ansible ALL=(ALL)       NOPASSWD: ALL
```

3. Crear par de llaves ssh para el usuario ansible
```
[root@tower ~]# su - ansible
[root@tower ~]# ssh-keygen -t rsa -f ~/.ssh/id_rsa -N ""
```

4. Configurar editor vim y crear espacio de trabajo
```
[ansible@tower ~]$ echo "autocmd filetype yaml setlocal ai ts=2 sw=2 et" > ~/.vimrc

5. Hacer un login inicial del usuario ansible desde el nodo de control hacia el usuario root de los nodos administrados, para que se haga un primer reconocimiento del archivos known_hosts en el nodo de control.
```
[ansible@tower ~]$ ssh root@workshop-client1.local
root@workshop-client1.local's password: <ingresar credencial>
[root@workshop-client1 ~]# exit
logout
Connection to workshop-client1.local closed.
```
Repetir el paso 5 para los clientes: **workshop-client2, workshop-client3, workshop-client4**. 

6. Revisar en la sesión el archivo inventory y ansible.cfg para entender su función en el setup inicial. **/etc/ansible/ansible.cfg** y **/etc/ansible/hosts**

```
[ansible@tower ~]$ cat /etc/ansible/ansible.cfg
[ansible@tower ~]$ cat /etc/ansible/hosts
```


Para entender algunas directivas de configuración de ansible.cfg revisar la siguiente tabla:

Ansible Configuration
|Directiva | Descripción |
| --- | --- |
|inventory | Especifica la ruta al archivo de inventario.|
|remote_user | El nombre del usuario para iniciar sesión en los hosts administrados. Si no especificado, se utiliza el nombre del usuario actual.|
|ask_pass | Si solicita o no una contraseña SSH. Puede ser false si usa autenticación de clave pública SSH.|
|become | Ya sea para cambiar de usuario automáticamente en el host administrado (normalmente a root) después de conectarse. Esto también puede ser especificado en el playbook.|
|become_method | Cómo cambiar de usuario (normalmente sudo, que es el predeterminado, pero su es una opción).|
|become_user | El usuario al que cambiar en el host administrado (normalmente root, que es el predeterminado).|
|become_ask_pass | Ya sea para solicitar una contraseña para su become_method. El valor predeterminado es false.|

7. Adicionar al inventario la siguiente información:

-  Agregar un grupo deploy el cual deberá contener los nodos: workshop-client1, workshop-client2, workshop-client3, workshop-client4. 

<br> Opción 01
```
[ansible@tower ansible]$ vim inventory
...
[deploy]
workshop-client1.local
workshop-client2.local
workshop-client3.local
workshop-client4.local
...
```
<br> Opción 02

```
[ansible@tower ansible]$ vim inventory
...
[deploy]
workshop-client[1:4].local
...
```

- Agregar el grupo webservers el cual deberá contener los nodos: workshop-client1, workshop-client2. 

<br> Opción 01

```
[ansible@tower ansible]$ vim inventory
...
[webservers]
workshop-client1.local
workshop-client2.local
...
```
<br> Opción 02
```
[ansible@tower ansible]$ vim inventory
...
[webservers]
workshop-client[1:2].local
...
```

- Agregar el grupo anidado o nested group infra el cual deberá contener los grupos: webservers y servers.

```
[ansible@tower ansible]$ vim inventory
...
[infra:children]
webservers
servers
...
```

8. Verificar el inventario configurado de tal manera que se pueda validar los nodos y grupos configurados. Nota: como inicialmente las credenciales tanto para el usuario de conexión como para el usuario de escalamiento de privilegios es root utilizar esas credenciales iniciales.
```
[ansible@tower ansible]$ ansible all --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible ungrouped --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible prod --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible dev --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible qa --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible deploy --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible webservers --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible servers --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>

[ansible@tower ansible]$ ansible infra --list-hosts
SSH password: <ingresar contraseña>
BECOME password[defaults to SSH password]: < ingresar contraseña>
```

9. Consultar los módulos disponibles en ansible y revisar el modulo ping para utilizarlo en pruebas de conectividad iniciales. Realizar la prueba de conectividad vía el modulo ping al grupo deploy.
```
[ansible@tower ansible]$ ansible-doc -l

[ansible@tower ansible]$ ansible-doc ping
```

```
[ansible@tower ansible]$ ansible deploy -m ping
SSH password:
BECOME password[defaults to SSH password]:
workshop-client3.local | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": false,
    "ping": "pong"
}
workshop-client4.local | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": false,
    "ping": "pong"
}
workshop-client2.local | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": false,
    "ping": "pong"
}
workshop-client1.local | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": false,
    "ping": "pong"
}
```

10. Validar que el modulo shell con el comando df -h se pueda ejecutar en los nodos del grupo deploy
```
[ansible@tower ansible]$ ansible deploy -m shell -a "df -h"
SSH password:
BECOME password[defaults to SSH password]:
```

## **Configurar nodos administrados para trabajar con usuario ansible vía llaves ssh(Procedimiento manual clientes)**
1. Crear usuario ansible en el nodo administrado
```
[root@workshop-client1 ~]# useradd ansible
[root@workshop-client1 ~]# id ansible
uid=1000(ansible) gid=1000(ansible) groups=1000(ansible)

[root@workshop-client1 ~]# echo "redhat" | passwd --stdin ansible
```

2. Configurarle permisos sudo al usuario ansible en el nodo administrador
```
[root@workshop-client1 ~]# echo "ansible ALL=(ALL)       NOPASSWD: ALL" > /etc/sudoers.d/ansible

[root@workshop-client1 ~]# cat /etc/sudoers.d/ansible
ansible ALL=(ALL)       NOPASSWD: ALL
```

3. Copiar llaves ssh del usuario ansible del nodo de control hacia el usuario ansible del nodo administrado y validar que podamos logearnos sin contraseña.
```
[ansible@tower ~]$ ssh-copy-id -i /home/ansible/.ssh/id_rsa.pub ansible@workshop-client1.local
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/ansible/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
ansible@workshop-client1.local's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'ansible@workshop-client1.local'"
and check to make sure that only the key(s) you wanted were added.

[ansible@tower ~]$ ssh 'ansible@workshop-client1.local'
Last login: Wed Oct 27 15:50:39 2021
[ansible@workshop-client1 ~]$ exit
```

Para validar la operación de prueba del procedimiento manual, modificar la configuración del /etc/ansible/ansible.cfg del espacio de trabajo del usuario ansible como sigue:
<br> Cambiar de:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = root
ask_pass = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = True
```

A esta configuración:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = ansible
ask_pass = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Posteriormente tratar de ejecutar el comando remoto **df -h** con el **modulo shell** en el **grupo infra** y validar que ahora **no solicite credenciales**.
```
[ansible@tower ansible]$ ansible infra -m shell -a "df -h"
```

Una vez validado que el nodo de control puede ejecutar comandos remotos utilizando el usuario ansible como usuario de conexión sin contraseña y elevarse a root sin contraseña devolver la configuración de /etc/ansible/ansible.cfg a su estado original para proceder a configurar todos los nodos del grupo deploy.

<br> Validar que la configuración quede como:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = root
ask_pass = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = True
```

## **Configurar nodos administrados para trabajar con usuario ansible vía llaves ssh(Procedimiento vía nodo de control)**

Nota: Antes de comenzar validar que el usuario ansible y el archivo /etc/sudoers.d/ansible no existan en los nodos administrados. En este caso como estamos trabajando con el workshop-client1.local, validar que no existan estos recursos.
```
[root@workshop-client1 ~]# userdel -r ansible
[root@workshop-client1 ~]# rm -rf /etc/sudoers.d/ansible
```

1. En el nodo de control validar que el usuario ansible tenga el par de llaves ssh generadas.
```
[ansible@tower ~]$ ls -l /home/ansible/.ssh/
total 12
-rw-------. 1 ansible ansible 2622 Oct 25 20:17 id_rsa
-rw-r--r--. 1 ansible ansible  582 Oct 25 20:17 id_rsa.pub
-rw-r--r--. 1 ansible ansible  776 Oct 25 20:55 known_hosts
```

2. Inspeccionar y discutir la operación de los siguientes comando add-hoc, como prueba inicial utilizar el grupo  como referencia de ejecución. Para este procedimiento inspeccionar los módulos user, shell, copy, authorized_key.
```
[ansible@tower ansible]$ ansible-doc user
[ansible@tower ansible]$ ansible prod -m user -a "name=ansible uid=1000 shell=/bin/bash state=present"
SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>

[ansible@tower ansible]$ ansible-doc shell
[ansible@tower ansible]$ ansible prod -m shell -a "echo redhat | passwd --stdin ansible"
SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>

[ansible@tower ansible]$ ansible-doc copy
[ansible@tower ansible]$ ansible prod -m copy -a "content='ansible ALL=(ALL) NOPASSWD: ALL' dest=/etc/sudoers.d/ansible"
SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>

[ansible@tower ansible]$ ansible-doc authorized_key
[ansible@tower ansible]$ansible prod -m authorized_key -a "user=ansible state=present key={{ lookup('file', '/home/ansible/.ssh/id_rsa.pub') }}"
SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>
```

Para validar la operación de prueba, modificar la configuración del /etc/ansible/ansible.cfg del espacio de trabajo del usuario ansible como sigue:
<br> Cambiar de:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = root
ask_pass = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = True
```

A esta configuración:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = ansible
ask_pass = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Posteriormente tratar de ejecutar el comando remoto **df -h** con el **modulo shell** en el **grupo prod** y validar que ahora **no solicite credenciales**.
```
[ansible@tower ansible]$ ansible prod -m shell -a "df -h"
```

Una vez validado que el nodo de control puede ejecutar comandos remotos utilizando el usuario ansible como usuario de conexión sin contraseña y elevarse a root sin contraseña devolver la configuración de /etc/ansible/ansible.cfg a su estado original para proceder a configurar todos los nodos del grupo deploy

<br> Validar que la configuración quede como:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = root
ask_pass = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = True
```

3. Crear en el espacio de trabajo /home/ansible/ansible un script en bash de nombre setup-adhoc.sh contenga lo siguiente:
```
[ansible@tower ansible]$ vim setup-adhoc.sh
#!/bin/bash
#Create ansible user
ansible deploy -m user -a "name=ansible uid=1000 shell=/bin/bash state=present"

#Set ansible user password
ansible deploy -m shell -a "echo redhat | passwd --stdin ansible"

#Setup sudo privileges for ansible user
ansible deploy -m copy -a "content='ansible ALL=(ALL) NOPASSWD: ALL' dest=/etc/sudoers.d/ansible"

#Copy ssh key from ansible user in control node to ansible user in managed nodes
ansible deploy -m authorized_key -a "user=ansible state=present key={{ lookup('file', '/home/ansible/.ssh/id_rsa.pub') }}"
```

4. Ejecutar y validar el correcto funcionamiento del script setup-adhoc.sh
```
[ansible@tower ansible]$ bash setup-adhoc.sh
SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>
workshop-client2.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": "",
    "create_home": true,
    "group": 1000,
    "home": "/home/ansible",
    "name": "ansible",
    "shell": "/bin/bash",
    "state": "present",
    "system": false,
    "uid": 1000
}
workshop-client4.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": "",
    "create_home": true,
    "group": 1000,
    "home": "/home/ansible",
    "name": "ansible",
    "shell": "/bin/bash",
    "state": "present",
    "system": false,
    "uid": 1000
}
workshop-client3.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": "",
    "create_home": true,
    "group": 1000,
    "home": "/home/ansible",
    "name": "ansible",
    "shell": "/bin/bash",
    "state": "present",
    "system": false,
    "uid": 1000
}
workshop-client1.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": "",
    "create_home": true,
    "group": 1000,
    "home": "/home/ansible",
    "name": "ansible",
    "shell": "/bin/bash",
    "state": "present",
    "system": false,
    "uid": 1000
}

SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>
workshop-client1.local | CHANGED | rc=0 >>
Changing password for user ansible.
passwd: all authentication tokens updated successfully.
workshop-client2.local | CHANGED | rc=0 >>
Changing password for user ansible.
passwd: all authentication tokens updated successfully.
workshop-client4.local | CHANGED | rc=0 >>
Changing password for user ansible.
passwd: all authentication tokens updated successfully.
workshop-client3.local | CHANGED | rc=0 >>
Changing password for user ansible.
passwd: all authentication tokens updated successfully.

SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>
workshop-client3.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "checksum": "0e2acb1172a2aab3688a29dd3a644e77f3c6e53e",
    "dest": "/etc/sudoers.d/ansible",
    "gid": 0,
    "group": "root",
    "md5sum": "94f8e667bc58a8600e3f092631926055",
    "mode": "0644",
    "owner": "root",
    "secontext": "system_u:object_r:etc_t:s0",
    "size": 31,
    "src": "/root/.ansible/tmp/ansible-tmp-1635369761.0412073-14725-228162569873209/source",
    "state": "file",
    "uid": 0
}
workshop-client4.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "checksum": "0e2acb1172a2aab3688a29dd3a644e77f3c6e53e",
    "dest": "/etc/sudoers.d/ansible",
    "gid": 0,
    "group": "root",
    "md5sum": "94f8e667bc58a8600e3f092631926055",
    "mode": "0644",
    "owner": "root",
    "secontext": "system_u:object_r:etc_t:s0",
    "size": 31,
    "src": "/root/.ansible/tmp/ansible-tmp-1635369761.038752-14726-12846207559701/source",
    "state": "file",
    "uid": 0
}
workshop-client1.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "checksum": "0e2acb1172a2aab3688a29dd3a644e77f3c6e53e",
    "dest": "/etc/sudoers.d/ansible",
    "gid": 0,
    "group": "root",
    "md5sum": "94f8e667bc58a8600e3f092631926055",
    "mode": "0644",
    "owner": "root",
    "secontext": "system_u:object_r:etc_t:s0",
    "size": 31,
    "src": "/root/.ansible/tmp/ansible-tmp-1635369761.0361688-14722-40549305685145/source",
    "state": "file",
    "uid": 0
}
workshop-client2.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "checksum": "0e2acb1172a2aab3688a29dd3a644e77f3c6e53e",
    "dest": "/etc/sudoers.d/ansible",
    "gid": 0,
    "group": "root",
    "md5sum": "94f8e667bc58a8600e3f092631926055",
    "mode": "0644",
    "owner": "root",
    "secontext": "system_u:object_r:etc_t:s0",
    "size": 31,
    "src": "/root/.ansible/tmp/ansible-tmp-1635369761.0319064-14723-201151924444824/source",
    "state": "file",
    "uid": 0
}

SSH password: <ingresar_contraseña>
BECOME password[defaults to SSH password]: <ingresar_contraseña>
workshop-client2.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": null,
    "exclusive": false,
    "follow": false,
    "key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCneAf/+wPKW09WT4Yfc9ot+oP2By4ovKjMg1G0bkE81wiehd+JNv/HwzwN5xxO1fPMhJ+yisYgCZm/kRHvX4xeuEfjCu3MriSviNpb5/HmVdi/7fhyLDLEjpkwQ8a32QscFp8e+kmDqeBzFSBX4ne4IhOYFNSQSYbqU9ST7MYCUQtRZkLRXx5eQ+EpmWnSTDbIx4RKjElNDgZj4p+ylP9sPQprcAIct1HsPWQvy7OuOS3OZAVQk0wwcQjZsgwjE2XN8R+QuKSTd/JgPMz0RHfIpcti2TWbqh/SlC6YrML4KEWS1wNks33vAadIx7aW9R2UWQviUHqkqfRmOsgpHPq3MbSB6ieMU1K2izjFeLvgAJTJ4eTp+armp7761Ht7w6CwIbubofJQ1SlqJ3vK4V6oz2oEyrXTspMmp8uOHnveIhoUZ26waDowQ00WFqhJ2RseBXzLT6MtSm0j5frDVTfQGwbYnjvpLr2Neraw7GW+uyYrr00kXXhQfS5AFvw55OM= ansible@tower.local",
    "key_options": null,
    "keyfile": "/home/ansible/.ssh/authorized_keys",
    "manage_dir": true,
    "path": null,
    "state": "present",
    "user": "ansible",
    "validate_certs": true
}
workshop-client4.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": null,
    "exclusive": false,
    "follow": false,
    "key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCneAf/+wPKW09WT4Yfc9ot+oP2By4ovKjMg1G0bkE81wiehd+JNv/HwzwN5xxO1fPMhJ+yisYgCZm/kRHvX4xeuEfjCu3MriSviNpb5/HmVdi/7fhyLDLEjpkwQ8a32QscFp8e+kmDqeBzFSBX4ne4IhOYFNSQSYbqU9ST7MYCUQtRZkLRXx5eQ+EpmWnSTDbIx4RKjElNDgZj4p+ylP9sPQprcAIct1HsPWQvy7OuOS3OZAVQk0wwcQjZsgwjE2XN8R+QuKSTd/JgPMz0RHfIpcti2TWbqh/SlC6YrML4KEWS1wNks33vAadIx7aW9R2UWQviUHqkqfRmOsgpHPq3MbSB6ieMU1K2izjFeLvgAJTJ4eTp+armp7761Ht7w6CwIbubofJQ1SlqJ3vK4V6oz2oEyrXTspMmp8uOHnveIhoUZ26waDowQ00WFqhJ2RseBXzLT6MtSm0j5frDVTfQGwbYnjvpLr2Neraw7GW+uyYrr00kXXhQfS5AFvw55OM= ansible@tower.local",
    "key_options": null,
    "keyfile": "/home/ansible/.ssh/authorized_keys",
    "manage_dir": true,
    "path": null,
    "state": "present",
    "user": "ansible",
    "validate_certs": true
}
workshop-client3.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": null,
    "exclusive": false,
    "follow": false,
    "key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCneAf/+wPKW09WT4Yfc9ot+oP2By4ovKjMg1G0bkE81wiehd+JNv/HwzwN5xxO1fPMhJ+yisYgCZm/kRHvX4xeuEfjCu3MriSviNpb5/HmVdi/7fhyLDLEjpkwQ8a32QscFp8e+kmDqeBzFSBX4ne4IhOYFNSQSYbqU9ST7MYCUQtRZkLRXx5eQ+EpmWnSTDbIx4RKjElNDgZj4p+ylP9sPQprcAIct1HsPWQvy7OuOS3OZAVQk0wwcQjZsgwjE2XN8R+QuKSTd/JgPMz0RHfIpcti2TWbqh/SlC6YrML4KEWS1wNks33vAadIx7aW9R2UWQviUHqkqfRmOsgpHPq3MbSB6ieMU1K2izjFeLvgAJTJ4eTp+armp7761Ht7w6CwIbubofJQ1SlqJ3vK4V6oz2oEyrXTspMmp8uOHnveIhoUZ26waDowQ00WFqhJ2RseBXzLT6MtSm0j5frDVTfQGwbYnjvpLr2Neraw7GW+uyYrr00kXXhQfS5AFvw55OM= ansible@tower.local",
    "key_options": null,
    "keyfile": "/home/ansible/.ssh/authorized_keys",
    "manage_dir": true,
    "path": null,
    "state": "present",
    "user": "ansible",
    "validate_certs": true
}
workshop-client1.local | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/libexec/platform-python"
    },
    "changed": true,
    "comment": null,
    "exclusive": false,
    "follow": false,
    "key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCneAf/+wPKW09WT4Yfc9ot+oP2By4ovKjMg1G0bkE81wiehd+JNv/HwzwN5xxO1fPMhJ+yisYgCZm/kRHvX4xeuEfjCu3MriSviNpb5/HmVdi/7fhyLDLEjpkwQ8a32QscFp8e+kmDqeBzFSBX4ne4IhOYFNSQSYbqU9ST7MYCUQtRZkLRXx5eQ+EpmWnSTDbIx4RKjElNDgZj4p+ylP9sPQprcAIct1HsPWQvy7OuOS3OZAVQk0wwcQjZsgwjE2XN8R+QuKSTd/JgPMz0RHfIpcti2TWbqh/SlC6YrML4KEWS1wNks33vAadIx7aW9R2UWQviUHqkqfRmOsgpHPq3MbSB6ieMU1K2izjFeLvgAJTJ4eTp+armp7761Ht7w6CwIbubofJQ1SlqJ3vK4V6oz2oEyrXTspMmp8uOHnveIhoUZ26waDowQ00WFqhJ2RseBXzLT6MtSm0j5frDVTfQGwbYnjvpLr2Neraw7GW+uyYrr00kXXhQfS5AFvw55OM= ansible@tower.local",
    "key_options": null,
    "keyfile": "/home/ansible/.ssh/authorized_keys",
    "manage_dir": true,
    "path": null,
    "state": "present",
    "user": "ansible",
    "validate_certs": true
}
```

5. Para validar la operación, modificar la configuración del /etc/ansible/ansible.cfg del espacio de trabajo del usuario ansible como sigue:
<br> Cambiar de:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = root
ask_pass = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = True
```

A esta configuración:
```
[ansible@tower ansible]$ cat ansible.cfg
[defaults]
inventory = ./inventory
remote_user = ansible
ask_pass = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Posteriormente tratar de ejecutar el comando remoto **df -h** con el **modulo shell** en el **grupo deploy** y validar que ahora **no solicite credenciales**.
```
[ansible@tower ansible]$ ansible deploy -m shell -a "df -h"
```

Con esto ya tenemos el setup inicial de nuestro laboratorio configurado para ejecutar tareas de configuración.

# Laboratorio: Setup Inicial Ansible

NOTA: 
- Las tareas a ejecutarse en el nodo de control serán en la estación ansibletower.local.
- Las tareas a ejecutarse en los nodos administrados serán en las estaciones: workshop-client1.local, workshop-client2.local, workshop-client3.local, workshop-client4.local.
- Si al probar la conectividad via el modulo ping de ansible hacia los nodos administrador le sale el siguiente mensaje:
```
[ansible@tower ansible]$ ansible -m ping prod
SSH password:
BECOME password[defaults to SSH password]:
workshop-client1.local | FAILED! => {
    "msg": "Using a SSH password instead of a key is not possible because Host Key checking is enabled and sshpass does not support this.  Please add this host's fingerprint to your known_hosts file to manage this host."
}
```

Debe establecer la conexión ssh inicial desde el nodo de control hacia los nodos administrador como indica el **punto 5**. de la seccion **Configurar espacio de trabajo y recursos en el nodo de control**

**Requerimientos:**
1. Instalar y/o Actualizar Python en el nodo de control.
2. Instalar ansible en el nodo de control asignado.
3. Instalar y/o Actualizar Python en los nodos administrados.
4. En el nodo de control realizar lo siguiente:
- Crear el usuario ansible.
- Asignar la contraseña redhat.
- Crear un directorio de trabajo de nombre ansible.
- Configurar el editor vim para que pueda interpretar correctamente ansible. (Sino tiene vim instalado puede instalarlo)
- En el directorio de trabajo ansible descargar de http://satellite.local/pub/ los archivos: inventory-template, ansible.cfg.
5. Al inventario agregarle los siguientes grupos:
- Agregar el grupo webservers el cual debe contener los nodos: workshop-client1.local  y workshop-client2.local. (Revisar la nota inicial).
- Agregar el grupo deploy en cual debe contener los nodos: workshop-client1.local, workshop-client2.local, workshop-client3.local, workshop-client4.local.(Revisar la nota inicial).
- Agregar el grupo anidado infra el cual debe contener los grupos: webservers y deploy.
- Modificar el inventario de tal manera que todos los objetos ya pre configurados correspondan a su ambiente de laboratorio. Cambiar workshop-client1.local, workshop-client2.local, workshop-client3.local, workshop-client4.local por sus respectivos recursos asignados. (Revisar la nota inicial).
- Mover el recurso desagrupado workshop-client4.local dentro del grupo qa. (Revisar la nota inicial).
- Actualizar las direcciones ip del nodo4 y del nodo de control de su entorno, con los datos proporcionados en el taller. 
6. Listar los host que pertenecen a los grupos: prod, dev, qa, webservers, deploy, servers, infra, all y ungrouped y verificar que estan de acorde al inventario.
7. Para el workshop-client1.local realizar el procedimiento de **Configurar nodos administrados para trabajar con usuario ansible vía llaves ssh(Procedimiento manual clientes)**.
8. Para los nodos del grupo deploy realizar el procedimiento de **Configurar nodos administrados para trabajar con usuario ansible vía llaves ssh(Procedimiento vía nodo de control)**. 
9. Al final de este punto usted deberá tener su ambiente de ansible configurado de tal modo que el usuario de conexión hacia todos los nodos sea ansible sin solicitud de contraseña y el usuario de escalamiento de privilegios sea root sin solicitud de contaseña.
Al ejecutar estos comando en sus nodos de control correspondientes, todos los nodos administrados deberían responder sin solicitar contraseña.
```
[ansible@tower ansible]$ ansible deploy -m ping 
```

```
[root@tower ~]# ansible deploy -m shell -a "df -h"
```


<h1>Ansible Playbooks</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans100.png?raw=true"width="800" height="400"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento Ansible Playbooks, Roles y Collecciones.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Conceptos Playbooks, Roles y Collecciones (Teórico)
</p>
<p>
<strong>Secciones:</strong>
<br>- Ansible funcionamiento y comandos adhoc. (Teórico)
<br>- Que son Playbooks, Roles y Colecciones. (Teórico)
<br>- Trabajando con Ansible Playbooks y Roles. (Demostración) 
</p>
<p>
<strong>Laboratorio:</strong>
</p>

# Ansible funcionamiento y comandos adhoc. (Teórico)
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans203.png?raw=true"width="800" height="400"></p>

### **¿Cómo funciona Ansible?**
Ansible se conecta a los nodos y les inserta pequeños programas denominados módulos, los cuales permiten llevar a cabo tareas de automatización en la plataforma.

Esta ejecuta esos programas, los cuales funcionan como modelos de recursos del estado deseado de los sistemas, y, luego, los retira cuando finaliza la tarea.

Sin ellos, usted dependería de comandos específicos y de la creación de scripts para concretar una tarea. 

Como Ansible no necesita agentes, no se requiere instalar ningún software en los nodos que gestiona.

La plataforma lee información en el inventario para saber qué máquinas desea gestionar. Aunque Ansible cuenta con un archivo de inventario predeterminado, usted puede crear uno propio y definir los servidores que desea que administre. 

La plataforma utiliza el protocolo SSH para conectarse a los servidores y ejecutar las tareas. De forma predeterminada, utiliza claves y un agente SSH para conectarse a las máquinas virtuales con su nombre de usuario actual. No es necesario que inicie sesión como superusuario; puede hacerlo como cualquier otro y luego utilizar los comandos su o sudo para adquirir nuevos privilegios.

Una vez que Ansible se conecta, transfiere los módulos que requiere el comando o el playbook a la máquina remota para que los ejecute.

La plataforma utiliza plantillas YAML comprensibles para las personas, para que los usuarios no tengan que aprender un lenguaje de programación avanzado cuando deseen establecer la ejecución automática de tareas repetitivas.

---
### **Utilización de Ansible para comandos específicos (Adhoc commands)**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans201.png?raw=true"></p>

Puede ejecutar comandos específicos con Ansible si ejecuta uno o llama a un módulo directamente desde la línea de comandos, lo cual implica que no es necesario que utilice playbooks. 

Aunque esta acción sirve para las tareas que ocurren por única vez, deberá usar un playbook de Ansible para las más complejas.

---
# Que son Playbooks, Roles y Colecciones
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans202.png?raw=true"></p>

### **Playbooks, Roles y Colecciones y YAML para Ansible**

<br>Los playbooks de Ansible se utilizan para organizar los procesos de TI. Un playbook es un archivo YAML que contiene por lo menos un play, y que sirve para definir el estado deseado de un sistema. No es lo mismo que un módulo de Ansible, el cual es un script independiente que se puede utilizar dentro de un playbook de Ansible. 

Los plays son un conjunto ordenado de tareas que se ejecutan en las selecciones del host desde el archivo de inventario de Ansible. 

Las tareas son los elementos que llaman a los módulos de Ansible y que conforman un play, y se ejecutan allí en el mismo orden en que se escribieron.  

Cuando Ansible comienza a funcionar, puede hacer un seguimiento del estado de un sistema. Si al hacerlo detecta que la descripción del playbook sobre el sistema no coincide con su estado real, la plataforma implementará todos los cambios necesarios para que se cumpla esta correspondencia. 

Ansible incluye un "modo de verificación" que le muestra lo que la plataforma podría hacer, pero sin que se implementen cambios concretos. De este modo, usted puede validar los playbooks y los comandos específicos antes de llevar a cabo una modificación en el estado del sistema. 

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans204.png?raw=true"width="800" height="400"></p>

Los controladores en Ansible (handlers) sirven para ejecutar una tarea específica luego de que se haya realizado un cambio en el sistema. Los activan las tareas, y se ejecutan una sola vez, después de todos los demás plays del playbook. 

Las variables, que son un concepto de Ansible que le permite modificar la ejecución de los playbooks, sirven para explicar las diferencias entre los sistemas, como las versiones de los paquetes o las rutas de los archivos. Ansible posibilita la ejecución de playbooks en diferentes sistemas. 

Las variables de Ansible se deben definir en función de la tarea que esté realizando el playbook. 

Estas siguen un orden de prioridad que establece cuáles prevalecerán sobre otras, lo cual debe tener en cuenta a la hora de incluir variables en el playbook.

Para trabajar con Ansible, también tendrá que comprender de qué se tratan las colecciones. Las colecciones son un formato de distribución para el contenido de Ansible que puede incluir playbooks, funciones, módulos y plugins.

Las funciones de Ansible (Roles) son un tipo de playbook especial completamente autónomo y portátil que incluye las tareas, las variables, las plantillas de configuración y otros archivos de soporte que son necesarios para completar una organización compleja. 

Una colección puede contener varias funciones (Roles) y módulos específicos que no estan necesariamente en una instalación de ansible, lo cual posibilita el intercambio sencillo de contenido a través de Automation Hub y Ansible Galaxy. 
<br>
#### Con ansible podemos automatizar toda la infraestructura tecnológica.
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/ans/ans206.png?raw=true"width="600" height="500"></p>
<br>

---

# Trabajando con Playbooks y Roles Ansible. (Demostración)

1. Crear un playbook para instalación de HTTPD Server, revisar las directivas y discutirlas.

<br> Inicialmente para este playbook vamos a copiar la llave ssh del usuario ansible hacia el propio usuario ansible ya que vamos a utilizar un play de validación de apache una vez instalado y es necesario para que no nos de error.

```
[ansible@tower ansible]$ ssh-copy-id -i ~/.ssh/id_rsa.pub ansible@tower.local
```

<br> Crear el playbook de nombre **install_webserver.yaml** dentro del directorio de trabajo /home/ansible/ansible que contenga la siguiente informacion:

```
---
- name: Install HTTPD Server Playbook
  hosts: prod
  tasks:
    - name: "Install httpd package on prod servers"
      yum:
        name: httpd
        state: present

    - name: "Install firewalld package on prod servers"
      yum:
        name: firewalld
        state: present

    - name: "Create a custom index.html"
      copy:
        dest: "/var/www/html/index.html"
        content: "My first webserver deployed with ansible 2.9"

    - name: "Startup httpd service on prod servers"
      service:
        name: httpd
        state: started
        enabled: yes

    - name: "Startup firewalld service on prod servers"
      service:
        name: firewalld
        state: started
        enabled: yes

    - name: "Open port 80/tcp on firewalld"
      firewalld:
        service: http
        permanent: yes
        immediate: yes
        state: enabled

- name: "Test httpd access from workstation"
  hosts: control_node
  become: no
  tasks:
    - name: "Connect to prod webserver"
      uri:
        url: http://prueba01.local/index.html
        return_content: yes
        status_code: 200
```

Revisar si no existe algún error de sintaxis con el siguiente comando:
```
[ansible@tower ansible]$ ansible-playbook --syntax-check install_webserver.yaml

playbook: install_webserver.yaml
```

Ejecutar una prueba de corrida del playbook install_webserver.yaml
```
[ansible@tower ansible]$ ansible-playbook --check install_webserver.yaml

PLAY [Install HTTPD Server Playbook] ****************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install httpd package on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Create a custom index.html] *******************************************************************************************************************
changed: [prueba01.local]

TASK [Startup httpd service on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Open port 80/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local]

PLAY [Test httpd access from workstation] ***********************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [control_node]

TASK [Connect to prod webserver] ********************************************************************************************************************
skipping: [control_node]

PLAY RECAP ******************************************************************************************************************************************
control_node               : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Finalmente ejecutar el playbook con el comando **ansible-playbook install_webserver.yaml -v**
```
[ansible@tower ansible]$ ansible-playbook install_webserver.yaml -v
Using /home/ansible/ansible/ansible.cfg as config file

PLAY [Uninstall HTTPD Server Playbook] **************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Remove index.html from HTTPD Server] **********************************************************************************************************
ok: [prueba01.local] => {"changed": false, "path": "/var/www/html/index.html", "state": "absent"}

TASK [Uninstall httpd package on prod servers] ******************************************************************************************************
ok: [prueba01.local] => {"changed": false, "msg": "Nothing to do", "rc": 0, "results": []}

TASK [Close port 80/tcp on firewalld] ***************************************************************************************************************
ok: [prueba01.local] => {"changed": false, "msg": "Permanent and Non-Permanent(immediate) operation"}

PLAY RECAP ******************************************************************************************************************************************
prueba01.local         : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

[ansible@tower ansible]$
[ansible@tower ansible]$ ansible-playbook install_webserver.yaml -v
Using /home/ansible/ansible/ansible.cfg as config file

PLAY [Install HTTPD Server Playbook] ****************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install httpd package on prod servers] ********************************************************************************************************
changed: [prueba01.local] => {"changed": true, "msg": "", "rc": 0, "results": ["Installed: mod_http2-1.15.7-3.module+el8.4.0+8625+d397f3da.x86_64", "Installed: httpd-2.4.37-39.module+el8.4.0+9658+b87b2deb.x86_64"]}

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local] => {"changed": false, "msg": "Nothing to do", "rc": 0, "results": []}

TASK [Create a custom index.html] *******************************************************************************************************************
changed: [prueba01.local] => {"changed": true, "checksum": "5efd47647d19c5a7468391d339ef6bda4adc7612", "dest": "/var/www/html/index.html", "gid": 0, "group": "root", "md5sum": "a8f25fe770d5c51fc2d3018cdebc072b", "mode": "0644", "owner": "root", "secontext": "system_u:object_r:httpd_sys_content_t:s0", "size": 44, "src": "/home/ansible/.ansible/tmp/ansible-tmp-1635795670.2088788-24362-193577383267849/source", "state": "file", "uid": 0}

TASK [Startup httpd service on prod servers] ********************************************************************************************************
changed: [prueba01.local] => {"changed": true, "enabled": true, "name": "httpd", "state": "started", "status": {"ActiveEnterTimestampMonotonic": "0", "ActiveExitTimestampMonotonic": "0", "ActiveState": "inactive", "After": "systemd-tmpfiles-setup.service -.mount system.slice nss-lookup.target network.target httpd-init.service systemd-journald.socket sysinit.target remote-fs.target tmp.mount var-tmp.mount basic.target var.mount", "AllowIsolate": "no", "AllowedCPUs": "", "AllowedMemoryNodes": "", "AmbientCapabilities": "", "AssertResult": "no", "AssertTimestampMonotonic": "0", "Before": "shutdown.target", "BlockIOAccounting": "no", "BlockIOWeight": "[not set]", "CPUAccounting": "no", "CPUAffinity": "", "CPUAffinityFromNUMA": "no", "CPUQuotaPerSecUSec": "infinity", "CPUQuotaPeriodUSec": "infinity", "CPUSchedulingPolicy": "0", "CPUSchedulingPriority": "0", "CPUSchedulingResetOnFork": "no", "CPUShares": "[not set]", "CPUUsageNSec": "[not set]", "CPUWeight": "[not set]", "CacheDirectoryMode": "0755", "CanFreeze": "yes", "CanIsolate": "no", "CanReload": "yes", "CanStart": "yes", "CanStop": "yes", "CapabilityBoundingSet": "cap_chown cap_dac_override cap_dac_read_search cap_fowner cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon", "CollectMode": "inactive", "ConditionResult": "no", "ConditionTimestampMonotonic": "0", "ConfigurationDirectoryMode": "0755", "Conflicts": "shutdown.target", "ControlPID": "0", "DefaultDependencies": "yes", "DefaultMemoryLow": "0", "DefaultMemoryMin": "0", "Delegate": "no", "Description": "The Apache HTTP Server", "DevicePolicy": "auto", "Documentation": "man:httpd.service(8)", "DynamicUser": "no", "EffectiveCPUs": "", "EffectiveMemoryNodes": "", "Environment": "LANG=C", "ExecMainCode": "0", "ExecMainExitTimestampMonotonic": "0", "ExecMainPID": "0", "ExecMainStartTimestampMonotonic": "0", "ExecMainStatus": "0", "ExecReload": "{ path=/usr/sbin/httpd ; argv[]=/usr/sbin/httpd $OPTIONS -k graceful ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }", "ExecStart": "{ path=/usr/sbin/httpd ; argv[]=/usr/sbin/httpd $OPTIONS -DFOREGROUND ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }", "FailureAction": "none", "FileDescriptorStoreMax": "0", "FragmentPath": "/usr/lib/systemd/system/httpd.service", "FreezerState": "running", "GID": "[not set]", "GuessMainPID": "yes", "IOAccounting": "no", "IOSchedulingClass": "0", "IOSchedulingPriority": "0", "IOWeight": "[not set]", "IPAccounting": "no", "IPEgressBytes": "18446744073709551615", "IPEgressPackets": "18446744073709551615", "IPIngressBytes": "18446744073709551615", "IPIngressPackets": "18446744073709551615", "Id": "httpd.service", "IgnoreOnIsolate": "no", "IgnoreSIGPIPE": "yes", "InactiveEnterTimestampMonotonic": "0", "InactiveExitTimestampMonotonic": "0", "JobRunningTimeoutUSec": "infinity", "JobTimeoutAction": "none", "JobTimeoutUSec": "infinity", "KeyringMode": "private", "KillMode": "mixed", "KillSignal": "28", "LimitAS": "infinity", "LimitASSoft": "infinity", "LimitCORE": "infinity", "LimitCORESoft": "infinity", "LimitCPU": "infinity", "LimitCPUSoft": "infinity", "LimitDATA": "infinity", "LimitDATASoft": "infinity", "LimitFSIZE": "infinity", "LimitFSIZESoft": "infinity", "LimitLOCKS": "infinity", "LimitLOCKSSoft": "infinity", "LimitMEMLOCK": "65536", "LimitMEMLOCKSoft": "65536", "LimitMSGQUEUE": "819200", "LimitMSGQUEUESoft": "819200", "LimitNICE": "0", "LimitNICESoft": "0", "LimitNOFILE": "262144", "LimitNOFILESoft": "1024", "LimitNPROC": "7114", "LimitNPROCSoft": "7114", "LimitRSS": "infinity", "LimitRSSSoft": "infinity", "LimitRTPRIO": "0", "LimitRTPRIOSoft": "0", "LimitRTTIME": "infinity", "LimitRTTIMESoft": "infinity", "LimitSIGPENDING": "7114", "LimitSIGPENDINGSoft": "7114", "LimitSTACK": "infinity", "LimitSTACKSoft": "8388608", "LoadState": "loaded", "LockPersonality": "no", "LogLevelMax": "-1", "LogRateLimitBurst": "0", "LogRateLimitIntervalUSec": "0", "LogsDirectoryMode": "0755", "MainPID": "0", "MemoryAccounting": "yes", "MemoryCurrent": "[not set]", "MemoryDenyWriteExecute": "no", "MemoryHigh": "infinity", "MemoryLimit": "infinity", "MemoryLow": "0", "MemoryMax": "infinity", "MemoryMin": "0", "MemorySwapMax": "infinity", "MountAPIVFS": "no", "MountFlags": "", "NFileDescriptorStore": "0", "NRestarts": "0", "NUMAMask": "", "NUMAPolicy": "n/a", "Names": "httpd.service", "NeedDaemonReload": "no", "Nice": "0", "NoNewPrivileges": "no", "NonBlocking": "no", "NotifyAccess": "main", "OOMScoreAdjust": "0", "OnFailureJobMode": "replace", "PermissionsStartOnly": "no", "Perpetual": "no", "PrivateDevices": "no", "PrivateMounts": "no", "PrivateNetwork": "no", "PrivateTmp": "yes", "PrivateUsers": "no", "ProtectControlGroups": "no", "ProtectHome": "no", "ProtectKernelModules": "no", "ProtectKernelTunables": "no", "ProtectSystem": "no", "RefuseManualStart": "no", "RefuseManualStop": "no", "RemainAfterExit": "no", "RemoveIPC": "no", "Requires": "system.slice -.mount var-tmp.mount sysinit.target var.mount", "RequiresMountsFor": "/var/tmp", "Restart": "no", "RestartUSec": "100ms", "RestrictNamespaces": "no", "RestrictRealtime": "no", "RestrictSUIDSGID": "no", "Result": "success", "RootDirectoryStartOnly": "no", "RuntimeDirectoryMode": "0755", "RuntimeDirectoryPreserve": "no", "RuntimeMaxUSec": "infinity", "SameProcessGroup": "no", "SecureBits": "0", "SendSIGHUP": "no", "SendSIGKILL": "yes", "Slice": "system.slice", "StandardError": "inherit", "StandardInput": "null", "StandardInputData": "", "StandardOutput": "journal", "StartLimitAction": "none", "StartLimitBurst": "5", "StartLimitIntervalUSec": "10s", "StartupBlockIOWeight": "[not set]", "StartupCPUShares": "[not set]", "StartupCPUWeight": "[not set]", "StartupIOWeight": "[not set]", "StateChangeTimestampMonotonic": "0", "StateDirectoryMode": "0755", "StatusErrno": "0", "StopWhenUnneeded": "no", "SubState": "dead", "SuccessAction": "none", "SyslogFacility": "3", "SyslogLevel": "6", "SyslogLevelPrefix": "yes", "SyslogPriority": "30", "SystemCallErrorNumber": "0", "TTYReset": "no", "TTYVHangup": "no", "TTYVTDisallocate": "no", "TasksAccounting": "yes", "TasksCurrent": "[not set]", "TasksMax": "11383", "TimeoutStartUSec": "1min 30s", "TimeoutStopUSec": "1min 30s", "TimerSlackNSec": "50000", "Transient": "no", "Type": "notify", "UID": "[not set]", "UMask": "0022", "UnitFilePreset": "disabled", "UnitFileState": "disabled", "UtmpMode": "init", "Wants": "httpd-init.service", "WatchdogTimestampMonotonic": "0", "WatchdogUSec": "0"}}

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local] => {"changed": false, "enabled": true, "name": "firewalld", "state": "started", "status": {"ActiveEnterTimestamp": "Mon 2021-10-25 20:23:00 -05", "ActiveEnterTimestampMonotonic": "5325751", "ActiveExitTimestampMonotonic": "0", "ActiveState": "active", "After": "dbus.service dbus.socket polkit.service sysinit.target system.slice basic.target", "AllowIsolate": "no", "AllowedCPUs": "", "AllowedMemoryNodes": "", "AmbientCapabilities": "", "AssertResult": "yes", "AssertTimestamp": "Mon 2021-10-25 20:22:59 -05", "AssertTimestampMonotonic": "4906104", "Before": "shutdown.target multi-user.target network-pre.target", "BlockIOAccounting": "no", "BlockIOWeight": "[not set]", "BusName": "org.fedoraproject.FirewallD1", "CPUAccounting": "no", "CPUAffinity": "", "CPUAffinityFromNUMA": "no", "CPUQuotaPerSecUSec": "infinity", "CPUQuotaPeriodUSec": "infinity", "CPUSchedulingPolicy": "0", "CPUSchedulingPriority": "0", "CPUSchedulingResetOnFork": "no", "CPUShares": "[not set]", "CPUUsageNSec": "[not set]", "CPUWeight": "[not set]", "CacheDirectoryMode": "0755", "CanFreeze": "yes", "CanIsolate": "no", "CanReload": "yes", "CanStart": "yes", "CanStop": "yes", "CapabilityBoundingSet": "cap_chown cap_dac_override cap_dac_read_search cap_fowner cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon", "CollectMode": "inactive", "ConditionResult": "yes", "ConditionTimestamp": "Mon 2021-10-25 20:22:59 -05", "ConditionTimestampMonotonic": "4906103", "ConfigurationDirectoryMode": "0755", "Conflicts": "shutdown.target ip6tables.service ipset.service iptables.service nftables.service ebtables.service", "ControlGroup": "/system.slice/firewalld.service", "ControlPID": "0", "DefaultDependencies": "yes", "DefaultMemoryLow": "0", "DefaultMemoryMin": "0", "Delegate": "no", "Description": "firewalld - dynamic firewall daemon", "DevicePolicy": "auto", "Documentation": "man:firewalld(1)", "DynamicUser": "no", "EffectiveCPUs": "", "EffectiveMemoryNodes": "", "EnvironmentFiles": "/etc/sysconfig/firewalld (ignore_errors=yes)", "ExecMainCode": "0", "ExecMainExitTimestampMonotonic": "0", "ExecMainPID": "1058", "ExecMainStartTimestamp": "Mon 2021-10-25 20:22:59 -05", "ExecMainStartTimestampMonotonic": "4907908", "ExecMainStatus": "0", "ExecReload": "{ path=/bin/kill ; argv[]=/bin/kill -HUP $MAINPID ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }", "ExecStart": "{ path=/usr/sbin/firewalld ; argv[]=/usr/sbin/firewalld --nofork --nopid $FIREWALLD_ARGS ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }", "FailureAction": "none", "FileDescriptorStoreMax": "0", "FragmentPath": "/usr/lib/systemd/system/firewalld.service", "FreezerState": "running", "GID": "[not set]", "GuessMainPID": "yes", "IOAccounting": "no", "IOSchedulingClass": "0", "IOSchedulingPriority": "0", "IOWeight": "[not set]", "IPAccounting": "no", "IPEgressBytes": "18446744073709551615", "IPEgressPackets": "18446744073709551615", "IPIngressBytes": "18446744073709551615", "IPIngressPackets": "18446744073709551615", "Id": "firewalld.service", "IgnoreOnIsolate": "no", "IgnoreSIGPIPE": "yes", "InactiveEnterTimestampMonotonic": "0", "InactiveExitTimestamp": "Mon 2021-10-25 20:22:59 -05", "InactiveExitTimestampMonotonic": "4907945", "InvocationID": "35faf3c33cdb476fac171da6ee82837d", "JobRunningTimeoutUSec": "infinity", "JobTimeoutAction": "none", "JobTimeoutUSec": "infinity", "KeyringMode": "private", "KillMode": "mixed", "KillSignal": "15", "LimitAS": "infinity", "LimitASSoft": "infinity", "LimitCORE": "infinity", "LimitCORESoft": "infinity", "LimitCPU": "infinity", "LimitCPUSoft": "infinity", "LimitDATA": "infinity", "LimitDATASoft": "infinity", "LimitFSIZE": "infinity", "LimitFSIZESoft": "infinity", "LimitLOCKS": "infinity", "LimitLOCKSSoft": "infinity", "LimitMEMLOCK": "65536", "LimitMEMLOCKSoft": "65536", "LimitMSGQUEUE": "819200", "LimitMSGQUEUESoft": "819200", "LimitNICE": "0", "LimitNICESoft": "0", "LimitNOFILE": "262144", "LimitNOFILESoft": "1024", "LimitNPROC": "7114", "LimitNPROCSoft": "7114", "LimitRSS": "infinity", "LimitRSSSoft": "infinity", "LimitRTPRIO": "0", "LimitRTPRIOSoft": "0", "LimitRTTIME": "infinity", "LimitRTTIMESoft": "infinity", "LimitSIGPENDING": "7114", "LimitSIGPENDINGSoft": "7114", "LimitSTACK": "infinity", "LimitSTACKSoft": "8388608", "LoadState": "loaded", "LockPersonality": "no", "LogLevelMax": "-1", "LogRateLimitBurst": "0", "LogRateLimitIntervalUSec": "0", "LogsDirectoryMode": "0755", "MainPID": "1058", "MemoryAccounting": "yes", "MemoryCurrent": "34750464", "MemoryDenyWriteExecute": "no", "MemoryHigh": "infinity", "MemoryLimit": "infinity", "MemoryLow": "0", "MemoryMax": "infinity", "MemoryMin": "0", "MemorySwapMax": "infinity", "MountAPIVFS": "no", "MountFlags": "", "NFileDescriptorStore": "0", "NRestarts": "0", "NUMAMask": "", "NUMAPolicy": "n/a", "Names": "firewalld.service", "NeedDaemonReload": "no", "Nice": "0", "NoNewPrivileges": "no", "NonBlocking": "no", "NotifyAccess": "none", "OOMScoreAdjust": "0", "OnFailureJobMode": "replace", "PermissionsStartOnly": "no", "Perpetual": "no", "PrivateDevices": "no", "PrivateMounts": "no", "PrivateNetwork": "no", "PrivateTmp": "no", "PrivateUsers": "no", "ProtectControlGroups": "no", "ProtectHome": "no", "ProtectKernelModules": "no", "ProtectKernelTunables": "no", "ProtectSystem": "no", "RefuseManualStart": "no", "RefuseManualStop": "no", "RemainAfterExit": "no", "RemoveIPC": "no", "Requires": "system.slice dbus.socket sysinit.target", "Restart": "no", "RestartUSec": "100ms", "RestrictNamespaces": "no", "RestrictRealtime": "no", "RestrictSUIDSGID": "no", "Result": "success", "RootDirectoryStartOnly": "no", "RuntimeDirectoryMode": "0755", "RuntimeDirectoryPreserve": "no", "RuntimeMaxUSec": "infinity", "SameProcessGroup": "no", "SecureBits": "0", "SendSIGHUP": "no", "SendSIGKILL": "yes", "Slice": "system.slice", "StandardError": "null", "StandardInput": "null", "StandardInputData": "", "StandardOutput": "null", "StartLimitAction": "none", "StartLimitBurst": "5", "StartLimitIntervalUSec": "10s", "StartupBlockIOWeight": "[not set]", "StartupCPUShares": "[not set]", "StartupCPUWeight": "[not set]", "StartupIOWeight": "[not set]", "StateChangeTimestamp": "Mon 2021-10-25 20:23:00 -05", "StateChangeTimestampMonotonic": "5325751", "StateDirectoryMode": "0755", "StatusErrno": "0", "StopWhenUnneeded": "no", "SubState": "running", "SuccessAction": "none", "SyslogFacility": "3", "SyslogLevel": "6", "SyslogLevelPrefix": "yes", "SyslogPriority": "30", "SystemCallErrorNumber": "0", "TTYReset": "no", "TTYVHangup": "no", "TTYVTDisallocate": "no", "TasksAccounting": "yes", "TasksCurrent": "2", "TasksMax": "11383", "TimeoutStartUSec": "1min 30s", "TimeoutStopUSec": "1min 30s", "TimerSlackNSec": "50000", "Transient": "no", "Type": "dbus", "UID": "[not set]", "UMask": "0022", "UnitFilePreset": "enabled", "UnitFileState": "enabled", "UtmpMode": "init", "WantedBy": "multi-user.target", "Wants": "network-pre.target", "WatchdogTimestamp": "Mon 2021-10-25 20:23:00 -05", "WatchdogTimestampMonotonic": "5325749", "WatchdogUSec": "0"}}

TASK [Open port 80/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local] => {"changed": true, "msg": "Permanent and Non-Permanent(immediate) operation, Changed service http to enabled"}

PLAY [Test httpd access from workstation] ***********************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [control_node]

TASK [Connect to prod webserver] ********************************************************************************************************************
ok: [control_node] => {"accept_ranges": "bytes", "changed": false, "connection": "close", "content": "My first webserver deployed with ansible 2.9", "content_length": "44", "content_type": "text/html; charset=UTF-8", "cookies": {}, "cookies_string": "", "date": "Mon, 01 Nov 2021 19:41:14 GMT", "elapsed": 0, "etag": "\"2c-5cfbf5be32cfa\"", "last_modified": "Mon, 01 Nov 2021 19:41:10 GMT", "msg": "OK (44 bytes)", "redirected": false, "server": "Apache/2.4.37 (Red Hat Enterprise Linux)", "status": 200, "url": "http://prueba01.local/index.html"}

PLAY RECAP ******************************************************************************************************************************************
control_node               : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

2. Crear un playbook para desinstalar HTTPD Server, revisar las directivas y discutirlas.

<br> Crear el playbook de nombre **uninstall_webserver.yaml** dentro del directorio de trabajo /home/ansible/ansible que contenga la siguiente informacion:
```
---
- name: "Uninstall HTTPD Server Playbook"
  hosts: prod
  tasks:
    - name: "Remove index.html from HTTPD Server"
      file:
        path: /var/www/html/index.html
        state: absent
    - name: "Uninstall httpd package on prod servers"
      yum:
        name: httpd
        state: absent
    - name: "Close port 80/tcp on firewalld"
      firewalld:
        service: http
        permanent: yes
        immediate: yes
        state: disabled
```

<br> Ejecutarlo y validar que el webserver desplegado en prod no esta habilitado.
```
[ansible@tower ansible]$ ansible-playbook uninstall_webserver.yaml

PLAY [Uninstall HTTPD Server Playbook] **************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Remove index.html from HTTPD Server] **********************************************************************************************************
changed: [prueba01.local]

TASK [Uninstall httpd package on prod servers] ******************************************************************************************************
changed: [prueba01.local]

TASK [Close port 80/tcp on firewalld] ***************************************************************************************************************
changed: [prueba01.local]

PLAY RECAP ******************************************************************************************************************************************
prueba01.local         : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Al ejecutar el comando curl no nos debe dar respuesta
```
[ansible@tower ansible]$ curl -si http://prueba01.local
```

3. Crear un playbook para instalación de HTTPD Server que utilice variables dentro del playbook, revisar las directivas y discutirlas.

<br> Crear el playbook de nombre **install_webserver_vars.yaml** dentro del directorio de trabajo /home/ansible/ansible que contenga la siguiente informacion:
```
---
- name: Install HTTPD Server Playbook
  hosts: prod
  vars:
    web_pkg: httpd
    web_svc: httpd
    web_fw_svc: http
    fw_pkg: firewalld
    fw_svc: firewalld
    py_pkg: python3-PyMySQL

  tasks:
    - name: "Install httpd package on prod servers"
      yum:
        name:
          - "{{ web_pkg }}"
          - "{{ py_pkg }}"
        state: present

    - name: "Install firewalld package on prod servers"
      yum:
        name: "{{ fw_pkg }}"
        state: present

    - name: "Create a custom index.html"
      copy:
        dest: "/var/www/html/index.html"
        content: "My first webserver deployed with ansible 2.9"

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
        service: "{{ web_fw_svc}}"
        permanent: yes
        immediate: yes
        state: enabled

- name: "Test httpd access from workstation"
  hosts: control_node
  become: no
  tasks:
    - name: "Connect to prod webserver"
      uri:
        url: http://prueba01.local/index.html
        return_content: yes
        status_code: 200
```
Revisar si no existe algún error de sintaxis con el siguiente comando:
```
[ansible@tower ansible]$ ansible-playbook --syntax-check install_webserver_vars.yaml

playbook: install_webserver_vars.yaml
```

Ejecutar una prueba de corrida del playbook install_webserver_vars.yaml
```
[ansible@tower ansible]$ ansible-playbook --check install_webserver_vars.yaml

PLAY [Install HTTPD Server Playbook] ****************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install httpd package on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Create a custom index.html] *******************************************************************************************************************
changed: [prueba01.local]

TASK [Startup httpd service on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Open port 80/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local]

PLAY [Test httpd access from workstation] ***********************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [control_node]

TASK [Connect to prod webserver] ********************************************************************************************************************
skipping: [control_node]

PLAY RECAP ******************************************************************************************************************************************
control_node               : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Ejecutar el playbook con el comando **ansible-playbook install_webserver_vars.yaml**
```
[ansible@tower ansible]$ ansible-playbook install_webserver_vars.yaml

PLAY [Install HTTPD Server Playbook] ****************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install httpd package on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Create a custom index.html] *******************************************************************************************************************
changed: [prueba01.local]

TASK [Startup httpd service on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Open port 80/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local]

PLAY [Test httpd access from workstation] ***********************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [control_node]

TASK [Connect to prod webserver] ********************************************************************************************************************
ok: [control_node]

PLAY RECAP ******************************************************************************************************************************************
control_node               : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Validar con el comando curl que tengamos acceso al servidor web desplegado sobre produccion
```
[ansible@tower ansible]$ curl -si http://prueba01.local
HTTP/1.1 200 OK
Date: Mon, 01 Nov 2021 20:31:48 GMT
Server: Apache/2.4.37 (Red Hat Enterprise Linux)
Last-Modified: Mon, 01 Nov 2021 20:28:52 GMT
ETag: "2c-5cfc00672a52b"
Accept-Ranges: bytes
Content-Length: 44
Content-Type: text/html; charset=UTF-8

My first webserver deployed with ansible 2.9
```

4. Crear un playbook para instalación de HTTPD Server que utilice variables de archivos dentro del playbook, revisar las directivas y discutirlas.

<br> Crear el playbook de nombre **install_webserver_vars_file.yaml** dentro del directorio de trabajo /home/ansible/ansible que contenga la siguiente información: 
```
---
- name: Install HTTPD Server Playbook
  hosts: prod
  vars_files:
    - vars/webvars.yml
  tasks:
    - name: "Install httpd package on prod servers"
      yum:
        name:
          - "{{ web_pkg }}"
          - "{{ py_pkg }}"
        state: present

    - name: "Install firewalld package on prod servers"
      yum:
        name: "{{ fw_pkg }}"
        state: present

    - name: "Create a custom index.html"
      copy:
        dest: "/var/www/html/index.html"
        content: "My first webserver deployed with ansible 2.9"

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
        service: "{{ web_fw_svc}}"
        permanent: yes
        immediate: yes
        state: enabled

- name: "Test httpd access from workstation"
  hosts: control_node
  become: no
  tasks:
    - name: "Connect to prod webserver"
      uri:
        url: http://prueba01.local/index.html
        return_content: yes
        status_code: 200
```

Crear el directorio vars con el archivos webvars.yml dentro del directorio de trabajo * /home/ansible/ansible/vars/webvars.yml
```
[ansible@tower ansible]$ mkdir -p /home/ansible/ansible/vars/
```
Dentro de este directorio crear el archivo **webvars.yml** que contenga la siguiente informacion:
```
---
web_pkg: httpd
web_svc: httpd
web_fw_svc: http
fw_pkg: firewalld
fw_svc: firewalld
py_pkg: python3-PyMySQL
```

Revisar si no existe algún error de sintaxis con el siguiente comando:
```
[ansible@tower ansible]$ ansible-playbook --syntax-check install_webserver_vars_file.yml

playbook: install_webserver_vars_file.yml
```

Ejecutar una prueba de corrida del playbook install_webserver_vars_file.yaml
```
[ansible@tower ansible]$ ansible-playbook install_webserver_vars_file.yml

PLAY [Install HTTPD Server Playbook] ****************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install httpd package on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Create a custom index.html] *******************************************************************************************************************
changed: [prueba01.local]

TASK [Startup httpd service on prod servers] ********************************************************************************************************
changed: [prueba01.local]

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Open port 80/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local]

PLAY [Test httpd access from workstation] ***********************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [control_node]

TASK [Connect to prod webserver] ********************************************************************************************************************
ok: [control_node]

PLAY RECAP ******************************************************************************************************************************************
control_node               : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
prueba01.local         : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Validar con el comando curl que tengamos acceso al servidor web desplegado sobre produccion
```
[ansible@tower ansible]$ curl -si http://prueba01.local
HTTP/1.1 200 OK
Date: Mon, 01 Nov 2021 20:31:48 GMT
Server: Apache/2.4.37 (Red Hat Enterprise Linux)
Last-Modified: Mon, 01 Nov 2021 20:28:52 GMT
ETag: "2c-5cfc00672a52b"
Accept-Ranges: bytes
Content-Length: 44
Content-Type: text/html; charset=UTF-8

My first webserver deployed with ansible 2.9
```

5. Crear un playbook para instalación de VSFTPD Server  revisar las directivas y discutirlas.

<br> Crear el playbook de nombre **install_ftpserver.yaml** dentro del directorio de trabajo /home/ansible/ansible/ftp que contenga la siguiente información:

```
[ansible@tower ansible]$ mkdir /home/ansible/ansible/ftp
[ansible@tower ansible]$ cd /home/ansible/ansible/ftp/
```

Crear el archivo con install_ftpserver.yaml dentro de /home/ansible/ansible/ftp/ con la siguiente información:
```
---
- name: "Deploy FTP Server"
  hosts: prod
  become: true
  become_method: sudo
  become_user: root
  vars:
    ftp_pkg: vsftpd
    ftp_svc: vsftpd
    fw_pkg: firewalld
    fw_svc: firewalld
    fw_svc_name: ftp
  tasks:
    - name: "Install FTP server"
      yum:
        name: "{{ ftp_pkg }}"
        state: present

    - name: "Startup and Enable FTP server"
      service:
        name: "{{ ftp_svc }}"
        state: started
        enabled: yes

    - name: "Install firewalld package on prod servers"
      yum:
        name: "{{ fw_pkg }}"
        state: present

    - name: "Startup firewalld service on prod servers"
      service:
        name: "{{ fw_svc }}"
        state: started
        enabled: yes

    - name: "Open ftp service port 21/tcp on firewalld"
      firewalld:
        service: "{{ fw_svc_name }}"
        permanent: yes
        immediate: yes
        state: enabled

    - name: "Configure anonymous access for vsftpd"
      replace:
        path: /etc/vsftpd/vsftpd.conf
        regexp: '^anonymous_enable=NO'
        replace: 'anonymous_enable=YES'
      notify: restart vsftpd

  handlers:
    - name: restart vsftpd
      service:
        name: vsftpd
        state: restarted
```

Ejecutar el playbook install_ftpserver.yaml

```[ansible@tower ftp]$ ansible-playbook -i ~/ansible/inventory install_ftpserver.yaml

PLAY [Deploy FTP Server] ****************************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************
ok: [prueba01.local]

TASK [Install FTP server] ***************************************************************************************************************************
changed: [prueba01.local]

TASK [Startup and Enable FTP server] ****************************************************************************************************************
changed: [prueba01.local]

TASK [Install firewalld package on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Startup firewalld service on prod servers] ****************************************************************************************************
ok: [prueba01.local]

TASK [Open ftp service port 21/tcp on firewalld] ****************************************************************************************************
changed: [prueba01.local]

TASK [Configure anonymous access for vsftpd] ********************************************************************************************************
changed: [prueba01.local]

RUNNING HANDLER [restart vsftpd] ********************************************************************************************************************
changed: [prueba01.local]

PLAY RECAP ******************************************************************************************************************************************
prueba01.local         : ok=8    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

En el nodo de control instalar el cliente ftp para probar la conexión ftp hacia los nodos de los ambientes dev y qa.
```
[ansible@tower ftp]$ sudo yum install -y ftp
Updating Subscription Management repositories.
Red Hat Ansible Engine 2.9 for RHEL 8 x86_64 (RPMs)                                                                   34 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                                                 29 kB/s | 2.4 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                                              38 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.9 for RHEL 8 x86_64 (RPMs)                                                                  20 kB/s | 2.1 kB     00:00
Dependencies resolved.
=====================================================================================================================================================
 Package                  Architecture                Version                            Repository                                             Size
=====================================================================================================================================================
Installing:
 ftp                      x86_64                      0.17-78.el8                        rhel-8-for-x86_64-appstream-rpms                       70 k

Transaction Summary
=====================================================================================================================================================
Install  1 Package

Total download size: 70 k
Installed size: 112 k
Downloading Packages:
ftp-0.17-78.el8.x86_64.rpm                                                                                            60 kB/s |  70 kB     00:01
-----------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                 60 kB/s |  70 kB     00:01
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                             1/1
  Installing       : ftp-0.17-78.el8.x86_64                                                                                                      1/1
  Running scriptlet: ftp-0.17-78.el8.x86_64                                                                                                      1/1
  Verifying        : ftp-0.17-78.el8.x86_64                                                                                                      1/1
Installed products updated.
Uploading Tracer Profile

Installed:
  ftp-0.17-78.el8.x86_64

Complete!
```

Probar conexión a los nodos de los ambientes de dev y qa.
```
[ansible@tower ftp]$ ftp prueba01.local
Connected to prueba01.local (192.168.10.92).
220 (vsFTPd 3.0.3)
Name (prueba01.local:ansible): anonymous
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> quit
```

6. Crear un playbook para desinstalar VSFTPD Server, revisar las directivas y discutirlas.

<br> Crear el playbook de nombre **uninstall_ftpserver.yaml** dentro del directorio de trabajo /home/ansible/ansible/ftp que contenga la siguiente información:
```
---
- name: "Uninstall VSFTPD Server Playbook"
  hosts: prod
  become: true
  become_method: sudo
  become_user: root
  tasks:
    - name: "Uninstall vsftpd package on prod servers"
      yum:
        name: vsftpd
        state: absent
    - name: "Close port 21/tcp on firewalld"
      firewalld:
        service: ftp
        permanent: yes
        immediate: yes
        state: disabled
```

Para desinstalar el servicio vsftpd ejecutar el siguiente comando:
```
[ansible@tower ftp]$ pwd
/home/ansible/ansible/ftp

[ansible@tower ftp]$ ansible-playbook -i ~/ansible/inventory uninstall_ftpserver.yaml

PLAY [Uninstall VSFTPD Server Playbook] **************************************************************************************************************

TASK [Gathering Facts] *******************************************************************************************************************************
ok: [prueba01.local]

TASK [Uninstall vsftpd package on prod servers] ******************************************************************************************************
changed: [prueba01.local]

TASK [Close port 21/tcp on firewalld] ****************************************************************************************************************
changed: [prueba01.local]

PLAY RECAP *******************************************************************************************************************************************
prueba01.local         : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
node93.local         : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Validar que no se pueda conectar al servicio ftp en los nodos de los grupos de dev y qa.
```
[ansible@tower ftp]$ ftp node93.local
ftp: connect: No route to host
ftp> quit
[ansible@tower ftp]$ ftp prueba01.local
ftp: connect: No route to host
ftp>
```

7. Crear un rol llamado apache y configurarlo con los siguientes archivos:
<br> Crear el directorio roles dentro del espacio de trabajo /home/ansible/ansible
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

Dentro del direcotio vars agregar la siguiente informacion dentro del archivo main.yml
```
web_pkg: httpd
web_svc: httpd
fw_pkg: firewalld
fw_svc: firewalld
fw_svc_name: http
```

Crear un playbook de nombre main_role_apache.yaml dentro del espacio de trabajo /home/ansible/ansible con la siguiente información:
```
---
- name: Install Apache from roles
  hosts: prod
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