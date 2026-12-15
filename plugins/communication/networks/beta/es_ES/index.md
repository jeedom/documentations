# Plugin Networks

Este complemento permite realizar un ping o un «wake-on-lan» en un dispositivo de red.

# Configuración del complemento

Una vez descargado el complemento, solo hay que activarlo e instalar las dependencias; no es necesario realizar ninguna configuración.

# Configuración de los dispositivos

Se puede acceder a la configuración de los equipos de Networks desde el menú del complemento:

![redes2](../images/networks2.PNG)

Aquí encontrarás toda la configuración de tu equipo:

- **Nombre del equipo**: nombre de tu equipo Networks,
- **Objeto principal**: indica el objeto principal al que pertenece el equipo,
- **Categoría**: las categorías del equipo (puede pertenecer a varias categorías),
- **Activar**: permite poner en marcha tu equipo,
- **Visible**: hace que tu equipo sea visible en el panel de control,
- **Dirección IP**: dirección IP a la que se debe enviar el ping,
- **Dirección MAC (WOL)**: dirección MAC para la función Wake-on-LAN,
- **Difusión IP (WOL)**: dirección IP de difusión de la red para     enviar la señal Wake-on-LAN,
- **Método de ping**: Elección del método de ping: *IP* (normal), *ARP* (recomendado para smartphones y dispositivos que entran en modo de suspensión), *PORT* (para comprobar si un puerto está abierto)
- **Tiempo de espera**: Tiempo de espera de una solicitud, en segundos. Atención: esto no significa que la solicitud vaya a esperar necesariamente hasta que finalice el tiempo de espera; si se recibe una respuesta negativa antes de que finalice el tiempo de espera, dicha respuesta seguirá siendo válida.
- **Número máximo de intentos en caso de fallo**: Número máximo de intentos, entre 1 y 10, en caso de fallo. Si se realiza correctamente, el complemento se detiene inmediatamente.
- **TTL**: Solo si se utiliza el método *IP*. Time-to-live; los valores pueden ser:
  - 0: mismo host
  - 1: mismas subredes
  - 32: misma página web
  - 64: misma región
  - 128: mismo continente
  - 256: sin límites
Si aparece un error del tipo «Time to live exceeded», hay que aumentar este valor. Si está en blanco, el parámetro toma el valor 255. Ten en cuenta que en algunas configuraciones (por ejemplo, Docker) no se permite el valor 255, por lo que hay que reducirlo.
- **Puerto**: Puerto al que hay que hacer ping si estás en modo ping en un puerto (ejemplo: 8080 para 192.168.0.12:8080),
- **Actualización automática (cron)**: cron que define la frecuencia del ping,

> **Nota**
>
> Jeedom comprobará cada minuto (por defecto) el ping de la dirección IP.

> **Importante**
>
> Si no introduces la dirección MAC y la dirección de difusión, no podrás utilizar el comando «wake-on-lan».

> **Nota**
>
> La dirección MAC debe tener el siguiente formato: 5E:FF:56:A2:AF:15
