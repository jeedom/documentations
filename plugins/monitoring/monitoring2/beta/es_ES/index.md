# Plugin de supervisión

El plugin permite supervisar sistemas y cuenta con varios motores: CLI (bash), SNMP, ping y URL

> **IMPORTANTE**
>
> Este complemento es bastante complejo, por lo que es necesario leer detenidamente la documentación y tener ciertos conocimientos. NO ES «PLUG AND PLAY»

# Configuración

Una vez descargado el complemento, solo tendrás que activarlo.

# Equipos

Se puede acceder a la configuración de los dispositivos de monitorización desde el menú «Plugins» y, a continuación, «Monitorización».

- Nombre del equipo
- Objeto principal
- Categoría
- Activar
- Visible
- Frecuencia de actualización: en formato cron (p. ej., \*/15 \* \* \* \*)
- Motor: motor que hay que activar para el equipo en cuestión.
- Configuración de Bash/Shell
		- Modo: local o remoto (si es local, no hay que rellenar nada más)
		- IP
		- Nombre de usuario
		- Contraseña
- Parámetros SNMP
		- IP
		- Protocolo
		- Nombre de usuario
		- Contraseña
		- Modo de autenticación
		- Seguridad
		- Protocolo Priv
		- Contraseña privada
- Parámetros de ping
		- IP

# Motor

SNMP
----

El motor SNMP permite conectarse a dispositivos mediante SNMP y recuperar valores. A continuación se muestran algunos ejemplos de OID SNMP.

### OID generales

#### Cargar

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.10.1.3.1 | Tiempo de carga: 1 minuto |
| .1.3.6.1.4.1.2021.10.1.3.2 | Carga de 5 minutos |
| .1.3.6.1.4.1.2021.10.1.3.3 | Carga de 15 minutos |

#### CPU

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.11.9.0 | Porcentaje del tiempo de CPU del usuario |
| .1.3.6.1.4.1.2021.11.50.0 | Tiempo de CPU bruto del usuario |
| .1.3.6.1.4.1.2021.11.10.0 | Porcentajes del tiempo de CPU del sistema |
| .1.3.6.1.4.1.2021.11.52.0 | Tiempo de CPU del sistema sin procesar |
| .1.3.6.1.4.1.2021.11.11.0 | Porcentajes de tiempo de inactividad de la CPU |
| .1.3.6.1.4.1.2021.11.53.0 | Tiempo de inactividad bruto de la CPU |
| .1.3.6.1.4.1.2021.11.51.0 | Tiempo de CPU «nice» sin procesar |

#### Estadísticas de memoria

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.4.3.0 | Tamaño total de la memoria virtual |
| .1.3.6.1.4.1.2021.4.4.0 | Espacio de intercambio disponible |
| .1.3.6.1.4.1.2021.4.5.0 | Memoria RAM total del equipo |
| .1.3.6.1.4.1.2021.4.6.0 | RAM libre total |
| .1.3.6.1.4.1.2021.4.11.0 | RAM total utilizada |
| .1.3.6.1.4.1.2021.4.13.0 | RAM total compartida |
| .1.3.6.1.4.1.2021.4.14.0 | RAM total en búfer |
| .1.3.6.1.4.1.2021.4.15.0 | Memoria caché total |

#### Disco

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.9.1.2.X | Ruta en la que está montado el disco |
| .1.3.6.1.4.1.2021.9.1.3.X | Ruta del dispositivo para la partición |
| .1.3.6.1.4.1.2021.9.1.6.X | Tamaño total del disco/partición (kB) |
| .1.3.6.1.4.1.2021.9.1.7.X | Espacio disponible en el disco |
| .1.3.6.1.4.1.2021.9.1.8.X | Espacio utilizado en el disco |
| .1.3.6.1.4.1.2021.9.1.9.X | Porcentaje de espacio utilizado en el disco     |
| .1.3.6.1.4.1.2021.9.1.10.X | Porcentaje de inodos utilizados en el disco    |

#### Sistema

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.1.3.0 | Tiempo de actividad del sistema |

### OID de VMware

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.25.2.3.1.6.6 | Uso de memoria |
| .1.3.6.1.4.1.6876.1.2.0 | Versión de VMware |

