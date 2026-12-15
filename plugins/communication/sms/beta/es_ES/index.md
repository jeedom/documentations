# Complemento de SMS

El complemento SMS permite comunicarse con Jeedom a través de mensajes SMS. También permite que Jeedom te envíe un SMS en caso de alerta (complemento de alarma, escenario, etc.).

> **IMPORTANTE**
>
> Para comunicarse con Jeedom, es necesario haber configurado las interacciones.

# Configuración del complemento

Una vez descargado el complemento, solo hay que activarlo y configurar el puerto. Tras guardar los cambios, el servicio debería iniciarse.
El complemento ya viene configurado por defecto, así que no tienes que hacer nada más. No obstante, puedes modificar esta configuración; a continuación te ofrecemos los detalles:

- **Puerto SMS**: el puerto USB al que está conectada tu llave GSM (por ejemplo, puede ser /dev/ttyUSB0; para verlo, basta con ejecutar `dmesg` y, a continuación, conectar el módem).

> **CONSEJO**
>
> Si no sabes qué puerto USB se utiliza, puedes seleccionar simplemente «Auto». Ten en cuenta que el modo automático solo funciona con los módems Huawei E220.

> **IMPORTANTE**
>
> Atención: algunas llaves 3G están configuradas por defecto en modo módem y no en GSM. Es necesario, mediante el software del fabricante de la llave, cambiar el modo de la llave a GSM (o texto, o serie).

- **Velocidad de comunicación**: las llaves más recientes funcionan a 115 200 baudios. Tienes la posibilidad de cambiar a 9 600 baudios en caso de que tu equipo lo requiera.
- **Código PIN**: Permite introducir el código PIN de la tarjeta SIM; déjalo en blanco si no lo tienes.
- **Modo de texto**: Modo de compatibilidad ampliado, que solo debe utilizarse si no funciona el envío y/o la recepción de mensajes.
- **Dividir los mensajes en bloques de caracteres**: Indica el número máximo de caracteres por mensaje de texto.
- **Pasarela SMS / SMS Gateway (modificar en caso de error: CMS 330, número SMSC no configurado)**: No lo cambies a menos que te aparezca el error. `CMS 330 SMSC number not set`; en este caso, hay que indicar el número de la pasarela SMS de su operador de telefonía.
- **Intensidad de la señal**: Intensidad de recepción de la señal de tu llave GSM.
- **Red**: Red telefónica de tu llave GSM (puede aparecer como «None» si Jeedom no consigue recuperarla).
- **Puerto interno (modificación peligrosa)**: permite modificar el puerto de comunicación interno del demonio.
- **Ciclo(s)**: ciclo de sondeo del demonio para el envío y la recepción de SMS. Un valor demasiado bajo puede provocar cierta inestabilidad.

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos SMS desde el menú Plugins → Comunicación.

Aquí encontrarás toda la configuración de tu equipo:

- **Nombre del dispositivo**: nombre de tu dispositivo SMS.
- **Objeto principal**: indica el objeto principal al que pertenece el equipo.
- **Activar**: permite poner en funcionamiento tu equipo.
- **Visible**: hace que tu equipo aparezca en el panel de control.

A continuación encontrarás algunos parámetros específicos:

- **Desactivar las interacciones**: permite desactivar las interacciones para todos los números de este dispositivo (si desea desactivar las interacciones para algunos números y no para otros, puede crear varios dispositivos)
- **Permitir mensajes de números desconocidos**: permite aceptar mensajes procedentes de números desconocidos. El mensaje recibido, así como el número del remitente, estarán disponibles a través de los comandos, al igual que con cualquier otro mensaje. Las interacciones siguen desactivadas para estos números.
- **Añadir números desconocidos**: permite añadir automáticamente el número a la lista de órdenes (es decir, crear una nueva orden) al recibir un mensaje de un número desconocido

