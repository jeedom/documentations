# Plugin IPX800v4

Este complemento permite gestionar un IPX 800 v4

# Configuración del complemento

Una vez descargado el complemento, solo tienes que activarlo y marcar las casillas que te correspondan para las solicitudes a los IPX800v4 (por ejemplo, marca «X-Dimmer» si tienes un X-Dimmer). También puedes elegir la frecuencia de las solicitudes para aliviar la carga de tus IPX800v4.

> **Importante**
>
> Después de cada cambio en la frecuencia o en las solicitudes, hay que reiniciar el demonio para que se apliquen los cambios.

> **Importante**
>
> Para reducir la carga, se recomienda desmarcar las solicitudes de tipo ALL y marcar solo las API que te interesen (encontrarás más detalles en la documentación de la API del IPX800v4).

> **Nota**
>
> En esta página puedes ver el estado del demonio que supervisa el IPX800v4

# Configuración de los dispositivos

Se puede acceder a la configuración de los equipos IPX800v4 desde el menú
complementos y protocolos de domótica:

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del dispositivo IPX800**: nombre de tu dispositivo IPX800v4,
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo,
-   **Activar**: permite poner en marcha tu equipo,
-   **Visible**: hace que tu equipo aparezca en el panel de control,
-   **Categoría**: las categorías del equipo (puede pertenecer a varias categorías),
-   **IP**: La dirección IP del IPX800v4,
-   **Clave API**: clave API del IPX800v4 (por defecto, la clave API es «apikey»)

El complemento predeterminado no crea nada, tendrás que hacerlo tú mismo en
Depende de tu configuración, pero se te guiará en el proceso.

# Pedido

## Acción

Los tipos de acción son los siguientes:

- On: permite establecer una salida (o entrada virtual) en 1, o asignar un valor a una entrada analógica (o contador)
- Off: permite poner a 0 una salida (o entrada virtual)
- Conmutador: permite invertir el estado de una salida (o entrada virtual)
- ...

Existen los siguientes tipos de actuadores:

- Relés
- Salida virtual
- Entrada virtual
- Entrada analógica virtual
- Contador
- Cable de control
- ...

> **Nota**
>
> Algunos tipos de actuadores pueden ocultarse en función del tipo de acción.

A continuación, en función del tipo de acción y del actuador, hay varios parámetros que pueden ser:

- número del relé
- número de la salida virtual
- número de la entrada virtual
- número de la entrada analógica y valor que se va a asignar (déjalo en blanco si quieres seleccionarlo con el cursor)
- número del contador y operación (p. ej., +200 o -100)
- número del cable de control y valor del comando (0 confort, 1 ahorro, 2 protección contra heladas, 3 parada, 4 confort-1, 5 confort-2)
- ...

## Información

Hay diferentes tipos (dependiendo de tus extensiones):

- Relés
- Entrada digital
- Entrada virtual
- Salida virtual
- Watchdog
- EnOcean
- Entrada analógica
- Entrada analógica virtual
- Contador
- Persiana enrollable: opción en la forma 1-3 para la persiana 3 de la ampliación VR 1
- THL: en el formato 1-TEMP para la temperatura del sensor 1, 3-HUM para la humedad del sensor 3 o 2-LUM para la luminosidad del sensor 2
- Ampliación 0-10 V
- Cable de control
- Regulador de intensidad
- PWM
- Termostato
- EnOcean
- ...

Para cada tipo, Jeedom te pedirá el número de la información que desees

# Envío de información desde el IPX a Jeedom

Para evitar tener que actualizar la información en Jeedom o realizar consultas demasiado frecuentes (lo que puede afectar al funcionamiento del IPX800v4), es posible configurar el IPX800v4 para que envíe la información a Jeedom (atención: esto no es posible para todos los tipos de entrada/salida).

Esta es la sintaxis que hay que utilizar en un push IPX para:

- Actualización de todas las entradas digitales: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allD&data=$D``
- Actualización de todos los relés: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allR&data=$R``
- Actualización de todas las salidas virtuales: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allVO&data=$VO``

A continuación, debes crear una escena por tipo (entrada, relé...) con:

- Evento: ``ON EVENT`` y selecciona el tipo deseado (por ejemplo, «Salidas físicas»)
- Acción: ``ON``
- Resultado: ``PUSH`` y seleccionar la notificación correspondiente (por ejemplo, «Jeedom Relais»)

# Plantilla

Para ayudarte, hay una plantilla que te permite crear ciertos tipos de comandos de una sola vez y más rápidamente.
