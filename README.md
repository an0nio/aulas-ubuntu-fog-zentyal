# Implantación de aulas Ubuntu con Ansible, FOG Project y Zentyal DHCP/PXE

Este repositorio documenta la preparación de aulas Ubuntu para el centro, incluyendo:

- instalación reproducible de software con Ansible;
- captura y despliegue de imágenes con FOG Project;
- configuración PXE centralizada desde Zentyal;
- modificación persistente de plantillas de Zentyal mediante `/etc/zentyal/stubs`.

> La parte de instalación y configuración de equipos Ubuntu mediante Ansible está documentada en `ansible/README.md`.  
> Este README se centra en la arquitectura general, FOG Project y la integración PXE con Zentyal.



## 1. Estructura del repositorio

```text
.
├── README.md
├── ansible
│   ├── dam-ubuntu-24.04-extra.yml
│   ├── dam-ubuntu-24.04.yml
│   ├── inventory.ini
│   ├── inventory-local.ini
│   ├── README.md
│   ├── requirements.yml
│   ├── smr-ubuntu-24.04.yml
│   └── vars
│       ├── vault-dam.yml
│       └── vault-smr.yml
└── zentyal
    └── stubs
        └── dhcp
            ├── dhcpd.conf.mas
            ├── dhcpd.conf.mas.original
            ├── subnet.mas           
            └── subnet.mas.original
```


Se guardan en el repositorio solo como referencia y para poder comparar o revertir cambios. No deben copiarse a /etc/zentyal/stubs/dhcp/ salvo que se quiera restaurar el comportamiento original de Zentyal.

La carpeta `zentyal/stubs/dhcp/` contiene las plantillas modificadas que deben copiarse en el servidor Zentyal bajo:

```text
/etc/zentyal/stubs/dhcp/
```


Los archivos terminados en `.original` son copia de los archivos originales que estaban en Zentyal bajo:

```text
/usr/share/zentyal/stubs/dhcp/
```

No deben modificarse directamente las plantillas originales ubicadas en el archivo mencionado


## 2. Arquitectura final

La arquitectura final deja FOG Project en la red `192.168.4.0/24`, con IP fija:

```text
FOG Project: 192.168.4.100
```

El objetivo es que los clientes de distintas VLAN puedan arrancar por red contra ese servidor FOG central.

Ejemplo:

```text
Cliente VLAN 4    -> 192.168.4.100
Cliente VLAN 11   -> 192.168.4.100
Cliente VLAN 12   -> 192.168.4.100
Cliente VLAN 13   -> 192.168.4.100
Cliente VLAN 14   -> 192.168.4.100
```

Zentyal sigue siendo el servidor DHCP principal. FOG no reparte direcciones IP.



## 3. Ansible

Toda la preparación del sistema operativo de las aulas se realiza con Ansible.

Estructura actual:

```text
ansible
├── dam-ubuntu-24.04-extra.yml
├── dam-ubuntu-24.04.yml
├── inventory.ini
├── inventory-local.ini
├── README.md
├── requirements.yml
├── smr-ubuntu-24.04.yml
└── vars
    ├── vault-dam.yml
    └── vault-smr.yml
```

Para instrucciones detalladas de Ansible, consultar:

```text
ansible/README.md
```

Ahí se explica:

- cómo preparar el inventario;
- cómo usar Ansible Vault;
- cómo ejecutar los playbooks de SMR y DAM;
- cómo preparar la imagen antes de capturarla con FOG;
- qué hace cada playbook.



## 4. FOG Project

FOG Project se usa para:

- registrar equipos;
- capturar imágenes;
- desplegar imágenes;
- servir el entorno de arranque PXE;
- servir imágenes mediante NFS/FTP/HTTP.

La IP definitiva del servidor FOG es:

```text
192.168.4.100
```

### 4.1. Cambio de IP de FOG

Durante la instalación se trabajó inicialmente con otras IPs. Finalmente se dejó FOG en `192.168.4.100`.

Los puntos que deben apuntar a la IP definitiva son:

```text
/tftpboot/default.ipxe
/opt/fog/.fogsettings
FOG Configuration -> FOG Settings
Storage Management -> DefaultMember
Base de datos FOG -> tabla nfsGroupMembers
```

Comprobación recomendada:

```bash
sudo grep -R "192.168.1.176\|192.168.4.176" \
  /tftpboot \
  /etc/dnsmasq.d \
  /opt/fog/.fogsettings \
  /etc/exports \
  /etc/apache2 \
  /var/www/html/fog \
  2>/dev/null
```

La búsqueda no debe devolver referencias activas a IPs antiguas.

### 4.2. Storage Node de FOG (base de datos de FOG)

El Storage Node debe estar configurado con:

