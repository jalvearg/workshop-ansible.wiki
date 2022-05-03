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
