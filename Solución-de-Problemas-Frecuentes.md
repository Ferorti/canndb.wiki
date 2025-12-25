# 🔍 Solución de Problemas Frecuentes

Esta sección recopila los incidentes más habituales reportados durante el despliegue de GENis y sus respectivas soluciones técnicas basadas en el manual oficial.

## ⏱️ Error de Acceso: El token TOTP no es válido
Es el problema más frecuente al intentar ingresar al sistema por primera vez.
* **Causa:** Desincronización horaria entre el servidor y el dispositivo móvil del usuario.
* **Solución:** Verifique que el servicio **NTP** esté correctamente configurado y sincronizado con servidores locales. Los tokens de doble factor (Google Authenticator/FreeOTP) requieren que ambos dispositivos tengan la misma hora exacta.

## 🌐 Falla en la Configuración de Red durante la Instalación
* **Causa:** El instalador de Debian intenta realizar una autoconfiguración mediante DHCP. Si el entorno del laboratorio no posee este servicio, la configuración fallará.
* **Solución:** Realice la configuración manual de la IP estática, máscara y gateway cuando el instalador lo solicite, o modifique los parámetros en `/etc/network/interfaces` una vez finalizada la instalación base.

## 👤 Errores al Configurar LDAP (slapd)
* **Causa:** Al intentar reconfigurar el servicio mediante `dpkg-reconfigure slapd`, la presencia de archivos previos en `/var/lib/ldap` puede generar conflictos.
* **Solución:** Al ser consultado por el asistente, elija la opción para "mover las bases de datos anteriores" para que los scripts de mantenimiento limpien el directorio antes de crear la nueva base para GENis.

## 🛡️ Pérdida de Reglas de Firewall tras Reiniciar
* **Causa:** Las reglas de IPTABLES configuradas manualmente residen en la memoria y se pierden al apagar el servidor.
* **Solución:** Asegúrese de instalar el paquete `iptables-persistent` y guardar explícitamente las reglas mediante el comando `sudo iptables-save > /etc/iptables/rules.v4`.

## 🔑 El Servidor no Arranca (Cifrado de Disco)
* **Causa:** Se ha olvidado la frase de paso (*passphrase*) configurada durante el particionamiento.
* **Solución:** No existe recuperación para esta clave. Es mandatorio recordar los más de 20 caracteres definidos, ya que el sistema la solicitará en cada inicio para desbloquear los volúmenes encriptados.

## 🏗️ Falla de Inicio en Arreglos RAID
* **Causa:** El gestor de arranque GRUB se instaló solo en uno de los discos del arreglo.
* **Solución:** Para garantizar la redundancia, el GRUB debe instalarse en cada uno de los discos físicos que forman parte del arreglo (ej. `/dev/sda` y `/dev/sdb`). Esto permite iniciar el sistema incluso si uno de los discos falla físicamente.