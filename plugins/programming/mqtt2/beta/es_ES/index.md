# Complemento MQTT Manager

## Descripción

El complemento **MQTT Manager** permite conectar Jeedom a un servidor MQTT ya existente o instalar uno localmente o en Docker mediante el complemento **Docker Management**.

Este complemento ofrece varias funciones:

- Servir de base para los demás complementos en todo lo relacionado con MQTT.

- Funcionar en modo «autónomo» mediante la creación de comandos de acción/información para el envío y la recepción de mensajes a través de MQTT.

- Controlar Jeedom desde otro dispositivo MQTT *(por ejemplo, Nodered)*. El complemento puede tanto enviar comandos como retransmitir todos los eventos de Jeedom a través de MQTT.

# Configuración

Tras instalar y activar el complemento, debería iniciarse la instalación de las dependencias, salvo que se haya desactivado previamente la gestión automática. En ese caso, habrá que hacer clic en el botón **Reiniciar** para iniciar esta fase de instalación.

## Configuración del complemento

Para comenzar con la configuración del complemento, es necesario seleccionar el modo de conexión al broker entre las tres opciones disponibles:

- **Broker local**: El broker Mosquitto se instala directamente en el equipo que aloja Jeedom *(modo predeterminado)*.

- **Broker local de Docker**: El broker Mosquitto se instala y configura automáticamente en un contenedor de Docker mediante el plugin oficial **Docker Management**.

>**INFORMACIÓN**
>
>En este modo, la instalación puede tardar varios minutos.

- **Broker remoto**: Si se utiliza un broker ya existente, basta con introducir su dirección *(ejemplo: `mqtt://192.168.1.10:1883`)*.

Una vez instalado el broker Mosquitto *(si es necesario)*, puedes continuar con el resto de la configuración:

- **Autenticación**: Puedes especificar nombres de usuario y contraseñas para iniciar sesión:

  - En modo local puedes introducir un `nom d'utilisateur:mot de passe` Por línea, cada par de identificadores tendrá un acceso válido al broker. Si no existe ningún identificador, Jeedom crea uno automáticamente.

  - En modo autónomo, basta con introducir en la primera línea el par `identifiant:mot de passe` para Jeedom (ejemplo: si el nombre de usuario es `jeedom` y la contraseña `mqtt`, hay que rellenar `jeedom:mqtt`).

>**IMPORTANTE**
>
  > La autenticación es obligatoria en modo local. Tras añadirla, hay que reiniciar Jeedom para que se aplique el cambio.

- **Tema raíz de Jeedom**: tema raíz para enviar un comando a Jeedom o al que este reenvía los eventos. Atención: solo es posible establecer un máximo de 1 o 2 niveles.

- **Transmitir todos los eventos**: Marca la casilla para enviar todos los eventos de los comandos de Jeedom a MQTT.

- **Plantilla de publicación**: Formato para la publicación de eventos de Jeedom *(etiquetas posibles: `#value#`, `#humanName#`, `#unit#`, `#name#`, `#type#`, `#subtype#`)*.

- **Complementos suscritos**: Lista de complementos suscritos al complemento MQTT Manager en formato `plugin(topic)`.

## Configuración de los dispositivos

Es posible crear dispositivos MQTT directamente en el complemento.

Hay que indicar el tema raíz del equipo *(`test` por ejemplo)*, atención: el tema principal no puede tener más de dos niveles (p. ej. `niveau1/niveau2`) y, a continuación, según el tipo de controles:

- **Comandos de información**: basta con indicar el tema completo.
>Por ejemplo, si pones `toto/1`, todos los mensajes sobre este tema `test/toto/1` se escribirán automáticamente en el comando en cuestión. El sistema es capaz de gestionar campos de tipo JSON; en ese caso, hay que introducir `toto/1/key1` o `toto/1/key1/key2` para bajar un nivel.

- **Comandos de acción**: basta con indicar el tema y el mensaje.
>Por ejemplo, si pones `toto/2` con el siguiente mensaje `plop` cada vez que se haga clic en el comando, se enviará el mensaje `plop` en este tema `test/toto/2`.

>**INFORMACIÓN**
>
>En los comandos de tipo «acción» puedes utilizar las etiquetas `#slider#`, `#color#`, `#message#` o `#select#` que se sustituirán automáticamente por su valor al ejecutar el comando *(según su subtipo)*. Por otra parte, si el mensaje es de tipo `json` hay que añadirle el prefijo `json::`.

>**IMPORTANTE**
>
>El tema `jeedom` está reservado (esto se puede cambiar en la configuración), por lo que no hay que enviar nada más por ese canal que comandos para controlar Jeedom


# Jeedom a través de MQTT

Es posible controlar Jeedom a través de MQTT. A continuación se indican los distintos temas disponibles, partiendo de la base de que el tema raíz es `jeedom` *(a adaptar si has modificado la configuración predeterminada)*:

- `jeedom/cmd/set/#cmd_id#` : permite ejecutar el comando con el identificador `#cmd_id#`. Puedes pasar los parámetros en el mensaje en forma de campos `json` en función del subtipo de comando, por ejemplo:
  - **Por defecto**: sin parámetros.
  - **cursor**: `{slider : 50}`.
  - **mensaje**: `{title : "coucou", message : "salut ca va ?"}`.
  - **color**: `{color : "#96c927"}`.
  - **lista**: `{select : 1}`.
  - **Comandos de información**: puedes enviar directamente un valor o también especificar una fecha de actualización *(opcional)* `{value : "coucou", datetime : "2021-12-12 10:30:00" }`.

- `jeedom/cmd/get/#cmd_id#` : consulta del valor del comando con el ID `#cmd_id#`. Jeedom responderá `jeedom/cmd/value/#cmd_id#` con el valor del comando como mensaje.

- `jeedom/cmd/event/#cmd_id#` : evento relacionado con el comando con el ID `#cmd_id#` con un mensaje que dice: `json` que contiene diversa información, entre la que se incluye el valor del pedido.

# Desinstalar el broker Mosquitto

Hay dos opciones posibles para desinstalar el broker Mosquitto instalado localmente en el equipo:

- **Broker en Docker**: En primer lugar, hay que utilizar el comando **Eliminar** del equipo `mqtt2_mosquitto` procedente del complemento **Docker Management** *(Complementos > Programación > Docker Management)*. A continuación, puedes eliminar este dispositivo por completo.

- **Broker local**: En ese caso, hay que pulsar el botón rojo **Desinstalar Mosquitto** desde la página de configuración general del complemento.


# Descubrimiento automático (discovery)

El complemento puede detectar automáticamente varios tipos de módulos. Para ello, solo tienes que habilitar la detección automática en la página principal del complemento y reiniciar el demonio.

>**IMPORTANTE**
>
>Para los módulos de tipo Tasmota, es imprescindible que la configuración del «full topic» sea `%topic%/%prefix%/`


# Transmitir información entre dos Jeedoms mediante MQTT

## Con asistente

En el Jeedom de origen (el que envía la información), hay que ir a la configuración del complemento y hacer clic en «Información MQTT» en la sección «Transmisión MQTT local»; a continuación, hay que copiar lo que aparece en la ventana que se abre.
En el Jeedom de destino (el que recibe), hay que hacer clic en «Recibir» en la sección «Transmisión MQTT local» y pegar la información copiada anteriormente.


## Manualmente

Gracias al complemento, es posible transmitir comandos entre dos Jeedom (este sistema está destinado a sustituir a Jeelink); a continuación te explicamos cómo configurarlo:

- **En el código fuente de Jeedom hay que**:
  - En la configuración del plugin MQTT Manager, configura el campo «Tema raíz de Jeedom»; por defecto es «jeedom», pero se recomienda asignarle un valor único para cada Jeedom (por ejemplo: «jeedom_salón»).
  - A continuación, puedes marcar la casilla «Transmitir todos los eventos» (siempre en la configuración del complemento MQTT Manager), aunque no es lo más recomendable, ya que esto enviará todos los dispositivos al Jeedom de destino. Lo mejor es ir a los dispositivos que quieras transmitir, acceder a la configuración avanzada del dispositivo (botón situado en la parte superior derecha de la página de configuración del dispositivo) y, a continuación, en «Información adicional», marcar la casilla «Transmitir el dispositivo por MQTT».
- **En el Jeedom de destino hay que**:
  - Sin configurar el plugin MQTT Manager, configura el campo «Tema de Jeedom vinculado» introduciendo el valor del «Tema raíz de Jeedom» del Jeedom de origen. Puedes introducir varios Jeedom de origen separándolos con comas. Atención: hay que tener mucho cuidado aquí, ya que es fundamental que el «Tema raíz de Jeedom» no sea el mismo en todos los Jeedom. Este campo es el identificador único del Jeedom, por lo que es imprescindible que los valores sean diferentes.
  - En «Plugin» -> «Programación» -> «MQTT Manager», asegúrate de activar la detección automática (desactivada por defecto).

A continuación, solo tienes que volver a Jeedom, sin salir de la configuración del complemento, y pulsar «Enviar el descubrimiento».

>**IMPORTANTE**
>
>Esta configuración parte del principio de que los Jeedom están conectados al mismo broker Mosquitto. Si no puedes hacerlo, tendrás que configurar uno de los dos Mosquitto para que envíe los valores de los temas deseados a otro Mosquitto (véase el siguiente capítulo) o utilizar el modo asistido, que lo hará todo por ti.

>**IMPORTANTE**
>
>Si cambias el valor del campo «Plantilla de publicación» (vacío por defecto), la detección automática no creará los comandos correctos; en ese caso, tendrás que adaptar la configuración tú mismo.