```text
ngmHostname: 192.168.4.100
ngmInterface: ens19
ngmRootPath: /images
ngmFTPPath: /images/
```

Consulta en base de datos:

```bash
sudo mysql -D fog -e "SELECT ngmID, ngmMemberName, ngmHostname, ngmInterface, ngmRootPath, ngmFTPPath FROM nfsGroupMembers\G"
```

Corrección, si fuera necesario:

```bash
sudo mysqldump fog > ~/fog-db-backup-$(date +%F-%H%M).sql

sudo mysql -D fog -e "
UPDATE nfsGroupMembers
SET ngmHostname = '192.168.4.100',
    ngmInterface = 'ens19'
WHERE ngmID = 1;
"
```


### 4.3. Servicios principales

Reinicio de servicios tras cambios relevantes:

```bash
sudo systemctl restart apache2
sudo systemctl restart nfs-kernel-server
sudo systemctl restart tftpd-hpa
sudo systemctl restart vsftpd
```

Servicios propios de FOG:

```bash
sudo systemctl restart FOGImageReplicator
sudo systemctl restart FOGMulticastManager
sudo systemctl restart FOGScheduler
sudo systemctl restart FOGSnapinReplicator
sudo systemctl restart FOGPingHosts
sudo systemctl restart FOGSnapinHash
sudo systemctl restart FOGImageSize
```

### 4.4. Comprobaciones de FOG

Desde una máquina con acceso a la red del FOG:

```bash
ping 192.168.4.100
curl -I http://192.168.4.100/fog/management/
tftp 192.168.4.100 -c get ipxe.efi
showmount -e 192.168.4.100
```

En el servidor FOG:

```bash
sudo systemctl status apache2 --no-pager
sudo systemctl status tftpd-hpa --no-pager
sudo systemctl status nfs-kernel-server --no-pager
sudo systemctl status vsftpd --no-pager
```



## 5. dnsmasq

Durante las pruebas se usó `dnsmasq` en FOG como ProxyDHCP.

Configuración funcional de pruebas:

```ini
interface=ens19
bind-interfaces

dhcp-range=192.168.4.0,proxy,255.255.255.0

dhcp-option=66,192.168.4.100

dhcp-match=set:bios,option:client-arch,0
dhcp-match=set:efi32,option:client-arch,6
dhcp-match=set:efi64,option:client-arch,7
dhcp-match=set:efi64,option:client-arch,9

dhcp-boot=tag:bios,undionly.kpxe,,192.168.4.100
dhcp-boot=tag:efi32,ipxe.efi,,192.168.4.100
dhcp-boot=tag:efi64,ipxe.efi,,192.168.4.100

pxe-service=tag:bios,X86PC,"Boot BIOS FOG",undionly.kpxe
pxe-service=tag:efi32,BC_EFI,"Boot UEFI 32 FOG",ipxe.efi
pxe-service=tag:efi64,X86-64_EFI,"Boot UEFI 64 FOG",ipxe.efi
```

En la configuración final, `dnsmasq` debe quedar desactivado, porque las opciones PXE las entrega Zentyal.

```bash
sudo systemctl disable --now dnsmasq
```

Comprobación:

```bash
sudo ss -lunp | grep -E ':67|:4011'
```

No debería aparecer `dnsmasq`.



## 6. Zentyal DHCP/PXE

Zentyal no permitía configurar directamente las opciones PXE 66 y 67 desde la interfaz web. Para resolverlo se modificaron stubs de DHCP.

### 6.1. Qué son los stubs de Zentyal

Zentyal genera sus archivos de configuración a partir de plantillas.

No debe editarse directamente:

```text
/etc/dhcp/dhcpd.conf
```

porque Zentyal lo regenera.

Tampoco conviene modificar directamente:

```text
/usr/share/zentyal/stubs/dhcp/
```

porque son archivos del paquete de Zentyal y una actualización podría sobrescribirlos.

La ubicación correcta para personalizaciones persistentes es:

```text
/etc/zentyal/stubs/dhcp/
```

En este caso se añadieron:

```text
/etc/zentyal/stubs/dhcp/dhcpd.conf.mas
/etc/zentyal/stubs/dhcp/subnet.mas
```

Si estos archivos se eliminan y se reinicia/regenera el módulo DHCP, Zentyal volverá a usar sus plantillas originales de `/usr/share/zentyal/stubs/dhcp/`.

### 6.2. Finalidad de `dhcpd.conf.mas`

Este archivo genera la parte global de `/etc/dhcp/dhcpd.conf`.

Se usa para definir:

- servidor DHCP autoritativo;
- opciones generales;
- detección de arquitectura PXE;
- fichero de arranque según BIOS/UEFI;
- opción 66 equivalente mediante `option tftp-server-name`.

Configuración añadida:

