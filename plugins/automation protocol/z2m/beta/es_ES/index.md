# Complemento jeezigbee

>**IMPORTANTE**
>
>La documentación se está elaborando; no dudes en volver a visitar esta página de vez en cuando para obtener más información sobre este complemento


**El complemento Jeezigbee para Jeedom** se basa en el excelente trabajo realizado en torno a **la biblioteca de código abierto Zigbee2MQTT** para ofrecer una **compatibilidad generalizada con los distintos dispositivos Zigbee**. Permite comunicarse con los siguientes controladores Zigbee:

-	**deCONZ (llave Conbee/Conbee 2/Raspbee/Raspbee 2)**: Probado y validado por el equipo de Jeedom. *(No es necesario instalar la aplicación deCONZ)*
-	**EZSP (Silicon Labs)**: Probado y validado
-	**XBee**: No probado por el equipo de Jeedom.
-	**Zigate**: No probado por el equipo.
-	**ZNP (Texas Instruments)**: Probado y validado

>**IMPORTANTE**
>
> Antes de nada, debes actualizar el firmware de tu adaptador (sobre todo en el caso de EZSP, y en particular del adaptador Popp); de lo contrario, el demonio no podrá funcionar. Consulta la documentación del fabricante. No dudes en visitar la página oficial de Zigbee2MQTT para encontrar los firmwares disponibles para tu adaptador. [aquí](https://www.zigbee2mqtt.io/guide/adapters/)

Además, el complemento cuenta con numerosas herramientas que permiten:

- la **actualización de los módulos** por OTA,
- la visualización de los nodos y del **diagrama de la red**,
- la gestión de **grupos**,
- la gestión del **binding**,
- Compatibilidad con **Touchlink**

>**MUY IMPORTANTE**
>
> Debido a los constantes cambios de firmware y hardware por parte de los fabricantes y a los posibles errores en su firmware (sin que necesariamente exista la posibilidad de actualizarlo desde Jeedom, ya que la mayoría de los fabricantes no facilitan esta información), puede ocurrir que un módulo marcado como compatible solo lo sea parcialmente (un botón que no funciona, o que no haya diferencia entre el botón de subir y el de bajar, que no se transmita el nivel de CO₂ o la lectura de un sensor del módulo...). Lamentablemente, no podemos avisarte con antelación en la lista porque:
>- No es seguro que tengamos el módulo en cuestión; muchos módulos se añaden a partir de las sugerencias de los usuarios
>- De una semana a otra, el módulo puede haber cambiado (nuevo hardware, nuevo firmware o incluso un nuevo módulo que no haya cambiado de nombre)
>Jeedom no se hace responsable en ningún caso de la falta de alguna función (o incluso de que un módulo no funcione) aunque se indique que es compatible; al igual que vosotros, nos vemos afectados por los cambios impuestos por los fabricantes.

# Configuración

## Configuración del complemento

**El complemento jeezigbee** utiliza dependencias que habrá que instalar primero (dependiendo de tu sistema, esto puede tardar varias horas).

El complemento utiliza el protocolo MQTT para comunicarse con Jeedom; por lo tanto, es necesario tener instalado y correctamente configurado el complemento MQTT Manager (en la práctica, si no es así, Jeedom debería encargarse de todo por sí mismo).

Una vez instaladas las dependencias, puedes configurar un controlador Zigbee indicando **el tipo de controlador y el puerto del controlador** y, a continuación, (re)iniciar el demonio.

En la configuración del complemento puedes:

- Elige la versión de Zigbee2MQTT introduciendo simplemente el número de versión en el campo correspondiente (el botón que hay junto a este campo te permite ver las versiones disponibles). A continuación, solo tienes que guardar los cambios y volver a ejecutar las dependencias.
- El complemento también te indica si tienes (al menos) la versión recomendada por Jeedom; no es obligatorio, pero se recomienda tener esta versión o una superior.
- Puedes cambiar el puerto de escucha de la interfaz de Zigbee2MQTT (no se recomienda modificarlo a menos que sepas muy bien lo que estás haciendo).
- Los controladores EZSP de Elelabs pueden actualizar el firmware

### EZSP o Ember (controladores de Silicon Labs)

Los controladores con chip de Silicon Labs (incluidos los de los dispositivos Atlas, Luna y Smart) pueden utilizarse con dos tipos de controlador:

- **Ember**: el controlador actual de Zigbee2MQTT. Requiere el firmware **EmberZNet 7.4 o superior** en el controlador.
- **EZSP**: el controlador antiguo, **obsoleto según Zigbee2MQTT** y para el que ya no se publican correcciones. Sigue siendo necesario para los controladores cuyo firmware sea anterior a la versión 7.4.

>**IMPORTANTE**
>
> No todos los dispositivos y llaves disponen todavía de un firmware compatible con Ember. Cambia a Ember solo si el firmware de tu controlador es la versión 7.4 o superior: con un firmware más antiguo, el demonio no podrá iniciarse. En ese caso, sigue utilizando EZSP.

Para pasar de EZSP a Ember:

1. Si es necesario, actualiza el firmware del controlador (botón **Actualizar el firmware** en la configuración del complemento, o mediante la herramienta del fabricante) a una versión de EmberZNet 7.4 o superior.
2. En la configuración del complemento, selecciona el tipo de controlador **Ember** y, a continuación, guarda los cambios.
3. Reinicia el demonio y comprueba en los registros que Zigbee2MQTT se inicia correctamente.

Si surge algún problema al iniciar el sistema, vuelve al tipo EZSP y reinicia el demonio.

>**IMPORTANTE**
>
> El complemento dispone de dos modos: el modo local, en el que todo se gestiona desde tu Jeedom; este es el modo recomendado. Para usuarios avanzados, existe la posibilidad de utilizar el modo remoto; en este caso, Jeedom no gestiona Zigbee2MQTT, por lo que deberás instalarlo tú mismo (normalmente en un Docker en Jeedom o en otro equipo). Atención: en el modo remoto, es necesario que MQTT Manager y Zigbee2MQTT estén conectados al mismo broker MQTT (Mosquitto).

>**IMPORTANTE**
>
> La primera vez que lo utilices, si estás en modo local, es IMPRESCINDIBLE ejecutar las dependencias (aunque todo esté bien). Ten en cuenta que, para actualizar Zigbee2MQTT, basta con ejecutar las dependencias; puedes ver las nuevas versiones de Zigbee2MQTT [aquí](https://github.com/Koenkk/zigbee2mqtt/tags)

Para acceder a Zigbee2MQTT desde el plugin Jeezigbee (por ejemplo, para forzar la eliminación de un módulo) hay que ir a la configuración del complemento Jeezigbee y, en la sección «Configuración», hacer clic en «Interfaz z2m». «Aquí» se abrirá la interfaz web de Zigbee2MQTT; una vez en el módulo, se te pedirá el identificador que se encuentra en la página de configuración de Jeezigbee.

Atención: esto solo es posible si tienes una instalación local de Zigbee2MQTT.

## Compatibilidad

Puedes encontrar [aquí](https://www.zigbee2mqtt.io/supported-devices/) la lista de módulos compatibles con el complemento

>**IMPORTANTE**
>
>Por el momento, el complemento realiza una autoconfiguración, es decir, no contiene ninguna configuración específica para un módulo concreto, sino que recupera la información de Zigbee2MQTT para generar automáticamente los comandos. Esto implica que cualquier módulo compatible con Zigbee2MQTT debería funcionar inmediatamente con el complemento. Sin embargo, esto tiene como consecuencia que se generen muchísimos comandos que no siempre resultan útiles. Estamos añadiendo un sistema de configuración específico para determinados módulos con el fin de mejorar los comandos y su presentación.

## Configuración de los dispositivos

### Incorporación de un módulo Zigbee

La inclusión es la parte más compleja de Zigbee. Aunque es sencilla, a menudo hay que repetir la operación varias veces para que funcione. En el complemento de Jeedom es fácil: basta con hacer clic en el botón **Modo de inclusión**, tras lo cual dispones de 3 minutos para incluir el dispositivo.

El procedimiento de inclusión varía según cada módulo. Consulte la documentación del fabricante para llevarlo a cabo.

>**CONSEJO**
>
>No te olvides bajo ningún concepto de reiniciar *(reset)* el módulo antes de cualquier inclusión. También es importante asegurarse de mantener el módulo activo durante el proceso de inclusión (ten cuidado de no mantenerlo activo durante demasiado tiempo y de no provocar un reinicio sin querer).

Como siempre, puedes asignar un número a tu dispositivo, indicarle una categoría o un objeto principal y activarlo o hacerlo visible.

También se puede acceder a otros parámetros más específicos:

- **Identificación**: identificador único del dispositivo. Incluso en caso de reincorporación o si cambias de tipo de controlador Zigbee.
- **Controlador Z2m**: permite seleccionar el controlador Zigbee que se comunica con el equipo (por el momento, el complemento no admite varios controladores)
- **Actualización automática (cron)**: permite añadir una tarea cron que solicita la actualización de los valores del dispositivo (atención: no hay garantía de que el módulo los actualice realmente; es necesario que lo admita)
- **No permitir mensajes si el dispositivo no se ha detectado desde hace más de (s)**: cada dispositivo Zigbee tiene una fecha de «última comunicación» (last seen); en casos excepcionales, es posible que Zigbee2MQTT envíe mensajes del dispositivo aunque este ya no esté presente (desconectado o sin batería). En este caso, para evitar una actualización «falsa» de los comandos, se puede indicar: «si la última comunicación del dispositivo es anterior a X segundos, ignora las actualizaciones de los valores». Atención: esta opción está reservada a usuarios avanzados.

La sección **Información** permite ver el modelo del dispositivo. También incluye la imagen del dispositivo (no modificable, ya que procede de Zigbee2MQTT) y el acceso a la configuración del módulo.

En la pestaña **Comandos** encontramos, como es habitual, los comandos que permiten interactuar con el módulo.

### Configuración del módulo

Aquí encontrarás una ventana importante:

- Información: contiene toda la información útil sobre tu módulo (modelo, fabricante, estado, alimentación, OTA, descripción, puntos finales...)
- Configuración: contiene los parámetros de configuración de tu módulo, si los hay (a menudo no los hay, por lo que está vacío)
- Emparejamiento: Aquí encontrarás el emparejamiento (vínculo) existente (por lo general, siempre hay una línea para conectar tu módulo al coordinador). También puedes añadir una conexión entre dos módulos; ten cuidado de activar los módulos que funcionan con batería al establecer la conexión. Es importante tener en cuenta que la conexión depende de los fabricantes (y no del complemento); algunos fabricantes no admiten la conexión directa y es imprescindible utilizar un grupo; además, existen incompatibilidades entre fabricantes (por desgracia, no podemos ofrecer una lista completa).
- Informes: si el módulo lo admite, aquí puedes configurar la frecuencia con la que el módulo envía la información al coordinador (es decir, Jeedom).
- Datos sin procesar: solo sirven para el servicio de asistencia; se te solicitarán en caso de que surja algún problema con un módulo

### Módulo no reconocido

Si el plugin no reconoce el módulo (no hay comando), hay que comprobar [aquí](https://www.zigbee2mqtt.io/supported-devices/); si es compatible, hay que ponerse en contacto con el servicio de asistencia de Jeedom (o escribir en el foro de la comunidad) para que comprueben por qué. Si tu módulo no aparece en la lista de módulos compatibles con Zigbee2MQTT, tendrás que esperar a que lo añadan.

>**INFORMACIÓN**
>
>El equipo de Jeedom se reserva el derecho a rechazar cualquier solicitud de integración. Siempre es preferible optar por un equipo cuya compatibilidad ya esté confirmada.

## Actualización de módulos OTA

Las actualizaciones OTA *(Over-The-Air)* son actualizaciones del firmware de los módulos. El proceso puede llevar cierto tiempo (varias horas, dependiendo del número de módulos), pero mejora la fiabilidad general de la red Zigbee. Para poder actualizar un módulo, es necesario que el fabricante facilite su firmware:

- En cuanto a **Ikea** y **Ledavance**, los firmwares están disponibles directamente en línea, desde donde el complemento los descargará.
- Para más información (véase [aquí](https://github.com/Koenkk/zigbee-OTA/tree/master/images)), el fabricante ofrece de manera extraoficial una actualización en algunos casos.
- Para todos los demás, no es posible actualizar el módulo desde el complemento.

Desde la configuración del módulo, puedes solicitar una comprobación del firmware, así como iniciar la actualización OTA.

# Greenpower

La tecnología Greenpower suele ser compatible con el complemento; actualmente, Jeedom SAS está llevando a cabo su proceso de certificación.

# Redes Zigbee

Las herramientas que ofrece el complemento facilitan enormemente la configuración de una red Zigbee de buena calidad. Dirígete a la página general del complemento, donde se enumeran todos los dispositivos, y haz clic en el botón **Redes Zigbee** para acceder a diversa información y acciones relacionadas con la red Zigbee, así como al gráfico que la representa.

## Configuración

Aquí encontrarás todas las configuraciones avanzadas de Zigbee2MQTT. Ten en cuenta que se trata de una lista generada por Zigbee2MQTT (por eso está todo en inglés).

## Diagrama de la red

El gráfico de la red permite tener una visión general de la red Zigbee y de la calidad de las comunicaciones con los distintos módulos. Recuerda actualizarlo de vez en cuando (tarda unos diez minutos y puede ralentizar tu red Zigbee); una vez realizada la actualización, debes cerrar la ventana **Redes Zigbee** y volver a abrirla.

>**IMPORTANTE**
>
>El diagrama de red se ofrece a título orientativo y puede no ser exacto (especialmente en el caso de los módulos alimentados por batería, que a menudo no envían información sobre su enrutamiento o, en ocasiones, ni siquiera lo hacen).

## Optimizar la red

Para optimizar la fiabilidad de tu red Zigbee, **se recomienda encarecidamente disponer de al menos tres módulos enrutadores con alimentación permanente y evitar desconectarlos**. De hecho, durante nuestras pruebas hemos observado una clara mejora en la fiabilidad y la resiliencia de la red Zigbee al añadir módulos enrutadores. Además, se recomienda incluirlos en primer lugar; de lo contrario, habrá que esperar entre 24 y 48 horas para que los «dispositivos finales» *(módulos que no son enrutadores)* los detecten.

Otro punto importante: al eliminar un módulo enrutador, es posible que parte de los «dispositivos finales» *(módulos que no son enrutadores)* se pierdan durante un tiempo más o menos prolongado *(unas diez horas o incluso más)* o incluso de forma definitiva, y que tengas que volver a incluirlos.
Lamentablemente, esto se debe a la forma en que el fabricante ha diseñado la integración de su hardware en una red Zigbee y, por lo tanto, no puede solucionarse mediante el complemento, ya que este no gestiona el enrutamiento.

Para terminar, y aunque para algunos pueda parecer obvio, recordamos que los pasarelas Zigbee por wifi o remotas son, por definición, menos fiables que los pasarelas USB. Por ello, el equipo de Jeedom recomienda utilizar un pasarela Zigbee USB.

# Grupo

En Jeedom es posible crear grupos de dispositivos Zigbee. Dado que los grupos pueden contener cualquier cosa, Jeedom no puede gestionar los comandos dentro de ellos, por lo que tendrás que añadirlos tú mismo. Para ello, nada más sencillo: basta con hacer clic en el botón para añadir un comando, asignarle un nombre e introducir el ID lógico, el tipo y el subtipo de uno de los dispositivos del grupo que contenga el comando deseado. Cabe destacar que Jeedom gestiona tanto los comandos de tipo «acción» como los de tipo «información» en los grupos.

# Convertidor externo

Zigbee2MQTT te permite añadir convertidores externos (para dar soporte a módulos que no son compatibles oficialmente). Para añadir un convertidor externo, basta con que, en la configuración del complemento (Complementos -> Gestión de complementos -> Jeezigbee), hagas clic en el botón «Editar» en la línea «convertidor» y arrastres o edites tu convertidor en la carpeta que te indica Jeedom.

>**IMPORTANTE**
>
>El servicio de asistencia no cubre la creación ni el uso de convertidores externos.

# Pedidos específicos

## Control por infrarrojos

El caso de los módulos que envían códigos IR es un poco específico, ya que no existe una lista predefinida de códigos IR, por lo que tendrás que buscar tú mismo el comando IR y, a continuación, añadir en Jeedom un comando con el ID lógico: `ir_code_to_send::VOTRE CODE IR`

## Pedido personalizado

Esta sección está dirigida principalmente a usuarios avanzados que deseen añadir comandos específicos. Todo se gestiona a través del identificador lógico del comando:
- acción: `json::{"temperature":25}` para enviar `{"température":25}` en este hilo `set` del equipo; para enviar un comando a un subtema, basta, por ejemplo, con escribir `/arm_mode` en el subtema y `json::{"mode":"arming_stay"}` en el identificador lógico para enviar `{"mode":"arming_stay"}` en `set/arm_mode`
- información: `temperature` para recuperar el campo `temperature` del JSON del equipo o `temperature::min` para recuperar el subcampo `min` del cuadro `temperature` de los equipos

>**NOTA**
>
> Para los comandos de tipo «acción», puedes utilizar las etiquetas `#slider#`, `#message#`, `#title#` o `#select#` en función del subtipo del comando para pasar un parámetro

# Actualización del chip Sonoff E

## Página web automática

En esta página web, con Chrome (Edge también debería funcionar), puedes conectar tu memoria USB al ordenador y actualizarla automáticamente con el último firmware:

[Silabs Firmware Flasher](https://darkxst.github.io/silabs-firmware-builder/)

## Modo de línea de comandos con selección del firmware

Este método permite flashear la llave en Linux con el firmware que elijas:



```
apt install -y python3-pip python3.11-venv
python3 -m venv flash
flash/bin/pip3 install universal-silabs-flasher
cd flash/
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff flash --firmware ../ncp-uart-sw_EZNet7.4.3_V1.0.0.gbl
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
```

Lista de [firmware](https://github.com/itead/Sonoff_Zigbee_Dongle_Firmware/tree/master/Dongle-E).

Asegúrate de introducir correctamente el nombre del archivo GBL al actualizar el firmware.

# Preguntas frecuentes

[Enlace](https://www.zigbee2mqtt.io/guide/installation/20_zigbee2mqtt-fails-to-start.html) Ir a las preguntas frecuentes de Zigbee2MQTT

>**Me aparecen un montón de mensajes informativos (azules) en la esquina inferior derecha y no entiendo nada**
>
>Actualmente estamos clasificando los mensajes que envía Zigbee2MQTT para distinguir cuáles son útiles y cuáles no; pero, por defecto, preferimos mostrarlos todos.

>**Me aparecen errores extraños en los módulos que funcionan con pilas o tengo problemas para incluirlos**
>
>Hemos observado que gran parte de los problemas de los módulos que funcionan con pilas se deben a las propias pilas o, en algunos casos, a problemas a la hora de reiniciar los módulos antes de su incorporación al sistema. Aunque las pilas parezcan nuevas, se recomienda probarlas con pilas nuevas para descartar esta posibilidad.

>**Mi módulo se queda sin batería muy rápido**
>
>Comprueba que el firmware de tu llave Zigbee esté actualizado. En el 90 % de los casos, el consumo excesivo de las pilas se debe a un problema con el firmware.

>**No consigo añadir nuevos módulos**
>
>Hay varias opciones para ello:
>- Ya tienes muchos módulos y has superado el límite del número de módulos activos (31, por lo general). Tienes que probar a añadir nodos enrutadores (atención: no existe una norma clara sobre los nodos enrutadores, por lo que hay incompatibilidades entre fabricantes...).
>- Si utilizas Conbee: prueba a desconectar la llave durante 2 minutos, volver a conectarla y reiniciar el demonio; es un problema habitual de las llaves Conbee (incluso con Deconz), y es necesario realizar un «reinicio en frío» para que la conexión vuelva a funcionar.
>- Si tienes un SSD conectado por USB 3, prueba a conectarlo a un puerto USB 2

>**No tengo tantos comandos como botones en mi mando a distancia**
>
>En mi mando a distancia tengo, por ejemplo, dos botones, pero en la lista de comandos de Jeedom solo aparece uno. Es normal; el comando en Jeedom adopta un valor diferente en función del botón físico que se pulse. La forma más sencilla de comprobarlo es ir a «Configuración avanzada» (arriba a la derecha) y luego a «Registros» (también arriba a la derecha) y pulsar los botones del mando a distancia para ver los diferentes valores de los comandos.

>**No tengo la imagen de mi módulo**
>
>No pasa nada, eso no significa que no se pueda utilizar o que no se reconozca; la imagen solo sirve como ejemplo. Si de verdad la quieres, tienes que ponerte en contacto con el servicio de asistencia para que comprueben por qué no la tienes (por lo general, se debe a un carácter no estándar en el nombre del modelo del módulo).

>**Cambiar el PAN_ID y la clave de red**
>
>Una vez realizado el cambio en la interfaz de Jeedom o en Zigbee2MQTT, hay que detener el demonio y eliminar el archivo coordinator_backup.json (se encuentra en `/var/www/html/plugins/z2m/data`), reinicia el demonio.

>**Me sale el error `Error: Reset error: Error: {"sequence":-1} after 10000ms` y una llave ELELABS o un dispositivo Atlas**
>
>Debes actualizar el firmware de tu llave Zigbee. Para ello, en la configuración del complemento jeezigbee, haz clic en «Actualizar el firmware», rellena los distintos campos de la ventana y, a continuación, confirma. Ten mucho cuidado de no hacer esto en un router Luna, ya que estropearía la llave Zigbee. Si la actualización no funciona, prueba a realizar una «corrección del bootloader».

>**No se reconoce mi dispositivo**
>
>Si tu dispositivo no se reconoce, es porque aún no es compatible con la biblioteca Zigbee2MQTT. Es posible crear un convertidor para tu dispositivo. Consulta el documento [Compatibilidad con nuevos dispositivos](https://www.zigbee2mqtt.io/advanced/support-new-devices/01_support_new_devices.html) y también para los dispositivos Tuya. [Compatible con los nuevos dispositivos TuYa](https://www.zigbee2mqtt.io/advanced/support-new-devices/02_support_new_tuya_devices.html).
>
>Sea como sea, hay que abrir una salida hacia [GitHub aquí](https://github.com/Koenkk/zigbee2mqtt/issues)
>
>Una vez creado el convertidor, habrá que incorporarlo al complemento para probarlo.
>1) Desde el editor de archivos de Jeedom,
>- Crea una carpeta con el nombre de la marca de tu equipo en plugin/z2m/core/converters>
>- Acceder a esta carpeta
>- Crea un archivo llamado Marca_referencia del equipo.js. Para este ejemplo, utilizaremos Tuya_TZE204_81yrt3lo.js
>- En este archivo, pega los elementos del convertidor.
>- Guarda y cierra el archivo.
>
>2) Reiniciar el demonio del complemento

>**Llave SONOFF modelo P: Actualización del firmware y solución del problema «unknown record type 3»**
>
>En el foro se ha publicado una explicación sobre cómo flashear la llave. Si te aparece el error «unknown record type3», es necesario convertir tu archivo .hex a .bin tal y como se explica en el tutorial. Gracias a JeedGeek por la explicación. [aquí](https://community.jeedom.com/t/flasher-sa-cle-usb-zigbee-sonoff-p-avec-lutilitaire-ti-sous-windows/109453)

>**Me aparece un error al actualizar el firmware de Luna**
>
>Hay que desactivar el servicio del complemento (Complementos -> Gestión de complementos -> Jeezigbee y, a continuación, Gestión automática -> desactivar), reiniciar la Luna (Configuración -> Sistema -> Reiniciar). Una vez reiniciado el dispositivo, hay que volver a iniciar la actualización del firmware. Atención: esto puede tardar hasta 10 minutos. No olvides reactivar la gestión automática del demonio una vez realizada la actualización.

>**Me aparece el error «No se puede iniciar porque la configuración no es válida; se han detectado los siguientes errores: devices/0xXXXXXXXXXXXXXXXX/homeassistant debe ser un objeto, null»**
>
>Se trata de un error en Zigbee2MQTT. Hay que ir a la configuración de Jeedom, a la pestaña «OS/DB» y, a continuación, al «Editor de archivos». Una vez allí, hay que ir a «plugins/z2m/data» y abrir el archivo «configuration.yaml». En este archivo, busca la línea «homeassistant», elimínala y, a continuación, reinicia el demonio.

>**Me aparece el error «La configuración no coincide con la copia de seguridad del adaptador»**
>
>Hay que ir a la configuración de Jeedom, luego a OS/DB y, a continuación, al editor de archivos. A continuación, hay que ir a plugins/z2m/data y eliminar el archivo coordinator_backup.json

>**Me aparece el error «No se puede iniciar porque la configuración no es válida; se han detectado los siguientes errores: 0850 device_options debe ser un objeto»**
>
> Hay que ir a la configuración de Jeedom, pestaña «OS/DB», hacer clic en el editor de archivos y, a continuación, dentro de él, ir a la carpeta `plugins/z2m/data`, abre el archivo configuration.yml (o configuration.yaml) y elimina la línea que contiene «device_options»; a continuación, reinicia el demonio