# He conectado dos Mosquitto diferentes

>**IMPORTANTE**
>
> Si has utilizado el asistente para la transmisión local, no es necesario que sigas esta parte, ya que Jeedom lo ha hecho todo por ti.

Es posible vincular temas entre varios Mosquitto; esta es la configuración que hay que añadir en Mosquitto. La configuración solo hay que realizarla en uno de los brokers de Mosquitto:

````
connection #NOM_CONNEXION#
address #REMOTE_ADDRESS#:#REMOTE_PORT#
topic # both 0 #LOCAL_TOPIC#/ #REMOTE_TOPIC#/
cleansession true
notifications false
remote_clientid #REMOTE_CLIENT_ID#
remote_username #REMOTE_USERNAME#
remote_password #REMOTE_PASSWORD#
local_username #LOCAL_USERNAME#
local_password #LOCAL_PASSWORD#
start_type automatic
````

Por ejemplo, si quieres enviar desde jeedom_2 dispositivos a jeedom_1 de la siguiente manera:
- jeedom_1:
  - IP: 192.168.1.45
  - tema principal: jeedom_1
  - Tema relacionado: jeedom_2
  - autenticación: jeedom:contraseña_1
- jeedom_2
  - tema principal: jeedom_1
  - autenticación: jeedom:contraseña_2

Esta es la configuración que hay que añadir en jeedom_2 (parámetro mosquito):

````
connection jeedom_1
address 192.168.1.45:1883
topic # both 0 jeedom_2/ jeedom_2/
cleansession true
notifications false
remote_clientid jeedom_2
remote_username jeedom
remote_password password_1
local_username jeedom
local_password password_2
start_type automatic
````

>**NOTA**
>
> - `#NOM_CONNEXION#` : puede ser lo que quieras y no tiene importancia. Por ejemplo, puedes poner nombre_jeedom_fuente-nombre_jeedom_destino
> - `#REMOTE_CLIENT_ID#` : tampoco importa, solo hay que poner una cadena única
> - `#LOCAL_TOPIC#` : nombre del tema local; a menudo será «Tema raíz de Jeedom» del Jeedom local
> - `#REMOTE_TOPIC#` : nombre del tema local; a menudo será «Tema raíz de Jeedom» del Jeedom remoto

>**IMPORTANTE**
>
> En Jeedom, las credenciales (`username` y `password`) están disponibles en la página de configuración del complemento, en «Autenticación», en el siguiente formato: `username`:`password`

# Conectado a Jeedom a través de Internet

>**IMPORTANTE**
>
> Solo debes hacerlo si tus Jeedom no están en la misma red local. Si lo haces con dos Jeedom en la misma red local, tendrás problemas de rendimiento, fiabilidad y pérdidas en caso de corte de Internet (o de mantenimiento de la nube de Jeedom). En resumen, esta configuración debe utilizarse como último recurso.

Para conectar dispositivos Jeedom a través de Internet, existen varias posibilidades: puedes implementar un servidor Mosquitto en un proveedor de alojamiento en la nube o publicar uno de tus servidores Mosquitto en Internet (ten en cuenta la seguridad; en caso de problemas, Jeedom no se hace responsable). O bien, puedes utilizar el servicio en la nube de Jeedom (el único caso que se trata en esta documentación).

>**IMPORTANTE**
>
> El servicio en la nube de Jeedom aún no está disponible para los usuarios; primero debemos asegurarnos de que todas las pruebas de carga y fiabilidad sean satisfactorias.

Utilizar el servicio Jeedom Cloud es muy sencillo: en el Jeedom de origen (el que envía la información), solo tienes que ir a la configuración del complemento y hacer clic en «Enviar» en la sección «Jeedom Cloud»; a continuación, debes anotar el «ID de Jeedom Cloud». A continuación, ve al Jeedom de destino (el que recibe la información) y, en la configuración del complemento, haz clic en «Recibir» e introduce el «ID de la nube» de la fuente (obtenido en el paso anterior).

Ya está, ya has terminado. Ahora solo tienes que marcar en Jeedom Source los dispositivos que quieres transmitir y, a continuación, hacer clic en «Enviar el descubrimiento» en la configuración del complemento de Jeedom Source.

>**IMPORTANTE**
>
> El servicio Jeedom en la nube solo funciona con dispositivos Jeedom vinculados a la misma cuenta de Market; no es posible transmitir información entre dispositivos Jeedom de cuentas de Market diferentes.

# Preguntas frecuentes

>**Tras una actualización de los paquetes del sistema (apt) o una actualización automática, ya no funciona nada**
>
>La actualización del paquete mosquitto restablece por defecto el archivo de servicio y, por lo tanto, mosquitto ya no apunta al archivo de configuración correcto. Para solucionarlo, basta con volver a ejecutar la instalación de mosquitto desde la página de configuración del complemento.
