# Complemento Unifi Protect

## Descripción

Complemento que permite conectar Jeedom a Unifi Protect

>**IMPORTANTE**
>
>No existe ninguna API oficial para Unifi Protect, por lo que el complemento podría dejar de funcionar de la noche a la mañana tras una actualización de Unifi Protect. En ningún caso Jeedom podrá ser considerado responsable ni tendrá la obligación de corregirlo.

## Compatibilidad

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=unifiprotect) la lista de módulos compatibles con el complemento

## Configuración del complemento

Una vez instalado el complemento, solo tienes que activarlo. Hay que introducir algunos parámetros en la configuración del complemento:

- **Controlador Unifi Protect**: Hay que indicar la ruta de acceso a tu controlador Unifi (en la mayoría de los casos, basta con la dirección IP).
- **Usuario de Unifi Protect**: Indica aquí un nombre de usuario local (el usuario puede ser «Limited Admin» con «View only» en Unifi Protect)
- **Contraseña de Unifi Protect**: Introduce aquí la contraseña del usuario
- **Frecuencia de actualización**: Frecuencia de las solicitudes de información al controlador (cuanto más baja sea, más recursos consumirá este; tenedlo en cuenta si utilizáis UDM-Pro)
- **No recuperar eventos**: No recuperar los eventos de las cámaras (esto permite consumir menos recursos, pero se pierde la notificación de detecciones de movimiento, personas, coches, etc.)
- **Buscar dispositivos Unifi Protect**: Inicia la sincronización con Unifi Protect

>**IMPORTANTE**
>
>Si tienes instalado el complemento «Cámara», el complemento «Unifi Protect» creará automáticamente las cámaras en el complemento «Cámara».

## Transmisión de información

### Controlador

- Estado
- Tiempo de actividad
- Visto por última vez
- SSH activo (se puede establecer una conexión SSH con el controlador)
- Código de error
- Uso de la CPU
- Temperatura de la CPU (si es posible)
- Uso de la memoria
- Uso de tmpfs
- Uso del disco

### Cámara

- Conectada
- Estado
- Visto por última vez
- Grabación (¿está grabando la cámara?)
- Último evento
- Última fecha del evento
- Última puntuación del evento (si el evento es un «smart event»)
- Modos de grabación: *Siempre*, *Nunca*, *Programado*, *Detecciones*, *Adaptativo* y posibilidad de modificar la configuración.
