<h1>Entendimiento y gestión de organizaciones</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de organizaciones y ubicaciones en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de Organizaciones y Ubicaciones en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Crear Organizaciones en Satellite por GUI. (Demostrativo)
<br>- Crear Organizaciones en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Ubicaciones en Satellite por GUI. (Demostrativo)
<br>- Crear Ubicaciones en Satellite por CLI hammer. (Demostrativo)
<br>- Laboratorio: Creando Organizaciones y Ubicaciones en Red Hat Satellite por GUI y Hammer


# Crear Organizaciones en Satellite por GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a crear organizaciones por la herramienta gráfica.

**Administrar > Organizaciones**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat500.png?raw=true"width="800" height="400"></p>

En la pagina de Organziaciones darle click al boton **Nueva organización**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat501.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat502.png?raw=true"width="800" height="400"></p>

Verificar que la nueva organización se haya creado de manera satisfactoria en la pagina **Organizaciones**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat503.png?raw=true"width="800" height="400"></p>

# Crear Organizaciones en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear la organización **Aplicaciones** con etiqueta **apps** y descripción **'Servidores del área de aplicaciones'**
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
8  | Aplicaciones         | Aplicaciones         | Servidores del área de aplicaciones | apps
1  | Redhat               | Redhat               |                                     | Redhat               
---|----------------------|----------------------|-------------------------------------|---------------------
```

Borrar la organización **Aplicaciones**
```
[root@satellite ~]# hammer organization delete --name Aplicaciones
[....................................................................................................................................................] [100%]
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION            | LABEL
---|----------------------|----------------------|------------------------|---------------------
1  | Redhat               | Redhat               |                        | Redhat             
---|----------------------|----------------------|------------------------|---------------------
```

# Crear Ubicaciones en Satellite por GUI. (Demostrativo)
**Administrar > Ubicaciones**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat504.png?raw=true"width="800" height="400"></p>

En la pagina de Ubicaciones darle click al boton **Nueva ubicacion**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat505.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat506.png?raw=true"width="800" height="400"></p>

Verificar que la nueva ubicacion se haya creado de manera satisfactoria en la pagina **Ubicaciones**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat507.png?raw=true"width="800" height="400"></p>

Asociar la nueva ubicación Panamá a la organización Global Bank

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat508.png?raw=true"width="800" height="400"></p>

En la pagina de Organizaciones darle click al boton **Editar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat512.png?raw=true"width="800" height="400"></p>

**Ubicaciones > Panamá y darle click al símbolo de las flechas**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat509.png?raw=true"width="800" height="400"></p>

Luego darle click al botón **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat510.png?raw=true"width="800" height="400"></p>

En la parte superior izquierda en la parte oscura validar que exista la **organización Global Bank** y **la ubicación Panamá**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat511.png?raw=true"width="800" height="400"></p>

# Crear Ubicaciones en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear la ubicación **'Tegucigalpa'** con la descripción 'Data Center Level 3'
```
[root@satellite ~]# hammer location create --name 'Tegucigalpa' --description 'Data Center Level 3'
Location created.
```
Listar las ubicaciones para validar
```
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Santiago         | Santiago         |
6  | Tegucigalpa      | Tegucigalpa      | Data Center Level 3
---|------------------|------------------|--------------------
```
Borrar la ubicación **'Tegucigalpa'**
```
[root@satellite ~]# hammer location delete --name 'Tegucigalpa'
Location deleted.
```
Listar las ubicaciones para validar
```
[root@satellite ~]# hammer location list
---|------------------|------------------|---------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|---------------
1  | Santiago         | Santiago         |
---|------------------|------------------|---------------
```

Crear la organización y ubicación eliminadas en los pasos anteriores
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
[root@satellite ~]# hammer location create --name 'Tegucigalpa' --description 'Data Center Level 3'
```
Asignar la ubicación **'Tegucigalpa'** a la organización **Aplicaciones**
```
[root@satellite ~]# hammer organization add-location --help
Usage:
    hammer organization add-location [OPTIONS]

Options:
 --id ID                         Organization ID
 --location LOCATION_NAME        Location name
 --location-id LOCATION_ID
 --location-title LOCATION_TITLE Location title
 --name NAME                     Organization name
 --title TITLE                   Organization title
 -h, --help                      Print help
```
```
[root@satellite /]# hammer organization list
---|--------------|--------------|-------------------------------------|-------
ID | TITLE        | NOMBRE       | DESCRIPCIÓN                         | LABEL 
---|--------------|--------------|-------------------------------------|-------
9  | Aplicaciones | Aplicaciones | Servidores del área de aplicaciones | apps  
1  | Redhat       | Redhat       |                                     | Redhat
---|--------------|--------------|-------------------------------------|-------

```
```
[root@satellite /]# hammer location list
---|-------------|-------------|--------------------
ID | TITLE       | NOMBRE      | DESCRIPCIÓN        
---|-------------|-------------|--------------------
2  | Santiago    | Santiago    |                    
10 | Tegucigalpa | Tegucigalpa | Data Center Level 3
---|-------------|-------------|--------------------
```
```
[root@satellite ~]# hammer organization add-location --name Aplicaciones --location 'Tegucigalpa'
The location has been associated.
```
```
[root@satellite /]# hammer organization info --name Aplicaciones | tail -n 10

Locations:              
    Tegucigalpa
Created at:             2022/04/26 17:17:04
Updated at:             2022/04/26 17:17:09
Label:                  apps
Descripción:            Servidores del área de aplicaciones
Red Hat Repository URL: https://cdn.redhat.com
Simple Content Access:  Disabled
Service Levels:
```
# Laboratorio de la Unidad
<br>
### <br>**1. Crear una Organización y Ubicaciones utilizando la GUI**
<br>**Crear una Organización con los siguiente datos:**
<br>Nombre: **A Definir**
<br>Label: **A Definir**
<br>
<br>**Crear una Ubicación con los siguiente datos:**
<br>Nombre: **A Definir**
<br>Descripción: **'A Definir'**
<br>**Asociar la Ubicación Panamá a la Organización Aplicaciones**
<br>

