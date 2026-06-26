# Aulas Ubuntu 24.04 - SMR/DAM

Proyecto Ansible para preparar equipos Ubuntu 24.04 de aula antes de capturar la imagen con FOG Project.

Esta versión está pensada para trabajar **en remoto**:

```text
Equipo de control   -> tu portátil/PC técnico, donde instalas Ansible y ejecutas el playbook
Equipo gestionado   -> el Ubuntu limpio del aula, donde NO hace falta instalar Ansible
```

## Estructura

```text
aulas-ubuntu/
├── inventory.ini
├── inventory-local.ini
├── requirements.yml
├── smr-ubuntu-24.04.yml
├── dam-ubuntu-24.04.yml
└── vars/
    ├── vault-smr.yml
    └── vault-dam.yml
```

## Decisiones incluidas

- Playbooks separados para SMR y DAM.
- Usuario `admon` creado durante la instalación de Ubuntu.
- El playbook no crea `admon` y no cambia su contraseña.
- `admon` queda en los grupos `sudo`, `docker`, `vboxusers` y `wireshark`.
- Usuarios normales por aula:
  - SMR: `distancia`, `smr`, `examen`.
  - DAM: `distancia`, `dam`, `examen`.
- Los usuarios normales no tienen `sudo`.
- Todos los usuarios pueden iniciar sesión en GNOME.
- Todos los usuarios se añaden a `wireshark` si el grupo existe.
- No se configura hostname, autologin, firewall, energía, dock ni fondo de pantalla.
- Se mantiene Firefox y se añade Google Chrome.
- Packet Tracer queda pendiente fuera del playbook.
- El flujo principal es remoto por SSH; `inventory-local.ini` queda solo como alternativa.

## 1. Preparar el equipo gestionado, Ubuntu limpio

En el PC limpio del aula instala Ubuntu 24.04 y crea el usuario:

```text
admon
```

Ese usuario debe tener permisos de administrador mediante `sudo`.

El PC gestionado no necesita Ansible. Solo necesita:

```text
openssh-server
python3
red funcionando
usuario admon con sudo
```

Ubuntu normalmente ya trae `python3`. Si durante la instalación de Ubuntu marcaste la opción de instalar servidor SSH, no tendrás que hacer nada más.

Si no instalaste SSH durante la instalación, entra una vez en el PC limpio y ejecuta:

```bash
sudo apt update
sudo apt install -y openssh-server python3
sudo systemctl enable --now ssh
```

Comprueba la IP del equipo gestionado:

```bash
ip a
```

## 2. Preparar el equipo de control

En tu portátil o PC técnico instala Ansible y herramientas necesarias:

```bash
sudo apt update
sudo apt install -y ansible sshpass python3-passlib
```

`sshpass` solo es necesario si vas a conectarte por contraseña. Si usas clave SSH, puedes omitirlo.

Instala la colección necesaria para módulos como `community.general.snap`, `community.general.timezone` y `community.general.locale_gen`:

```bash
ansible-galaxy collection install -r requirements.yml
```

## 3. Configurar el inventario remoto

Edita `inventory.ini` y cambia la IP:

```ini
[aula]
pc-maestro ansible_host=192.168.1.50 ansible_user=admon ansible_python_interpreter=/usr/bin/python3
```

Por ejemplo, si el Ubuntu limpio tiene la IP `192.168.10.25`, deja:

```ini
[aula]
pc-maestro ansible_host=192.168.10.25 ansible_user=admon ansible_python_interpreter=/usr/bin/python3
```

Puedes probar conexión con:

```bash
ansible -i inventory.ini aula -m ping --ask-pass
```

Si usas clave SSH:

```bash
ansible -i inventory.ini aula -m ping
```

## 4. Configurar contraseñas con Ansible Vault

Los archivos `vars/vault-smr.yml` y `vars/vault-dam.yml` están como plantilla en texto claro.

Edita los valores `CAMBIAR_...` y después cifra el archivo correspondiente:

```bash
ansible-vault encrypt vars/vault-smr.yml
ansible-vault encrypt vars/vault-dam.yml
```

Para editar un Vault ya cifrado:

```bash
ansible-vault edit vars/vault-smr.yml
ansible-vault edit vars/vault-dam.yml
```

No se guarda contraseña de `admon` porque se define manualmente durante la instalación de Ubuntu y el playbook no debe modificarla.

## 5. Ejecutar playbook SMR en remoto

Si conectas por contraseña SSH:

```bash
ansible-playbook -i inventory.ini smr-ubuntu-24.04.yml --ask-pass --ask-become-pass --ask-vault-pass
```

Si conectas con clave SSH:

```bash
ansible-playbook -i inventory.ini smr-ubuntu-24.04.yml --ask-become-pass --ask-vault-pass
```

## 6. Ejecutar playbook DAM en remoto

