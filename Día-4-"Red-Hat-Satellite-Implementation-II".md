<h1>Registrando Hosts de contenido</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento el procedimiento de registro de host de contenido en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de los recursos host de contenido en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Registrar un host de contenido de forma manual GUI. (Demostrativo)
<br>- Crear una llave de activación por la GUI . (Demostrativo)
<br>- Registrar un host de contenido por una llave de activación. (Demostrativo)
<br>- Crear una llave de activación por la CLI . (Demostrativo)
<br>- Laboratorio: Registrando host de contenido
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Registrar un host de contenido de forma manual GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a registrar un host de contenido de forma manual por la herramienta gráfica.

**Hosts > Content Host**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat700.png?raw=true"width="800" height="400"></p>

En la pagina de Host de contenido darle click al boton **Registrar host de contenido**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat701.png?raw=true"width="800" height="400"></p>

Los datos que se muestran en las imágenes son los primeros pasos que se tendrán que realizar de manera secuencial en los clientes asignados para poder registrarlos

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat702.png?raw=true"width="800" height="400"></p>

Los siguientes pasos se realizaran posterior al registro de suscripción y al registro del canal respectivo

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat703.png?raw=true"width="800" height="400"></p>

Seguir la secuencia de pasos como se indica a continuación:

```
[root@prueba01 ~]# curl -sS --insecure 'https://192.168.0.251/register?activation_keys=AK_RHEL8_WORKSHOP&force=true&hostgroup_id=1&ignore_subman_errors=true&lifecycle_environment_id=2&location_id=2&operatingsystem_id=3&organization_id=1&update_packages=false' -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo0LCJpYXQiOjE2NTEwOTU5MTEsImp0aSI6ImJkYzI5N2Q1ZTA0MDIwNTE1Zjc4YjVhMDNhYTAzYzIzNTkwNjg1MjQ1ZDUxYjJiMjFhZDgyM2EwYzAzNDU2N2YiLCJleHAiOjE2NTExMTAzMTEsInNjb3BlIjoicmVnaXN0cmF0aW9uI2dsb2JhbCByZWdpc3RyYXRpb24jaG9zdCJ9.TSgh_VCMFhr9iEgjII5H8JJu2JRueOBFBZ4KAOJfhcU' | bash
#
# Running registration
#
You are attempting to use a locale: "es_CL.UTF-8" that is not fully supported by this system.
Este sistema no está registrado.
You are attempting to use a locale: "es_CL.UTF-8" that is not fully supported by this system.
Todos los datos eliminados
Failed to set locale, defaulting to C.UTF-8
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.

No match for argument: katello-ca-consumer*
No packages marked for removal.
Dependencies resolved.
Nothing to do.
Complete!
Failed to set locale, defaulting to C.UTF-8
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.

Dependencies resolved.
===================================================================================
 Package                                Arch      Version    Repository       Size
===================================================================================
Installing:
 katello-ca-consumer-satellite.local    noarch    1.0-1      @commandline    8.1 k

Transaction Summary
===================================================================================
Install  1 Package

Total size: 8.1 k
Installed size: 20 k
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                           1/1 
  Installing       : katello-ca-consumer-satellite.local-1.0-1.noarch          1/1 
  Running scriptlet: katello-ca-consumer-satellite.local-1.0-1.noarch          1/1 
  Verifying        : katello-ca-consumer-satellite.local-1.0-1.noarch          1/1 
Installed products updated.

Installed:
  katello-ca-consumer-satellite.local-1.0-1.noarch                                 

Complete!
You are attempting to use a locale: "es_CL.UTF-8" that is not fully supported by this system.
El sistema ha sido registrado con ID: d6bbdad1-c30d-4332-bc51-5f027b27d41c
El nombre del sistema registrado es: prueba01.local

[root@prueba01 ~]# subscription-manager status
You are attempting to use a locale: "es_CL.UTF-8" that is not fully supported by this system.
+-------------------------------------------+
   Información de estatus del sistema
+-------------------------------------------+
Estado general: Disabled
Content Access Mode is set to Simple Content Access. This host has access to content, regardless of subscription status.

System Purpose Status: Disabled
```