<br>**Asociar la Ubicación a la Organización creada**

<br>Utilizar la demostración previa como solucionario para este laboratorio. 
<br>Si tiene dudas o consultas escriba a los instructores a cargo por el chat.


<h1>Entendimiento y gestión de usuarios</h1>
<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de organizaciones y ubicaciones en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de Organizaciones y Ubicaciones en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Crear Usuarios en Satellite por GUI. (Demostrativo)
<br>- Crear Usuarios en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Grupos en Satellite por GUI. (Demostrativo)
<br>- Crear Grupos en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Roles en Satellite por GUI. (Demostrativo)
<br>- Crear Roles en Satellite por CLI hammer. (Demostrativo)
<br>- Laboratorio: Creando usuarios, grupos y roles en Red Hat Satellite por GUI y CLI
</p>

# Crear usuarios en Satellite por GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a crear usuarios por la herramienta gráfica.

**Administrar > Usuarios**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat600.png?raw=true"width="800" height="400"></p>

En la pagina de Usuarios darle click al boton **Crear usuario**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat601.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat602.png?raw=true"width="800" height="400"></p>

Verificar que el nuevo usuario se haya creado de manera satisfactoria en la pagina **Usuarios**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603.png?raw=true"width="800" height="400"></p>

Seleccionar en la lista de la **columna acciones** la opción **Impersonate** para validar los accesos efectivos

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_00.png?raw=true"width="800" height="400"></p>

Verificar que se ha cambiado al usuario temporalmente de manera satisfactoria

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_01.png?raw=true"width="800" height="400"></p>

Marcar el símbolo de Impersonate y confirmar para salir del modo

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_02.png?raw=true"width="800" height="400"></p>

Hacer click en el **nombre del usuario** para modificar sus propiedades y adicionarle el **rol de administrador**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_04.png?raw=true"width="800" height="400"></p>

Dentro del las opciones de **roles** marcar la **casilla de Administrador** y presionar el botón **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_05.png?raw=true"width="800" height="400"></p>

Verificar que el usuario ahora tenga en la **columna Administrador** el check **activado**.

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_06.png?raw=true"width="800" height="400"></p>

Salir temporalmente de la cuenta de administrador para validar el acceso a nivel administrador para el usuario

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_07.png?raw=true"width="800" height="400"></p>

Ingresar las credenciales

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_08.png?raw=true"width="800" height="400"></p>

Validar el acceso y rol Administrador

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat603_09.png?raw=true"width="800" height="400"></p>

# Crear usuarios en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear usuario con los datos que se muestran en la siguiente salida.