```conf
option client-arch code 93 = unsigned integer 16;

allow booting;
allow bootp;

option tftp-server-name "192.168.4.100";

if option client-arch = 00:00 {
    filename "undionly.kpxe";
} elsif option client-arch = 00:06 {
    filename "ipxe.efi";
} elsif option client-arch = 00:07 {
    filename "ipxe.efi";
} elsif option client-arch = 00:09 {
    filename "ipxe.efi";
} else {
    filename "ipxe.efi";
}
```

### 6.3. Finalidad de `subnet.mas`

Este archivo genera los bloques de subred, `pool` y reservas DHCP.

Zentyal estaba generando valores como:

```conf
next-server 192.168.11.254;
next-server 192.168.4.254;
next-server 192.168.12.254;
```

Eso hacía que cada VLAN intentara arrancar desde su gateway en vez de desde FOG.

Se modificó `subnet.mas` para forzar:

```conf
next-server 192.168.4.100;
option tftp-server-name "192.168.4.100";
```

Así todas las VLAN reciben como servidor PXE/TFTP:

```text
192.168.4.100
```

### 6.4. Aplicar los stubs en Zentyal

Copiar archivos:

```bash
sudo mkdir -p /etc/zentyal/stubs/dhcp

sudo cp zentyal/stubs/dhcp/dhcpd.conf.mas /etc/zentyal/stubs/dhcp/dhcpd.conf.mas
sudo cp zentyal/stubs/dhcp/subnet.mas /etc/zentyal/stubs/dhcp/subnet.mas

sudo chown root:root /etc/zentyal/stubs/dhcp/dhcpd.conf.mas /etc/zentyal/stubs/dhcp/subnet.mas
sudo chmod 0644 /etc/zentyal/stubs/dhcp/dhcpd.conf.mas /etc/zentyal/stubs/dhcp/subnet.mas
```

Reiniciar módulo DHCP:

```bash
sudo zs dhcp restart
```

Validar sintaxis:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

Comprobar que el DHCP generado contiene los valores correctos:

```bash
sudo grep -nE "next-server|filename|client-arch|tftp-server-name|192\.168\.4\.100" /etc/dhcp/dhcpd.conf
```

Todos los `next-server` deben apuntar a:

```conf
next-server 192.168.4.100;
```

No deberían aparecer valores como:

```conf
next-server 192.168.11.254;
next-server 192.168.4.254;
next-server 192.168.12.254;
```



## 7. Reglas de cortafuegos entre VLANs

Para que clientes de otras VLAN arranquen y trabajen con FOG en `192.168.4.100`, el cortafuegos debe permitir tráfico desde esas VLAN hacia el servidor FOG.

Mínimo para arranque PXE:

```text
UDP 69   TFTP
TCP 80   HTTP FOG/iPXE
TCP 443  HTTPS, si se usa
```

Para captura y despliegue de imágenes:

```text
TCP/UDP 111   rpcbind
TCP/UDP 2049  NFS
TCP 21        FTP
```

También puede ser necesario permitir tráfico relacionado/establecido de vuelta.

Pruebas desde una máquina de cualquier VLAN:

```bash
ping 192.168.4.100
curl -I http://192.168.4.100/fog/management/
tftp 192.168.4.100 -c get ipxe.efi
showmount -e 192.168.4.100
nc -vz 192.168.4.100 80
nc -vz 192.168.4.100 2049
```





## 8. Procedimiento de recuperación

Si Zentyal deja de generar DHCP correctamente:

1. Retirar los stubs personalizados:

```bash
sudo mkdir -p /root/zentyal-stubs-disabled-$(date +%F-%H%M)

sudo mv /etc/zentyal/stubs/dhcp/dhcpd.conf.mas /root/zentyal-stubs-disabled-$(date +%F-%H%M)/ 2>/dev/null || true
sudo mv /etc/zentyal/stubs/dhcp/subnet.mas /root/zentyal-stubs-disabled-$(date +%F-%H%M)/ 2>/dev/null || true
```

2. Reiniciar DHCP:

```bash
sudo zs dhcp restart
```

3. Validar configuración:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

Zentyal volverá a usar las plantillas originales de:

```text
/usr/share/zentyal/stubs/dhcp/
```



## 9. Resumen final

Estado final deseado:

```text
Ansible:
  documentación en ansible/README.md

FOG:
  IP definitiva: 192.168.4.100
  Storage Node: 192.168.4.100
  Interfaz: ens19
  Imágenes: /images
  dnsmasq: desactivado

Zentyal:
  DHCP principal de las VLANs
  PXE entregado mediante stubs personalizados
  next-server: 192.168.4.100
  UEFI: ipxe.efi
  BIOS: undionly.kpxe

Firewall:
  permitir desde VLANs necesarias hacia 192.168.4.100
  TFTP, HTTP, NFS, FTP y servicios relacionados
```