Validar los repositorios asociados
```
[root@prueba01 ~]# subscription-manager repos --list
You are attempting to use a locale: "es_CL.UTF-8" that is not fully supported by this system.
+----------------------------------------------------------+
    Repositorios disponibles en /etc/yum.repos.d/redhat.repo
+----------------------------------------------------------+
ID de repositorio:     rhel-8-for-x86_64-appstream-rpms
Nombre de repositorio: Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
URL de repositorio:    https://satellite.local/pulp/content/Redhat/RHEL8_WORKSHOP/CV_RHEL8_WORKSHOP/content/dist/rhel8/$releasever/x86_64/appstream/os
Activado:              1

ID de repositorio:     satellite-tools-6.10-for-rhel-8-x86_64-rpms
Nombre de repositorio: Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)
URL de repositorio:    https://satellite.local/pulp/content/Redhat/RHEL8_WORKSHOP/CV_RHEL8_WORKSHOP/content/dist/layered/rhel8/x86_64/sat-tools/6.10/os
Activado:              1

ID de repositorio:     rhel-8-for-x86_64-baseos-rpms
Nombre de repositorio: Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
URL de repositorio:    https://satellite.local/pulp/content/Redhat/RHEL8_WORKSHOP/CV_RHEL8_WORKSHOP/content/dist/rhel8/$releasever/x86_64/baseos/os
Activado:              1
```

Habilitar y deshabilitar erepositorios

```
[root@prueba01 ~]# subscription-manager repos --disable=satellite-tools-6.10-for-rhel-8-x86_64-rpms
El repositorio 'satellite-tools-6.10-for-rhel-8-x86_64-rpms' está inhabilitado para este sistema.

[root@prueba01 ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                                 repo name
rhel-8-for-x86_64-appstream-rpms                                        Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                                           Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)

[root@prueba01 ~]# subscription-manager repos --enable=satellite-tools-6.10-for-rhel-8-x86_64-rpms
El repositorio 'satellite-tools-6.10-for-rhel-8-x86_64-rpms' está habilitado para este sistema.

[root@prueba01 ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                                 repo name
rhel-8-for-x86_64-appstream-rpms                                        Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                                           Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
satellite-tools-6.10-for-rhel-8-x86_64-rpms                                   Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)
```