```
[root@satellite ~]# hammer user create --login andy.reyes --firstname Andy --lastname Reyes --mail andy.reyes@example.com --default-organization 'Redhat' --default-location 'Santiago' --password redhat --auth-source 'Internal' --admin true
```
NOTA: Para identificar la información de organización,ubicación y fuente de autenticación utilizar los comandos a continuación.
```
[root@satellite ~]# hammer organization list

[root@satellite ~]# hammer location list

[root@satellite ~]# hammer auth-source list
```

Listar los usuarios para validar
```
[root@satellite ~]# hammer user list
---|------------|------------|------------------------|-------|----------|---------------------|--------------
ID | LOGIN      | NOMBRE     | EMAIL                  | ADMIN | DISABLED | LAST LOGIN          | AUTHORIZED BY
---|------------|------------|------------------------|-------|----------|---------------------|--------------
4  | admin      | Admin User | root@local             | sí    | no       | 2022/04/26 17:42:54 | Internal     
5  | andy.reyes | Andy Reyes | andy.reyes@example.com | sí    | no       |                     | Internal     
---|------------|------------|------------------------|-------|----------|---------------------|--------------
```

Validar el acceso por GUI

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat618.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat617.png?raw=true"width="800" height="400"></p>

Actualizar la contraseña del usuario andy.reyes
```
[root@satellite ~]# hammer user update --password redhat123 --login andy.reyes
[Foreman] Username: andy.reyes
[Foreman] Password for andy.reyes:
User [andy.reyes] updated.
```
Validar que ahora acepte la nueva contraseña volviendo a realizar login.

Borrar el usuario andy.reyes
```
[root@satellite ~]# hammer user delete --login andy.reyes
User [andy.reyes] deleted.
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer user list
---|-------|------------|------------|-------|----------|---------------------|--------------
ID | LOGIN | NOMBRE     | EMAIL      | ADMIN | DISABLED | LAST LOGIN          | AUTHORIZED BY
---|-------|------------|------------|-------|----------|---------------------|--------------
4  | admin | Admin User | root@local | sí    | no       | 2022/04/26 21:18:17 | Internal     
---|-------|------------|------------|-------|----------|---------------------|--------------
```

# Crear Grupos de usuarios en Satellite por GUI. (Demostrativo)
**Administrar > Grupos de usuario**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat604.png?raw=true"width="800" height="400"></p>

En la pagina de Grupos de usuario darle click al botón **Crear grupos de usuario**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat605.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat606.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat607.png?raw=true"width="800" height="400"></p>

Verificar y editar el grupo de usuarios

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat608_00.png?raw=true"width="800" height="400"></p>

En la opción de **roles** seleccionar la **casilla de Administrar** y darle al botón **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat608_01.png?raw=true"width="800" height="400"></p>

# Crear Grupos de usuario en Satellite por CLI hammer. (Demostrativo)

Crear el grupo de usuario dba_admins con los datos que se muestran en la siguiente salida.
```
[root@satellite ~]# hammer user-group create --name dba_admins --admin true --users andy.reyes
User group [dba_admins] created.
```
Listar los grupos de usuario para validar
```
[root@satellite ~]# hammer user-group list
---|------------|------
ID | NOMBRE     | ADMIN
---|------------|------
2  | dba_admins | sí   
---|------------|------
```
Listar la información del grupo de usuario dba_admins

```
[root@satellite ~]# hammer user-group info --name dba_admins
ID:                   2
Nombre:               dba_admins
Admin:                sí
Users:                
    andy.reyes
User groups:          

External user groups: 

Roles:                
```
Listar la información del usuario y verificar que tiene el grupo asociado
```
ID:                    6
Login:                 andy.reyes
Nombre:                Andy Reyes
Email:                 andy.reyes@example.com
Admin:                 sí
Disabled:              no
Last login:            
Authorized by:         Internal
Effective admin:       sí
Locale:                default
Timezone:              default
Descripción:           
Default organization:  Redhat
Default location:      Santiago
Roles:                 

User groups:           
 1) Usergroup: dba_admins
    Roles:
Inherited User groups: 

Created at:            2022/04/26 21:25:42
Updated at:            2022/04/26 21:25:42
```
CAMBIAR
Crear y agregar un nuevo usuario al grupo dba_admins
```
[root@satellite ~]# hammer user create --login andy.reyes --firstname Andy --lastname Reyes --mail andy.reyes@example.com --default-organization 'Redhat' --default-location 'Santiago' --password redhat --auth-source 'Internal' --admin true

[root@satellite ~]# hammer user-group add-user --user c.suarez --name dba_admins
The user has been associated.
[root@satellite ~]# hammer user-group info --name dba_admins
ID:                   2
Nombre:               dba_admins
Admin:                sí
Users:                
    andy.reyes
    c.suarez
User groups:          

External user groups: 

Roles:                

Created at:           2022/04/26 21:27:14
Updated at:           2022/04/26 21:27:14
```