### OID de Synology

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.1.5.1.0 | Modelo |
| .1.3.6.1.4.1.6574.1.5.3.0 | Versión DSM |
| .1.3.6.1.4.1.6574.1.1.0 | Estado del sistema |
| .1.3.6.1.4.1.6574.3.1.1.2.0 | Muestra el estado del RAID |
| .1.3.6.1.4.1.6574.1.4.2.0 | Ventilador de la CPU |
| .1.3.6.1.4.1.6574.1.4.1.0 | Ventilador del sistema |
| .1.3.6.1.4.1.2021.11.9.0 | Carga de la CPU |
| .1.3.6.1.4.1.6574.1.2.0 | Temperatura del sistema |
| .1.3.6.1.4.1.6574.2.1.1.5.X | Estado del disco X (empieza por 0)    |
| .1.3.6.1.4.1.6574.2.1.1.6.X | Temperatura del disco X (empieza en 0) |
| .1.3.6.1.4.1.6574.3.1.1.2.X | Estado del RAID X (empieza por 0) |
| .1.3.6.1.4.1.6574.6.1.1.3.1 | Número de usuario conectado a CIFS |
| .1.3.6.1.4.1.6574.6.1.1.3.2 | Número de usuario conectado a AFP |
| .1.3.6.1.4.1.6574.6.1.1.3.3 | Número de usuario conectado a NFS |
| .1.3.6.1.4.1.6574.6.1.1.3.4 | Número de usuario conectado por FTP |
| .1.3.6.1.4.1.6574.6.1.1.3.5 | Número de usuario conectado por SFTP |
| .1.3.6.1.4.1.6574.6.1.1.3.6 | Número de usuario conectado mediante HTTP/HTTPS |
| .1.3.6.1.4.1.6574.6.1.1.3.7 | Número de usuario conectado a TELNET |
| .1.3.6.1.4.1.6574.6.1.1.3.8 | Número de usuario conectado por SSH |
| .1.3.6.1.4.1.6574.6.1.1.3.9 | Número de usuario conectado en OTHER |

### OID de los SAI de Synology

| OID | Datos |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.4.1.1.0 | Modelo |
| .1.3.6.1.4.1.6574.4.2.1.0 | Estado |
| .1.3.6.1.4.1.6574.4.2.12.1.0 | Carga |
| .1.3.6.1.4.1.6574.4.3.1.1.0 | Estado de la batería |
| .1.3.6.1.4.1.6574.4.3.6.1.0 | Autonomía |

### OID calculados por el complemento

| OID | Datos |
|--------------------------------------|--------------------------------------|
| sysuptime | Tiempo de actividad del sistema formateado |
| memoryused | Uso real de la memoria |
| cpuused | Uso medio de la CPU en VMware |
| vmwarerunvm | Número de máquinas virtuales iniciadas en VMware     |
| diskused::X | Porcentaje de uso del disco X |
| networkin::X | Velocidad media de salida de la interfaz X |
| networkout::X | Velocidad media de entrada de la interfaz X |
| runprocess::X | Indica el número de procesos X que se están ejecutando |

Ping
----

Para el ping hay dos comandos posibles:

| Control | Datos |
|--------------------------------------|--------------------------------------|
| ping | Resultado del ping |
| latencia | prueba de latencia |

CLI
---

Aquí puedes utilizar cualquier comando de Bash o los comandos predefinidos por el complemento:

| Control | Datos |
|--------------------------------------|--------------------------------------|
| cpufreq | Frecuencia de la CPU |
| cputemp | Temperatura de la CPU |
| cpuusage | Uso de la CPU en % |
| memuse | % de memoria utilizada |
| swap | % de swap utilizado |
| loadavg15 | Carga media en 15 minutos |
| tiempo de actividad | Tiempo de actividad de la máquina |
| hdduse::\#mount\# | % de uso del punto de montaje *mount* |

URL
---

| Control | Datos |
|--------------------------------------|--------------------------------------|
| acceso::\#url\#::\#nombre de usuario\#::\#contraseña\# | Prueba el acceso a una URL con *url*: URL que se va a probar (p. ej. <http://www.google.fr>), *username*: nombre de usuario (si es necesario), *password*: contraseña del usuario (puede dejarse en blanco) |