**NOTA**: Se ha creado un arhivo llamado `dam-ubuntu-24.04-dam-extra.yml`, que completa a `dam-ubuntu-24.04.yml`, por lo que es posible que en el futuro haya que borrar `dam-ubuntu-24.04.yml`. Se deja de momento por si falla el archivo `*-extra.yml`

Si conectas por contraseña SSH:

```bash
ansible-playbook -i inventory.ini dam-ubuntu-24.04.yml --ask-pass --ask-become-pass --ask-vault-pass
```

Si conectas con clave SSH:

```bash
ansible-playbook -i inventory.ini dam-ubuntu-24.04.yml --ask-become-pass --ask-vault-pass
```

## 7. Uso local alternativo

Aunque esta versión está pensada para remoto, puedes ejecutarla localmente usando `inventory-local.ini`.

SMR local:

```bash
ansible-playbook -i inventory-local.ini smr-ubuntu-24.04.yml --ask-become-pass --ask-vault-pass
```

DAM local:

```bash
ansible-playbook -i inventory-local.ini dam-ubuntu-24.04.yml --ask-become-pass --ask-vault-pass
```

En ese caso sí tendrías que instalar Ansible en el propio Ubuntu limpio, porque el equipo sería a la vez control y gestionado.

## 8. Preparar para FOG

Por defecto, el playbook no prepara la máquina para captura FOG:

```yaml
preparar_para_fog: false
```

Cuando todo esté probado, ejecuta el playbook con `preparar_para_fog=true`.

Ejemplo para SMR:

```bash
ansible-playbook -i inventory.ini smr-ubuntu-24.04.yml --ask-pass --ask-become-pass --ask-vault-pass -e preparar_para_fog=true
```

Ejemplo para DAM:

```bash
ansible-playbook -i inventory.ini dam-ubuntu-24.04.yml --ask-pass --ask-become-pass --ask-vault-pass -e preparar_para_fog=true
```

Esto hará limpieza final, vaciará `machine-id`, eliminará claves SSH del host y apagará el equipo.

**Importante:** no vuelvas a arrancar el equipo antes de capturar la imagen con FOG, porque Ubuntu podría regenerar identificadores y claves.

## Qué hace el playbook

A grandes rasgos:

1. Comprueba que el sistema remoto es Ubuntu 24.04.x.
2. Activa `universe` y `multiverse`.
3. Actualiza el sistema.
4. Configura idioma español, teclado español y zona horaria `Europe/Madrid`.
5. Instala paquetes críticos por APT.
6. Instala herramientas de seguridad opcionales, omitiendo las que no estén disponibles.
7. Instala Veyon desde APT si está disponible.
8. Desactiva Wayland si Veyon se instala correctamente.
9. Instala Docker desde el repositorio oficial.
10. Instala Google Chrome desde el `.deb` oficial estable.
11. Instala VS Code, Eclipse y MySQL Workbench por Snap, continuando si alguno falla.
12. Intenta instalar GanttProject desde la última release estable de GitHub, continuando si falla.
13. Ajusta grupos de `admon`.
14. Crea usuarios normales con contraseñas desde Vault.
15. Configura Wireshark para capturas sin root.
16. Instala extensiones de VS Code para todos los usuarios.
17. Configura el atajo de Flameshot.
18. Activa SSH.
19. Limpia paquetes sobrantes.
20. Si `preparar_para_fog=true`, limpia identificadores y apaga para capturar con FOG.

## Notas importantes

### Veyon

El playbook intenta instalar `veyon` desde APT. Si no está disponible o falla, lo omite y continúa. También desactiva Wayland y activa `veyon.service` solo si Veyon se instala correctamente.

### GanttProject

El playbook intenta detectar la última release estable desde GitHub y descargar el `.deb`. Si no consigue detectarlo, descargarlo o instalarlo, lo omite y continúa.

### Snaps

Estos programas se instalan por Snap, pero si alguno falla el playbook continúa:

- `code --classic`
- `eclipse --classic`
- `mysql-workbench-community`

Las extensiones de VS Code se instalan para todos los usuarios si `/snap/bin/code` existe.

### Docker

Docker se instala desde el repositorio oficial usando `/etc/apt/keyrings`. Se instala Docker Engine y Docker Compose v2. No se instala Buildx porque así se decidió.

Solo `admon` se añade al grupo `docker`.

### VirtualBox

VirtualBox se instala desde los repositorios de Ubuntu. Solo `admon` se añade a `vboxusers`. No se instala `virtualbox-ext-pack`.

### Wireshark

Se preconfigura para permitir capturas sin root. Si el grupo `wireshark` existe, se añaden todos los usuarios.

### Flameshot

Se instala Flameshot y se configura el atajo `Alt + Super + F` para todos los usuarios.

## Solución de problemas rápida

### El ping de Ansible falla

