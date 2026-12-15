# Complemento Enphase Envoy

Complemento para recopilar datos fotovoltaicos de las pasarelas Envoy

# Configuración

## Antes de la versión v7 del firmware

Para configurar el complemento, es necesario introducir los siguientes datos:

- Dirección IP de la pasarela de envío
- Contraseña del transmisor (si no se ha modificado, son los 6 últimos caracteres del número de serie).

A continuación, al hacer clic en el botón «Sincronizar», se crearán automáticamente todos los dispositivos.

# Firmware V7

Si tienes la versión v7 del firmware, puedes recuperar el token tú mismo accediendo a [la](https://entrez.enphaseenergy.com/), inicia sesión, haz clic en «Create access token» y copia el código JWT en la configuración del plugin de Jeedom (atención: por el momento no sabemos si este código es válido de forma ilimitada o solo durante unos meses). **O** bien, introduce tu nombre de usuario de Enphase en «[v7] Nombre de usuario», tu contraseña en «[v7] Contraseña» y, por último, el número de serie de tu pasarela en «[v7] Número de serie del Envy»; con esta información, Jeedom recuperará automáticamente el token cuando sea necesario.

# Información recopilada

El complemento permite recopilar la siguiente información (si dispones de un Envoy-s Metered):

- General (actualización cada minuto)
    - Número de microinversores
    - Número de baterías
    - Estado de las baterías (cargando/descargando/en reposo)
    - % de carga de las baterías
    - Producción de baterías (en W)
    - Producción instantánea (en W)
    - Producción diaria (en Wh)
    - Producción de los últimos 7 días (en Wh)
    - Producción desde la puesta en servicio (en Wh)
    - Potencia total instantánea (en W)
    - Consumo diario (en Wh)
    - Consumo de los últimos 7 días (en Wh)
    - Consumo desde la puesta en servicio (en Wh)
    - Potencia neta instantánea (en W)
    - Consumo neto del día (en Wh)
    - Consumo neto de los últimos 7 días (en Wh)
    - Consumo neto desde la puesta en servicio (en Wh)
- Por cada microinversor (actualización cada 5 minutos)
    - Configurado (Sí/No)
    - Comunicación (Sí/No)
    - Producción (Sí/No)
    - Potencia (en W)
    - Potencia máxima (en W)
- Por cada batería (actualización cada 5 minutos)
    - Configurado (Sí/No)
    - Comunicación (Sí/No)
    - Producción (Sí/No)
    - Potencia (en W)
    - Potencia máxima (en W)
    - % de carga
    - Temperatura máxima (en °C)