```
Finalmente en la vista de host de contenido podrán verificar que ahora pueden ver tanto: erratas, bugfix y mejoras, así como la cantidad de paquetes disponibles involucrados.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat708.png?raw=true"width="800" height="400"></p>

Para instalar un paquete de software ir al objeto de cliente registrado y darle a tab de Paquetes como se muestra a continuación.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat708_1.jpg?raw=true"></p>

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat708_2.jpg?raw=true"></p>

Para instalar una errata de software ir al objeto de cliente registrado y darle a tab de Erratas como se muestra a continuación.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat708_3.jpg?raw=true"></p>

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat708_4.jpg?raw=true"></p>

Para borrar el registro ejecutar la opción Delete Hosts como se muestra en la imagen

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat709.png?raw=true"width="800" height="400"></p>

A nivel de sistema operativo se debe ejecutar los siguientes comandos:
```
[root@client01 ~]# subscription-manager unregister
[root@client01 ~]# subscription-manager clean
[root@client01 ~]# yum clean all
```


# Crear una llave de activación por la GUI . (Demostrativo)
**Content > Activation Keys**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat710.png?raw=true"width="800" height="400"></p>

En la pagina de Llaves de activacion hace click en el boton **Create Activation Key**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat711.png?raw=true"width="800" height="400"></p>

En la pagina **Nueva llave de activación** ingresar la información como se muestra en la imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat712.png?raw=true"width="800" height="400"></p>

En el tab de **Información** indicar la **versión** como se muestra en la imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat713.png?raw=true"width="800" height="400"></p>

En el tab de **Suscripciones** agregar la **suscripción** respectiva como se muestra en la imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat714.png?raw=true"width="800" height="400"></p>

En el tab de **Repository Sets** marcar los **3 repositorios** indicados y darle a **Override to Enabled**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat715.png?raw=true"width="800" height="400"></p>

Verificar que la llave de activación se haya creado correctamente

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat716.png?raw=true"width="800" height="400"></p>

# Registrar un host de contenido por una llave de activación. (Demostrativo)
En el sistema operativo ejecutar lo siguiente:

```
[root@client01 ~]# curl --insecure --output katello-ca-consumer-latest.noarch.rpm https://satellite.opennova.pe/pub/katello-ca-consumer-latest.noarch.rpm
[root@client01 ~]# yum localinstall katello-ca-consumer-latest.noarch.rpm -y
[root@client01 ~]# subscription-manager register --org="Default_Organization" --activationkey="rhel8"
```

Validar que se pueda tener los repositorios
```
[root@client01 ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                      repo name
rhel-8-for-x86_64-appstream-rpms                             Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                                Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
satellite-tools-6.10-for-rhel-8-x86_64-rpms                   Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)
[root@client01 ~]# yum list all
```
Finalmente verificar en la pagina de Host de contenido que se pueda visualizar el sistema suscrito y con información disponible

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat717.png?raw=true"width="800" height="400"></p>

# Crear una llave de activación por la CLI . (Demostrativo)

Crear la **llave de activación rhel84** como se muestra a continuación:

```
[nova@satellite ~]$ hammer activation-key create --name rhel84 --description 'Llaves de activacion para clientes Red Hat Enterprise Linux 8.4' --organization 'workshop' --lifecycle-environment 'Library' --content-view 'RHEL8_WORKSHOP' --unlimited-hosts --release-version '8'
Activation key created.
```

Listar la llave de activación
```
[nova@satellite ~]$ hammer activation-key list --organization 'OpenNova'
---|--------|----------------|-----------------------|--------------------------
ID | NAME   | HOST LIMIT     | LIFECYCLE ENVIRONMENT | CONTENT VIEW
---|--------|----------------|-----------------------|--------------------------
1  | rhel8  | 1 of Unlimited | Library               | Default Organization View
4  | rhel84 | 0 of Unlimited | Library               | Default Organization View
---|--------|----------------|-----------------------|--------------------------
```

Verificar el id de la suscripción de Red Hat Enterprise Linux

```
[nova@satellite ~]$ hammer subscription list
```

Agregar la suscripción a la llave de activación
```
[nova@satellite ~]$ hammer activation-key add-subscription --subscription-id 4 --organization 'OpenNova' --name rhel84
```

Habilitar el repositorio de herramientas satellite a la llave de activación
```
[nova@satellite ~]$ hammer activation-key content-override --content-label satellite-tools-6.9-for-rhel-8-x86_64-rpms --value 1 --organization 'OpenNova' --name rhel84
```

Reutilizar el cliente asignado, **des-registrar y registrar** con la nueva llave de activación **rhel82**
```
[root@client01 ~]# subscription-manager unregister
[root@client01 ~]# subscription-manager clean
[root@client01 ~]# yum clean all
[root@client01 ~]# subscription-manager register --org="OpenNova" --activationkey="rhel84"
[root@client01 ~]# yum repolist
[root@client01 ~]# yum list all
```

Borrar llave de activacion
```
[nova@satellite ~]$ hammer activation-key delete --organization 'OpenNova' --name rhel84
Activation key deleted.
```

Verificar que la llave se haya borrado
```
[nova@satellite ~]$ hammer activation-key list --organization 'OpenNova'
---|-------|----------------|-----------------------|--------------------------
ID | NAME  | HOST LIMIT     | LIFECYCLE ENVIRONMENT | CONTENT VIEW
---|-------|----------------|-----------------------|--------------------------
1  | rhel8 | 1 of Unlimited | Library               | Default Organization View
---|-------|----------------|-----------------------|--------------------------
```

# Laboratorio de la Unidad: 
<br>**1. Registrar el cliente asignado mediante procedimiento manual indicado en la demostración**
<br> Instalar el paquete zsh por la herramienta grafica dentro del tab de Packages.
<br> Instalar el Red Hat Security Advisore: RHSA-2021:3548 por la herramienta grafica dentro del tab Errata.
<br> Una vez registrado y validado, proceder a des-registrarlo para registrarlo por una llave de activación.
<br>
<br>**2. Registrar el cliente asignado mediante procedimiento de llave de activación se deberá crear la llave de activación AK_RHEL8_USER_X como se muestra en la demostración, donde X es el numero de su usuario del 1 al 6**
<br> Una vez creada la llave proceder a registrar el cliente asignado utilizando la llave de activación AK_RHEL8_USER_X donde X es el numero de cliente del 1 al 6


<h1>Entendimiento y gestión de paquetes de software</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de paquetes de software en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de paquetes de software en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Visualizar contenido de suscripciones. (Demostrativo)
<br>- Visualizar contenido de repositorios Red Hat. (Demostrativo)
<br>- Visualizar contenido de productos. (Demostrativo)
<br>- Creación de contenido de credenciales. (Demostrativo)
<br>- Creación de contenido de productos personalizado. (Demostrativo)
<br>- Modificación de llave de activación para producto personalizado. (Demostrativo)
<br>- Crear plan de sincronizacion programado. (Demostrativo)
<br>- Visualizar contenidos sincronizados. (Demostrativo)
<br>- Laboratorio: Crear repositorio personalizado con llave de contenido personalizada y plan de sincronizacion programado de canal base.
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Visualizar contenido de suscripciones. (Demostrativo)
La siguiente demostración tiene como finalidad aprender los contenidos de software en satellite.

**Content > Subscriptions**

Visualizar la pagina de **Suscripciones** y las opciones para cagar manifiesto.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat800.png?raw=true"width="800" height="400"></p>

En la pagina de Suscripciones darle click al boton **Manage manifest**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat801.png?raw=true"width="800" height="400"></p>

Visualizar la opción de Subscription Manifest

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat802.png?raw=true"width="800" height="400"></p>

# Visualizar contenido de repositorios Red Hat. (Demostrativo)

**Content > Red Hat Repositories**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat803.png?raw=true"width="800" height="400"></p>

En la pagina de **Red Hat Repositories** Visualizar las opciones de Repositorios Disponibles y Repositorios Habilitados

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat804.png?raw=true"width="800" height="400"></p>

En repositorios disponibles inspeccionar el repositorio de Red Hat Enterprise Linux 7 como muestra la siguiente imagen

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat805.png?raw=true"width="800" height="400"></p>


# Visualizar contenido de productos. (Demostrativo)

**Content > Product**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat806.png?raw=true"width="800" height="400"></p>

En la pagina de **Productos** Visualizar los productos disponibles

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat807.png?raw=true"width="800" height="400"></p>

Hacer click en el producto Red Hat Enteprise Linux for x86_64 y visualizar el tab Repositorios

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat808.png?raw=true"width="800" height="400"></p>

Hacer click en el producto Red Hat Enteprise Linux Server y visualizar el tab Repositorios

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat809.png?raw=true"width="800" height="400"></p>

# Creación de contenido de credenciales. (Demostrativo)

**Content > Content Credentials**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat810.png?raw=true"width="800" height="400"></p>

En la pagina de **Content Credentials** hacer click en el botón **Create Content Credential**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat811.png?raw=true"width="800" height="400"></p>

Ingresar la información como se muestra en pantalla. En el botón examinar deberán ubicar el archivo **CUSTOM-GPG-KEY.txt**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat812.png?raw=true"width="800" height="400"></p>

Verificar que el contenido de la credencial se haya creado de manera satisfactoria.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat813.png?raw=true"width="800" height="400"></p>

# Creación de contenido de productos personalizado. (Demostrativo)

**Content > Product** 
En la pagina de Productos dar click al boton **Crear Product**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat814.png?raw=true"width="800" height="400"></p>

Ingresar la información como se muestra en la siguiente imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat815.png?raw=true"width="800" height="400"></p>

Luego ir al tab Repositorios y darle click al botón **Nuevo repositorio**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat816.png?raw=true"width="800" height="400"></p>

En la pagina siguiente, en Nuevo repositorio ingresar la información de: Nombre, Etiqueta, Descripción, Tipo.
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat817.png?raw=true"width="800" height="400"></p>

Darle click al boton **Guardar**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat818.png?raw=true"width="800" height="400"></p>

Verificar que el repositorio Java IBM se haya creado de manera satisfactoria
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat819.png?raw=true"width="800" height="400"></p>

Hacer click al repositorio Java IBM e ir a la opcion de cargar paquete, ahi se debera cargar los paquetes: java-1.8.0-ibm-1.8.0.6.15-1.el8_2.x86_64.rpm, java-1.8.0-ibm-headless-1.8.0.6.15-1.el8_2.x86_64.rpm, una vez seleccionados dar al boton **Cargar**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat821.png?raw=true"width="800" height="400"></p>

Verificar que los paquetes se hayan cargado de manera satisfactoria, en la opcion de Recuento de contenido darle click al numero 2 en la opcion de Paquetes
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat822.png?raw=true"width="800" height="400"></p>

Verificar que se encuentren los paquetes cargados
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat823.png?raw=true"width="800" height="400"></p>

# Modificación de llave de activación para producto personalizado. (Demostrativo)

Para poder probar el repositorio personalizado debemos hacer un ajuste a la llave de activación "rhel8" creada en la sección anterior.

**Content >  Activation Keys**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat824.png?raw=true"width="800" height="400"></p>

En la pagina de Llaves de activación darle click a la llave de nombre **rhel8**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat825.png?raw=true"width="800" height="400"></p>

Ir al tab Suscripciones e ingresar la información como se muestra en la siguiente imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat826.png?raw=true"width="800" height="400"></p>

Una vez realizado esto procedemos a re-registrar nuestro cliente y registrarlo con la nueva llave de activación. Antes de comenzar se deberá borrar el registro del cliente de **Hosts > Content Hosts**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat826.png?raw=true"width="709" height="400"></p>

En el sistema operativo cliente ejecutar los siguientes comandos
```
[root@client01 ~]# subscription-manager unregister
[root@client01 ~]# subscription-manager clean
[root@client01 ~]# yum clean all
[root@client01 ~]# subscription-manager register --org="Default_Organization" --activationkey="rhel8"
```

Una vez registrado consultar los repositorios disponibles
```
[root@client01 ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                      repo name
Default_Organization_Custom_Java_IBM                         Java IBM
rhel-8-for-x86_64-appstream-rpms                             Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                                Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
satellite-tools-6.10-for-rhel-8-x86_64-rpms                   Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)
```

Listar el paquete especifico de java ibm
```
[root@client01 ~]# yum list java-1.8.0-ibm*
Updating Subscription Management repositories.
Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)                                                30 kB/s | 2.8 kB     00:00
Red Hat Satellite Tools 6.10 for RHEL 8 x86_64 (RPMs)                                                    31 kB/s | 2.1 kB     00:00
Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)                                                   36 kB/s | 2.4 kB     00:00
Java IBM                                                                                                26 kB/s | 2.1 kB     00:00
Available Packages
java-1.8.0-ibm.x86_64                                 1:1.8.0.6.15-1.el8_2                         Default_Organization_Custom_Java_IBM
java-1.8.0-ibm-headless.x86_64                        1:1.8.0.6.15-1.el8_2                         Default_Organization_Custom_Java_IBM
```

Instalar el paquete con el siguiente comando
```
[root@client01 ~]# yum install -y java-1.8.0-ibm
```
Consultar el paquete instalado
```
[root@client01 ~]# rpm -qa | grep java-
java-1.8.0-ibm-headless-1.8.0.6.15-1.el8_2.x86_64
java-1.8.0-ibm-1.8.0.6.15-1.el8_2.x86_64
```

# Crear plan de sincronizacion programado. (Demostrativo)
**Content > Sync Plans** 
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat827.png?raw=true"width="800" height="400"></p>

En la pagina de Planes de sincronizacion darle click al botón **Crear plan de sincronizacion**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat828.png?raw=true"width="800" height="400"></p>

En la pagina Crear plan de sincronizacion ingresar los datos como se muestra en la siguiente imagen y darle click al boton **Guardar**
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat829.png?raw=true"width="800" height="400"></p>

Verificar en el tab de Información que el plan se haya creado de manera correcta
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat830.png?raw=true"width="800" height="400"></p>

En el tab de Productos se deberá añadir el producto para la sincronizacion programada
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat831.png?raw=true"width="800" height="400"></p>

Validar que el producto se ha ingresado de manera correcta
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat832.png?raw=true"width="800" height="400"></p>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat833.png?raw=true"width="800" height="400"></p>

Ir nuevamente al tab de Información y verificar que tenga en Información básica la cantidad de 1 en Productos como se muestra en la imagen
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat834.png?raw=true"width="800" height="400"></p>

En Planes de sincronizacion se deberá haber creado el plan indicado
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat835.png?raw=true"width="800" height="400"></p>

# Visualizar contenidos sincronizados. (Demostrativo)
**Content > Sync Status** 

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat836.png?raw=true"width="800" height="400"></p>

Visualizar el estado de la sincronizacion de los productos
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat837.png?raw=true"width="800" height="400"></p>

# Laboratorio de la Unidad: 
<br>**1. Crear una credencial de nombre "CustomX GPG KEY" como se indica en la demostración, utilizar el procedimiento como referencia**
<br> La llave gpg la podrá descargar del recurso compartido.
<br>
<br>**2. Crear un Producto de nombre "CustomX Java" como se indica en la demostración, utilizar el procedimiento como referencia**
<br> El nombre del repositorio del Producto se llamara "Java IBM" y podrá descargar los paquetes del recurso compartido
<br>
<br>**3. Deberá actualializar la llave de activación AK_RHEL8_USER_X como se indica en la demostración, utilizar el procedimiento como referencia**
<br> Deberá suscribir el producto CustomX Java a la llave de activación
<br>
<br>**4. Re-registrar el cliente con la llave de activación AK_RHEL8_USER_X modificada como se indica en la demostración, utilizar el procedimiento como referencia**
<br> Borrar el cliente asignado de la pagina de Host de contenido y luego aplicar los comandos subscription-manager para des-registrar u registrar el host de contenido con la nueva llave. Adicionalemente deberá instalar el paquete java-1.8.0-ibm, este deberá poder instalarse sin errores.
<br>
<br>**5. Crear un plan de sincronizacion llamado "CustomX Sync Plan" como se indica en la demostración, utilizar el procedimiento como referencia**
<br> Asociar el producto "CustomX Java" y deberá ejecutarse todos los viernes a las 11:45 pm.


<h1>Gestión de Vistas</h1>

<p>
<strong>Meta:</strong>
<br>Conocer las vistas de recursos de Satellite
</p>
<p>
<strong>Objetivos:</strong>
<br>- Registrar una vista nueva dentro de un entorno customizado

</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de vistas
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Crear un nuevo entorno</strong>
<br><strong>- Crear y publicar una vista en el entorno</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>


<h3><br><strong>Crear un nuevo entorno</strong></h3>
Para crear un nuevo entorno, nos dirigimos a la seccion Content > Lifecycle Environments  y le damos crear un nuevo entorno de ciclo de vida.
<br>
<br>

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10101R.jpg?raw=true"width="800" height="400"></p>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10102R.jpg?raw=true"width="800" height="400"></p>
En la pestaña de nuevo entorno colocar:<br>
Nombre: <strong>Build</strong><br>
Label: <strong>Build</strong><br> 
Descripción: <strong>Build Environment</strong><br>
<br>
Luego darle click al boton <strong>Save</strong><br>
<br>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10103R.jpg?raw=true"></p>
<br>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10104R.jpg?raw=true"width="800" height="400"></p>
Crear un nuevo entorno llamado Test que este a continuacion de Build<br>
Nombre: <strong>Test</strong><br>
Label: <strong>Test</strong><br> 
Prior Environment: <strong>Build</strong><br>
<br>
Luego darle click al boton <strong>Save</strong><br>
<br>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10105R.jpg?raw=true"></p>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10106R.jpg?raw=true"></p>
Crear un nuevo entorno llamado Test que este a continuacion de Build<br>
Nombre: <strong>Deploy</strong><br>
Label: <strong>Deploy</strong><br> 
Prior Environment: <strong>Test</strong><br>
<br>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10107R.jpg?raw=true"></p>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat10108R.jpg?raw=true"></p>
<br><h3><strong>Crear y publicar una vista en el entorno</strong></h3>

Ahora que tenemos un nuevo entorno, podemos crear una nueva vista en la seccion Content > Content Views 
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1003.png?raw=true"></p>

Nombramos la vista nueva
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1004.png?raw=true"></p>

En el vista nueva, seleccionamos el repositorio Base del canal de RHEL8 para incluirlo
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1005.png?raw=true"></p>

Ahora podemos publicar la vista
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1006.png?raw=true"></p>

Guardamos la version 1 de nuestra vista
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1007.png?raw=true"></p>

Cuando termine de publicar, con le damos click al boton promover
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1008.png?raw=true"></p>

Ahora le damos check a nuestro entorno para que la vista sea promovida en ella
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1009.png?raw=true"></p>

Podemos ingresar a la seccion de Hosts > Todos los hosts y editar las propiedades del host
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1010.png?raw=true"></p>

Editamos las propiedades para que este host pertenesca a nuestro entorno y vista customizada
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat1011.png?raw=true"></p>

Ahora regresamos a la vista de contenidos y los recursos empezaran a registrarse en el entorno a medida que sean registrados y puedas ser enviados a futuros reportes

## Laboratorio de la Unidad
<br>1. Cree un nuevo entorno de ciclo de vida que contengo lo siguiente: **DesarrolloX**, **CertificacionX**, **ProduccionX**. Donde **X** es reemplazado por el numero de estación de cada asistente que va del **1** al **6**. Ejemplo: Desarrollo9, Certificacion9, Produccion9.
<br>
<br>2. Cree una vista de contenido llamado BaseX, en la versión inicial solamente adicione el repositorio yum: Red Hat Enterprise Linux 8 for x86_64 - BaseOS RPMs 8 y publíquelo. Una vez publicado promuévalo a los ambientes **DesarrolloX, CertificacionX y ProduccionX**.
<br>
<br>3. Genere una nueva versión 2.0 de la vista de contenido Base que incluya los repositorios: **Red Hat Enterprise Linux 8 for x86_64 - AppStream RPMs 8** y **Red Hat Satellite Tools 6.9 for RHEL 8 x86_64 RPMs**  y promuevalo a los ambientes: **DesarrolloX, CertificacionX y ProduccionX**.
<br>
<br>4. Genere una llave de activación para realizar un re-registro del clienteX de su laboratorio, utilizar los siguientes datos:
       ActivationKey Name: **AK_BASE_RHEL8_USER_X**.<br>
       En ambiente seleccionar: **ProduccionX**<br>
       Vista de Contenido: **BaseX**<br>
       Tab de suscripciones: **Agregarle una Suscripcion disponible**<br>
       Tab de Juego de repositorios: **Habilitar los repositorios correspondientes**<br>
       Finalmente Registrar el cliente correspondiente utilizando la llave de activación creada: <br>
       **subscription-manager register --org="Opennova" --activationkey="AK_USERX_BASE_PROD"**<br>
       verificar que dispone de los repositorios configurados en la vista de contenido. Pruebe instalar el paquete **zsh**.
<br>


<h1>Validación de los reportes sacados por RH Satellite</h1>

<p>
<strong>Meta:</strong>
<br>Conocer los reportes de Satellite
</p>
<p>
<strong>Objetivos:</strong>
<br>- Registrar una vista nueva dentro de un entorno customizado

</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de reportes
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>

Una de las características interesantes de la versión Red Hat Satellite 6 es el nuevo motor de informes. El servidor satélite suele ser un punto focal del entorno de Red Hat de una organización, y el motor de informes permite a los usuarios de satélite crear informes que se pueden exportar. Estos informes pueden incluir detalles sobre los hosts del cliente Satellite, suscripciones, erratas aplicables, etc. El motor de informes utiliza el lenguaje Ruby (ERB) incorporado.

Satellite 6.5 incluye varios informes predefinidos proporcionados por Red Hat, a la vez que proporciona un motor de informes que los usuarios de Satellite pueden utilizar para personalizar los informes incluidos o para crear sus propios informes personalizados.

Los informes incluidos en Satellite 6 utilizan el formato de valores separados por comas (CSV); sin embargo, en esta publicación también exploraremos la creación de un informe personalizado que utilice formato HTML.

<h3><strong>Descripción general de los informes incluidos con Satellite 6</strong></h3>

Satellite incluye diferentes informes como:
<br>- El informe de erratas aplicables muestra una lista de erratas que se aplican a los hosts de contenido (opcionalmente se puede filtrar por hosts o erratas).
<br>- El informe de estados de host muestra el estado de sus hosts satélite (opcionalmente puede filtrar por hosts).
<br>- El informe de hosts registrados muestra información sobre sus hosts de satélite, como la dirección IP, la versión del sistema operativo y las suscripciones adjuntas (opcionalmente, puede filtrar por hosts).
<br>- El informe de suscripciones muestra información sobre las suscripciones, como la cantidad, el número disponible y el SKU (opcionalmente se puede filtrar por parámetros de suscripción).
<br>- Otros


Para generar un informe, vaya al menú Monitor y seleccione Plantillas de informes . En este punto, haga clic en el botón Generar a la derecha del informe que le gustaría generar. El informe solicitará la entrada del usuario para filtrar opcionalmente los resultados del informe. Deje el filtro en blanco para ver todos los resultados, o puede escribir un filtro para limitar los resultados del informe.

El instructor demostrara la generación de informes con las plantillas que Red Hat entrega en la solución de Satellite.

<h3><strong>Ejercicio propuesto</strong></h3>
Clone el reporte que creo el instructor y genere el archivo de reporte que pueda exportar a un servidor web

<h3><strong>Solución<strong></h3>

Ubique el reporte del instructor y clonelo, el nombre del reporte clonado deberá ser: Reporte_User_X, donde x es el numero de su usuario del 1 al 6.
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat901.png?raw=true"></p>

Genere su reporte personal utilizando el reporte clonado: **Reporte_User_X**, donde x es el numero de su usuario del 1 al 6, con el formato HTML y visualícelo.
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat902.png?raw=true"></p>

<br> Como opcional:
<br>Instale un servidor web en su equipo asignado y cargue el reporte de su cliente
<br>`# yum install httpd -y`
<br>`# systemctl enable httpd`
<br>`# systemctl start httpd`
<br>`# firewall-cmd --permanent --add-service=http`
<br>`# firewall-cmd --permanent --add-service=https`
<br>`# firewall-cmd --reload`
<br>`# cd /var/www/html/`
<br>Cargue el archivo de reporte en su equipo asignado
<br>`# ln -s Instructor-2020-09-01.html  index.html`
<br>Validar la pagina por un navegador

- Agregar Reposiorio de tercero 