Prueba primero SSH normal desde el equipo de control:

```bash
ssh admon@192.168.1.50
```

Si no conecta, revisa IP, red, firewall y que `openssh-server` esté instalado y activo en el Ubuntu limpio.

### Falla por sudo

Comprueba en el Ubuntu limpio:

```bash
groups admon
```

Debe aparecer `sudo`.

### Falla por Vault

Si el error menciona Vault, probablemente falta `--ask-vault-pass` o estás usando el archivo Vault incorrecto.

### Tarda mucho

Es normal la primera vez. Las partes más lentas suelen ser:

- actualización completa del sistema,
- LibreOffice,
- Java,
- VirtualBox,
- Docker,
- Snap,
- MySQL Server,
- herramientas de seguridad.

## 9. Formatear y montar automáticamente el segundo disco

Además de los playbooks de preparación de SMR y DAM, existe un playbook específico para preparar el segundo disco duro de los equipos:

```text
montar-disco-datos.yml
```

Este playbook está pensado para ejecutarse **después de desplegar la imagen con FOG**, no antes de capturarla.

La razón es importante: si se monta el segundo disco en la imagen maestra antes de capturar, el archivo `/etc/fstab` podría quedar con el UUID del disco del equipo maestro. Al desplegar la imagen en otros equipos, ese UUID no tendría por qué coincidir.

### Qué hace este playbook

El playbook:

1. Detecta en qué disco está instalado el sistema operativo.
2. Busca un segundo disco físico que no sea el disco del sistema.
3. Filtra ese disco por tamaño esperado.
4. Falla si encuentra 0 discos candidatos o más de 1.
5. Borra el disco candidato.
6. Crea una tabla de particiones GPT.
7. Crea una partición ocupando todo el disco.
8. Formatea la partición en `ext4`.
9. La monta en `/datos`.
10. Añade el montaje a `/etc/fstab` usando el UUID de la partición.

Por seguridad, el playbook no formatea nada salvo que se confirme explícitamente con:

```bash
-e formatear_disco_datos=true
```

### Variables principales

Dentro del playbook se pueden ajustar estas variables:

```yaml
data_mount_point: /datos
data_fs_label: DATOS
data_fstype: ext4
data_mount_mode: "0777"
data_disk_min_gb: 900
data_disk_max_gb: 1100
formatear_disco_datos: false
```

El rango `data_disk_min_gb` y `data_disk_max_gb` debe adaptarse al tamaño del disco que se quiere usar como disco de datos.

Ejemplos:

```yaml
# Discos de 1 TB
data_disk_min_gb: 900
data_disk_max_gb: 1100

# Discos de 500 GB
data_disk_min_gb: 450
data_disk_max_gb: 550

# Discos de 240/256 GB
data_disk_min_gb: 220
data_disk_max_gb: 280
```

### Ejecución recomendada en un solo equipo

Primero se debe probar en un único equipo:

```bash
ansible-playbook -i inventory.ini montar-disco-datos.yml \
  --ask-pass \
  --ask-become-pass \
  --limit dam-pc01 \
  -e formatear_disco_datos=true
```

Si se usa clave SSH:

```bash
ansible-playbook -i inventory.ini montar-disco-datos.yml \
  --ask-become-pass \
  --limit dam-pc01 \
  -e formatear_disco_datos=true
```

### Ejecución indicando otro tamaño de disco

Ejemplo para discos de 500 GB:

```bash
ansible-playbook -i inventory.ini montar-disco-datos.yml \
  --ask-pass \
  --ask-become-pass \
  --limit dam-pc01 \
  -e formatear_disco_datos=true \
  -e data_disk_min_gb=450 \
  -e data_disk_max_gb=550
```

### Ejecución en varios equipos

Después de probarlo correctamente en un equipo, se puede ejecutar sobre un grupo o sobre todo el inventario:

```bash
ansible-playbook -i inventory.ini montar-disco-datos.yml \
  --ask-pass \
  --ask-become-pass \
  -e formatear_disco_datos=true
```

### Comprobación posterior

En cada equipo se puede comprobar con:

```bash
lsblk -f
findmnt /datos
df -h /datos
cat /etc/fstab
```

Debe aparecer una partición montada en:

```text
/datos
```

y en `/etc/fstab` debe aparecer una línea similar a:

```text
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /datos ext4 defaults,nofail,x-systemd.device-timeout=10 0 0
```

### Advertencia importante

Este playbook es destructivo cuando se ejecuta con:

```bash
-e formatear_disco_datos=true
```

El disco de datos detectado se borra completamente.

Para reducir el riesgo, el playbook solo continúa si detecta exactamente un disco candidato que:

- no es el disco donde está instalado `/`;
- no es extraíble;
- está dentro del rango de tamaño configurado.

Si detecta más de un candidato, se detiene y no formatea nada.
