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