Modificar el nombre del grupo de usuarios a dbas_admin
```
[root@satellite ~]# hammer user-group update --name dba_admins --new-name dbas_admins
User group [dbas_admins] updated.
[root@satellite ~]# hammer user-group list
---|-------------|------
ID | NOMBRE      | ADMIN
---|-------------|------
2  | dbas_admins | sí   
---|-------------|------

[root@satellite ~]# hammer user-group info --name dbas_admins
ID:                   2
Nombre:               dbas_admins
Admin:                sí
Users:                
    andy.reyes
    c.suarez
User groups:          

External user groups: 

Roles:                

Created at:           2022/04/26 21:27:14
Updated at:           2022/04/26 21:44:57
```


Borrar el grupo de usuarios **dbas_admin**
```
[root@satellite ~]# hammer user-group delete --name dbas_admins
User group [dbas_admins] deleted.
```
Listar el grupo de usuario para validar
```
[root@satellite ~]# hammer user-group list
---|--------|------
ID | NOMBRE | ADMIN
---|--------|------
```
# Crear Roles en Satellite por GUI. (Demostrativo)
**Administrar > Roles**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat609.png?raw=true"width="800" height="400"></p>

En la pagina de Roles darle click al botón **Crear rol**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat610.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al botón **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat611.png?raw=true"width="800" height="400"></p>

Verificar que el rol se haya creado de manera satisfactoria y darle click al botón **Filtros**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat612.png?raw=true"width="800" height="400"></p>

En la pagina de filtros darle click al botón **Crear filtro**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat613.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al botón **Enviar**

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat614.png?raw=true"width="800" height="400"></p>

Verificar que el filtro se haya creado de manera satisfactoria

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat615.png?raw=true"width="800" height="400"></p>

Validar en el perfil de un usuario si en la opción de **roles** ahora se pueda buscar el rol Application Admins como muestra la imagen

<p align="left"><img src="https://github.com/gpulido-redhat/tecnologiasredhat/blob/master/images/sat/sat616.png?raw=true"width="800" height="400"></p>

# Crear Roles en Satellite por CLI hammer. (Demostrativo)

Crear el rol **Database Admins** con los datos que se muestran en la siguiente salida.
```
[root@satellite ~]# hammer role create --name 'Database Admins' --description 'Administradores de Base de Datos' --organization 'Redhat' --location 'Santiago'
User role [Database Admins] created.
```
Listar los roles para validar
```
[root@satellite ~]# hammer role list
---|--------------------------------|--------
ID | NOMBRE                         | BUILTIN
---|--------------------------------|--------
16 | Ansible Roles Manager          | no     
17 | Ansible Tower Inventory Reader | no     
11 | Auditor                        | no     
10 | Bookmarks manager              | no     
20 | Boot disk access               | no     
28 | Compliance manager             | no     
27 | Compliance viewer              | no     
23 | Content Exporter               | no     
22 | Content Importer               | no     
29 | Create ARF report              | no     
33 | Database Admins                | no     
1  | Default role                   | sí     
19 | Discovery Manager              | no     
18 | Discovery Reader               | no     
7  | Edit hosts                     | no     
5  | Edit partition tables          | no     
30 | ForemanRhCloud                 | no     
2  | Manager                        | no     
3  | Organization admin             | no     
21 | Register hosts                 | no     
15 | Remote Execution Manager       | no     
14 | Remote Execution User          | no     
9  | Site manager                   | no     
4  | System admin                   | no     
12 | Tasks Manager                  | no     
13 | Tasks Reader                   | no     
8  | Viewer                         | no     
6  | View hosts                     | no     
25 | Virt-who Manager               | no     
24 | Virt-who Reporter              | no     
26 | Virt-who Viewer                | no     
32 | Webhooks Manager               | no     
31 | Webhooks Reader                | no     
---|--------------------------------|--------
```
También se puede simplificar la vista con el siguiente comando
```
[root@satellite ~]# hammer role list --search 'Database Admins'
---|-----------------|--------
ID | NAME            | BUILTIN
---|-----------------|--------
33 | Database Admins | no
---|-----------------|--------
```
Listar el permiso **access dashboard**
```
[root@satellite ~]# hammer filter available-permissions --search 'access_dashboard'
---|------------------|----------------
ID | NOMBRE           | RESOURCE       
---|------------------|----------------
37 | access_dashboard | (Miscellaneous)
---|------------------|----------------
```
Asociar permiso **access_dashboard** a rol **Database Admins**
```
[root@satellite ~]# hammer filter create --permissions 'access_dashboard' --role 'Database Admins'
```

