# 🛠️ Guía de Instalación de GENis

Esta guía resume los pasos necesarios para realizar la instalación del sistema GENis siguiendo los lineamientos del manual oficial.



## 1. 📋 Requerimientos del Sistema
Antes de iniciar, asegúrese de contar con la infraestructura mínima:
* **Hardware:** Procesador Dual Core (2GHz), 3 GB de RAM (12 GB recomendados) y 250 GB de disco.
* **Software Base:** Debian GNU/Linux.
* **Acceso:** Dispositivo móvil con Google Authenticator o FreeOTP para el Doble Factor de Autenticación (2FA).
* **Red:** Dirección IP fija, máscara de red, Gateway y un nombre de host definido (ej. `genis-server`).

## 2. 🐧 Instalación del Sistema Operativo
La instalación se basa en una distribución **Debian**.
* **Modo:** Se recomienda la instalación gráfica (*Graphical install*).
* **Seguridad:** Es mandatorio realizar el **cifrado de disco** completo. Se debe establecer una frase de paso (passphrase) de alta seguridad que será requerida en cada inicio del sistema.

## 3. ⚙️ Configuración del Sistema Base
Una vez instalado el S.O., se preparan los servicios esenciales:
* **⏱️ Sincronización Horaria (NTP):** Configuración vital para que los tokens de seguridad (TOTP) funcionen correctamente.
* **👤 Directorio de Usuarios (LDAP):** Instalación de OpenLDAP y carga de la estructura base de GENis mediante archivos `.ldif`.
* **☕ Java Runtime:** Instalación de **JRE 8**, entorno necesario para ejecutar la aplicación.

## 4. 🗄️ Motores de Base de Datos
GENis utiliza una arquitectura híbrida de persistencia:
* **🐘 PostgreSQL:** Instalación del motor relacional (ver. 9.6+) para la gestión de perfiles y auditoría. Requiere la creación de usuarios y bases de datos específicas.
* **🍃 MongoDB:** Instalación del motor NoSQL para el almacenamiento de datos no estructurados y configuraciones dinámicas.

## 5. 🚀 Despliegue de la Aplicación
Fase final de instalación del software GENis:
* **Instalación del Binario:** Despliegue del paquete ejecutable en el servidor.
* **Configuración:** Ajuste de los archivos de propiedades para conectar la aplicación con LDAP, PostgreSQL y MongoDB.
* **Inicio del Servicio:** Ejecución inicial y validación de acceso al sistema.

## 6. 🛡️ Hardening y Seguridad
Medidas obligatorias para proteger la integridad de los datos forenses:
* **Acceso Remoto:** Restricción del acceso `root` vía SSH.
* **Firewall:** Configuración de reglas de **IPTABLES** para cerrar todos los puertos excepto los estrictamente necesarios (HTTP/HTTPS, SSH gestionado).
* **Contraseñas:** Aplicación de políticas de contraseñas fuertes para todos los usuarios del sistema operativo y las bases de datos.