> **ATENCIÓN**
>
> Esta opción puede resultar peligrosa, ya que añadirá automáticamente un comando correspondiente al número al recibir un mensaje procedente de un número desconocido.
> Si activas las interacciones en el mismo dispositivo, eso significa que cualquiera podrá empezar a interactuar con tu Jeedom.
> Activa esta opción solo si estás seguro de que aceptas este riesgo.

## Los mandos

Cada equipo dispone de los siguientes controles:

- **Señal**: indica la intensidad de la señal;
- **Mensaje**: contiene el último mensaje SMS recibido;
- **Remitente**: contiene el nombre del último remitente, si se conoce; en caso contrario, el número;
- **Enviar mensaje a**: un comando de acción que permite enviar un mensaje o un SMS a un número personalizado sin necesidad de crear el comando del contacto. Esto permite enviar un SMS a un número obtenido, por ejemplo, a través de un comando de información de otro dispositivo en Jeedom. Atención: no se realiza ninguna verificación del número, por lo que hay que introducir los números en formato internacional.

Además, puedes crear tantos comandos de acción como desees asociados a tus contactos; para cada uno de ellos, deberás indicar:

- **Nombre**: el nombre del comando;
- **Usuario**: usuario correspondiente en Jeedom (permite restringir determinadas interacciones a determinados usuarios);
- **Número**: número de teléfono al que enviar los mensajes. Puedes introducir varios números separándolos con `;` (ejemplo: `+33612345678;+33698765432`). *IMPORTANTE*: hay que introducir los números en formato internacional (+33 para Francia, por ejemplo). El número del remitente debe coincidir exactamente con uno de los números configurados (los espacios, `00` en lugar de `+` y el formato nacional `06…` se aceptan).

> **IMPORTANTE**
>
> Solo los números de teléfono registrados en un dispositivo podrán utilizar las interacciones, ya que solo ellos estarán autorizados.

# Uso del complemento

Este dispositivo funciona de forma bastante estándar, por lo que hay que añadir un nuevo equipo y, a continuación, configurarlo:

- El nombre de este,
- Tanto si está activo como si no,

A continuación, hay que añadir los comandos, que constarán de un nombre y un número; solo los números que figuran en la lista de comandos pueden recibir una respuesta de Jeedom (esto permite garantizar la seguridad, al tiempo que se evita tener que introducir una contraseña cada vez que se envía un SMS a Jeedom). También puedes indicar qué usuario está vinculado a ese número (para la gestión de derechos en las interacciones).

Para comunicarse con Jeedom, bastará con enviarle un mensaje desde un número autorizado; todas las interacciones procederán del sistema de interacciones.

>**EJEMPLO DE INTERACCIÓN**:
>
> - Pregunta: *«¿A qué temperatura está la habitación?»*
> - Respuesta: *«16,3 °C»*

# Lista de llaves compatibles

- HUAWEI E220
- Alcatel One Touch X220L
- HSDPA 7,2 Mbps, 3G inalámbrico
- HUAWEI E3372
- USB SIM800C (velocidad 9600)

# Preguntas frecuentes

> **No recibo nada con una llave Huawei E160.**
>
>Hay que instalar minicom (`sudo apt-get install -y minicom`), ejecútalo y conéctate al módem; a continuación, haz lo siguiente:
>
>``` {.bash}
>AT^CURC=0
>AT^U2DIAG=0
>```
>
>Y en el complemento, haz lo siguiente:
>
>- Selecciona el primer puerto USB y no el segundo
>- Velocidad: 9600
>- Modo de texto desactivado

> **No veo el puerto USB de mi memoria USB**
>
>Comprueba que no tengas instalado brltty (`sudo apt-get remove brltty` para eliminarlo).

> **Al cabo de unas horas o días, dejo de recibir SMS y ya no puedo enviarlos; reiniciar el servicio soluciona el problema**
>
>Comprueba tu cable USB (un cable USB defectuoso suele provocar este tipo de problemas; además, no debe ser demasiado largo) y comprueba también la fuente de alimentación; se recomienda encarecidamente utilizar un concentrador USB.

