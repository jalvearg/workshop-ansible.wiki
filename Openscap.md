<h1>OpenSCAP</h1>
<p align="left"><img src="https://www.linuxadictos.com/wp-content/uploads/opencap-1024x576.jpg.webp"></p>

**¿Que es OpenSCAP?**

Una colección de herramientas de código abierto para implementar y cumplir el estándar SCAP (Security Content Automation Protocol) certificado por NIST (Instituto Nacional de Estándares y Tecnología)

**OpenSCAP/Satellite**


Satellite facilita el uso de OpenSCAP permitiéndole desplegar el agente de OpenSCAP en los hosts, gestionar las políticas de OpenSCAP de forma centralizada y ver los informes de OpenSCAP desde la interfaz web de Satellite. 


**Habilitación de OpenSCAP en satellite** 

Satellite utiliza la funcionalidad de ejecución remota para ejecutar roles de Ansible en hosts remotos. 
Así que en primer lugar tendremos que asegurarnos de que la ejecución remota está funcionando en nuestros hosts desde el propio satélite. 

Para que este disponible la ejecución remota es necesario que el host las claves SSH para hosts de destino o registrados
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/d6ef577ad066abb6f065c1ec9897a9de82662cc3/images/Captura%20de%20pantalla%20de%202022-04-28%2015-58-32.png"></p>

**Prueba de ejecución remota**
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/97854302d1c641224759a33970b2c5534381ac71/images/Captura%20de%20pantalla%20de%202022-04-28%2017-15-23.png"></p>


**Habilitar SCAP Content**
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/324c90b0e2362bcfe733c903673e438c0f9c489b/images/Captura%20de%20pantalla%20de%202022-04-28%2016-02-21.png"></p>


**Hosts**  **SCAP Content**
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/324c90b0e2362bcfe733c903673e438c0f9c489b/images/Captura%20de%20pantalla%20de%202022-04-28%2017-42-06.png"></p>

**Importar Foreman SCAP Client Ansible Role y Variables** 

 El rol Ansible Foreman SCAP Client es el que desplegará y configurará el cliente OpenSCAP en nuestro Satellite. Este rol Ansible está incluido en Satellite 6.6, sin embargo, no se importa por defecto ya que no todos los clientes lo utilizarán. 
Para importar este rol de Ansible, desde la interfaz web de Satellite, seleccione el elemento de menú Configure, y luego Roles. Haga clic en el botón Import from <Satellite or capsule hostname> como se muestra en la imagen:


<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/933b27686a233ce54a8b682c8d7bb43ec9ad9c16/images/Captura%20de%20pantalla%20de%202022-04-28%2018-05-20.png"></p>

<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/933b27686a233ce54a8b682c8d7bb43ec9ad9c16/images/Captura%20de%20pantalla%20de%202022-04-28%2016-03-49.png"></p>


**Reportes**
<p align="left"><img src="https://github.com/jalvearg/workshop-wiki/blob/2e2295ec5bc5f6c4ce57c1ce6dd74987ffaa6bac/images/Captura%20de%20pantalla%20de%202022-04-28%2018-20-59.png"></p>