Listar el filtro asociado al rol 'Database Admins'
```
[root@satellite ~]# hammer filter list --search 'Database Admins'
----|-----------------|--------|------------|-----------|-----------------|-----------------
ID  | RESOURCE TYPE   | SEARCH | UNLIMITED? | OVERRIDE? | ROLE            | PERMISSIONS     
----|-----------------|--------|------------|-----------|-----------------|-----------------
335 | (Miscellaneous) | none   | sí         | no        | Database Admins | access_dashboard
----|-----------------|--------|------------|-----------|-----------------|-----------------
```

Asignar el rol 'Database Admins' al usuario 'dbasuser'
```
[root@satellite ~]# hammer user add-role --role 'Database Admins' --login 'dbasuser'
```


Modificar el nombre del rol 'Database Admins' a 'Oracle Database Admins'
```
[root@satellite ~]# hammer role update --new-name 'Oracle Database Admins' --name 'Database Admins'
User role [Oracle Database Admins] updated.
```

Validamos que el cambio conserve el permiso **access_dashboard** hacia el rol **'Oracle Database Admins'**
```
[root@satellite ~]# hammer filter list --search 'Oracle Database Admins'
----|-----------------|--------|------------|-----------|------------------------|-----------------
ID  | RESOURCE TYPE   | SEARCH | UNLIMITED? | OVERRIDE? | ROLE                   | PERMISSIONS
----|-----------------|--------|------------|-----------|------------------------|-----------------
321 | (Miscellaneous) | none   | yes        | no        | Oracle Database Admins | access_dashboard
----|-----------------|--------|------------|-----------|------------------------|-----------------
```
Borrar el rol 'Oracle Database Admins'
```
[root@satellite ~]# hammer role delete --name 'Oracle Database Admins'
User role [Oracle Database Admins] deleted.
```

# Laboratorio de la Unidad
<br>El siguiente laboratorio se realizara en el servidor Satellite instalado en el capitulo anterior
<br>
### <br>**1. Crear un usuario, grupo y rol utilizando la GUI**
<br>**Crear una usuario con los siguiente datos:**
<br> Login: **Por Definir** 
<br> Nombre: Por Definir
<br> Apellido: Por Definir
<br> Correo: pordefinir@example.com
<br> Autorizado por: INTERNAL
<br> Contraseña: redhat
<br> Verificar: redhat
<br> Habilitar al usuario como Administrador de Satellite.

<br>**Crear una grupo de usuarios con los siguiente datos:**
<br>Nombre: **Por Definir**
<br> Asociar el usuario appsuser al grupo creado anteriormente
<br> Marcar al grupo como administrador
<br> 

<br>**Crear un rol con los siguiente datos:**
<br> Nombre: **Por Definir**
<br> Ubicacion y Organizacion: Santiago, Redhat
<br> Aplicar el filtro de access_dashboard
<br> Asociar el rol al usuario creado anteriormente
<br>

### 2. Crear un usuario, grupo y rol utilizando la CLI hammer.
<br>**Crear una usuario con los siguiente datos:**
<br> Login: **Por Definir** 
<br> Nombre: Por Definir
<br> Apellido: Por Definir
<br> Correo: pordefinir@example.com
<br> Autorizado por: INTERNAL
<br> Contraseña: redhat
<br> Verificar: redhat
<br> Habilitar al usuario como Administrador de Satellite.

<br>**Crear una grupo de usuarios con los siguiente datos:**
<br>Nombre: **Por Definir**
<br> Asociar el usuario dbasuser al grupo creado anteriormente
<br> Marcar al grupo como administrador
<br> 

<br>**Crear un rol con los siguiente datos:**
<br> Nombre: **Por Definir**
<br> Ubicacion y Organizacion: Santiago, Redhat
<br> Aplicar el filtro de access_dashboard
<br> Asociar el rol al usuario creado anteriormente
<br>