> **Me aparece el error CME XX**
>
>Puedes encontrar [aquí](https://support.micromedia-int.com/hc/fr/articles/360010426299-Modem-GSM-CME-ERRORS-Erreurs-GSM-li%C3%A9es-%C3%A0-l-%C3%A9quipement-) Descripción de los distintos errores CME.

> **Configuración del dispositivo Alcatel One Touch X220L**
>
>Al introducir la llave, aparece lo siguiente:
>
>````
>root@jeedom:# lsusb
>Bus 002 Dispositivo 003: ID 1bbb:f000 T & A Mobile Phones
>````
>
>Atención: si no tienes ``1bbb:f000`` No hay que seguir con esta documentación; hay que añadir las siguientes líneas al final del archivo ``/etc/usb\_modeswitch.conf`` :
>
>````
>########################################################
># Alcatel X220L
>DefaultVendor= 0x1bbb
>DefaultProduct= 0xf000
>MessageContent="55534243123456788000000080000606f50402527000000000000000000000"
>########################################################
>````
>
>A continuación, ejecuta el siguiente comando para probarlo:
>
>````
>/usr/sbin/usb_modeswitch -c
>/etc/usb_modeswitch.conf
>````
>
>El resultado es el siguiente:
>
>````
>root@jeedom:~# lsusb
>Bus 002 Dispositivo 003: ID 1bbb:0017 T & A Mobile Phones
>````
>
>y los enlaces en /dev ya están añadidos:
>
>````
>root@jeedom:~# ls /dev/ttyUSB*
>/dev/ttyUSB0 /dev/ttyUSB1 /dev/ttyUSB2 /dev/ttyUSB3 /dev/ttyUSB4
>````
>
>Ahora hay que automatizar la ejecución del comando anterior mediante udev:
>
>````
>root@jeedom:# vi /etc/udev/rules.d99-usb_modeswitch.rules
>SUBSYSTEM=="usb", ATTRS{idVendor}=="1bbb", ATTRS{idProduct}=="f000", RUN+="/usr/sbin/usb_modeswitch -c /etc/usb_modeswitch.conf"
>````
>
>En Jeedom, en el complemento de SMS, hay que utilizar (en mi caso) el siguiente «puerto SMS»: ``/dev/ttyUSB3``. En resumen, hay que probar cada puerto hasta dar con el correcto…

> **El servicio de SMS se ha iniciado correctamente, pero no recibes ningún SMS**
>
>Una de las causas probables es una configuración de red incorrecta. En «Ajustes» → «Sistema» → «Configuración» → «Redes», comprueba el contenido del campo «Dirección URL o IP». Este no debe ser «localhost» ni «127.0.0.1», sino la dirección IP de tu Jeedom o su nombre DNS.

> **En modo depuración me aparece el error «timeout»**
>
>Este error se produce cuando la llave no responde en los 10 segundos siguientes a una solicitud. Las causas conocidas pueden ser:
>
>- incompatibilidad de la llave GSM,
>- Problema con la versión del firmware del dispositivo.

> **Al iniciar en modo depuración, me aparece: «socket already in use»**
>
>Esto significa que el demonio se ha iniciado, pero que Jeedom no consigue detenerlo. Puedes reiniciar todo el sistema o, a través de SSH, ejecutar ``killall -9 refxcmd.py``.

> **El demonio no arranca**
>
>Intenta ejecutarlo en modo de depuración para ver el error.

> **Tengo varios puertos USB para mi llave GSM, aunque solo tengo una**
>
>Es normal, por alguna razón desconocida, las llaves GSM crean 2 *(o incluso más)* puertos USB a nivel del sistema. Basta con elegir uno, da igual cuál.

> **Jeedom ya no envía ni recibe SMS**
>
>Esto suele ocurrir cuando la llave GSM ya no consigue conectarse a la red. Intenta cambiarla de sitio para ver si se restablece la conexión al cabo de unos minutos.

>**Tengo problemas de recepción: funciona unas horas y luego deja de funcionar**
>
>Inserta la tarjeta SIM en un móvil y borra todos los mensajes de texto de la tarjeta (enviados y recibidos).
