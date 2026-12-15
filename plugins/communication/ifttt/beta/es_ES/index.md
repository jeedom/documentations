# Complemento IFTTT

Este complemento permite enviar un evento a IFTTT.

# Configuración del plugin

Una vez descargado el complemento, solo hay que activarlo, ya que no requiere ninguna otra configuración.

![ifttt7](../images/ifttt7.PNG)

# Configuración del equipo

Se puede acceder a la configuración de los dispositivos IFTTT desde el menú «Plugins»:

![ifttt8](../images/ifttt8.PNG)

Así es como se ve la página del complemento IFTTT (*con un dispositivo ya añadido*):

![ifttt9](../images/ifttt9.PNG)

Al hacer clic en cualquiera de ellos, aparecerá lo siguiente:

![ifttt10](../images/ifttt10.PNG)

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del dispositivo**: nombre de tu dispositivo IFTTT.
-   **Activar**: permite poner en funcionamiento tu equipo.
-   **Visible**: lo muestra en el panel de control.
-   **Clave**: clave de IFTTT que encontrarás en la configuración del servicio Webhooks (que sustituye a Channel Maker).

A continuación encontrarás la configuración de los mandos:

-   **Nombre**: nombre del comando.
-   **Tipo**: Tipo de comando.
-   **Evento**: nombre del evento configurado en IFTTT.
-   **Valor**: valor que se debe enviar a IFTTT. Existen tres posibilidades en función del subtipo; puedes utilizar las etiquetas: ``#color#, #slider#, #message#, #title#``.
-   **Configuración avanzada** *(ruedecillas dentadas)*: permite mostrar la configuración avanzada del control (método de registro histórico, widget…).
-   **Probar**: permite probar el comando.
-   **Eliminar** *(signo -)*: permite eliminar el comando.

# Creación de una cuenta en IFTTT

Crea una cuenta en IFTTT si aún no lo has hecho, entrando en [IFTTT](https://ifttt.com) :

![ifttt1](../images/ifttt1.png)

Introduce tu dirección de correo electrónico y tu nombre de usuario, y crea una cuenta:

![ifttt2](../images/ifttt2.PNG)

Una pequeña guía te explicará las posibilidades; una vez que la hayas terminado, haz clic en la esquina superior derecha en **Buscar**:

![ifttt3](../images/ifttt3.PNG)

A continuación, escribe «webhooks» en el campo de búsqueda y haz clic en «webhooks»:

![ifttt4](../images/ifttt4.PNG)

A continuación, en **Connect**:

![ifttt5](../images/ifttt5.png)

En esta página debes recuperar tu clave:

![ifttt6](../images/ifttt6.png)

Debes copiar esta clave en el campo **Clave** de tu dispositivo en Jeedom:

![ifttt11](../images/ifttt11.PNG)

# Creación de tu primer «applet»

Para ello, nada más sencillo: en IFTTT, haz clic en **Mis applets** y, a continuación, en **Nuevo applet**:

![ifttt12](../images/ifttt12.png)

A continuación, haz clic en **Crear una receta**:

![ifttt13](../images/ifttt13.PNG)

Haz clic en **+esto**:

![ifttt14](../images/ifttt14.png)

A continuación, busca «Webhooks» y haz clic en él:

![ifttt15](../images/ifttt15.png)

Haz clic en **Realizar una solicitud web**:

![ifttt16](../images/ifttt16.png)

Asigna un nombre a tu «Evento». Ten en cuenta que este debe coincidir con el nombre del evento en el comando de Jeedom, por lo que es importante que lo recuerdes bien.
Confirma haciendo clic en **Crear activador**:

![ifttt17](../images/ifttt17.png)

A continuación, haz clic en **+that**:

![ifttt18](../images/ifttt18.png)

Ahora te toca a ti; a modo de ejemplo, voy a enviar una notificación a mi móvil (para ello, primero hay que tener instalada la aplicación IFTTT), así que hago clic en **Notificaciones**:

![ifttt19](../images/ifttt19.png)

Confirma haciendo clic en **Enviar una notificación** (puede variar en función de los canales):

![ifttt20](../images/ifttt20.png)

A continuación, hay que escribir el mensaje de la notificación; existen varias etiquetas (ingredientes) posibles:

-   **EventName**: nombre del evento, en este caso «weather».
-   **Value1**: valor 1 enviado al canal; esto se configura en el comando de Jeedom.
-   **Value2**: valor 2 enviado al canal; esto se configura en el comando de Jeedom.
-   **Value3**: valor 3 enviado al canal; esto se configura en el comando de Jeedom.
-   **OccurredAt**: fecha en la que se produjo el evento.

Así es como queda aquí (quiero recibir una notificación sobre el tiempo que hace ahora mismo en mi casa); confirma haciendo clic en **Create Action**:

![ifttt21](../images/ifttt21.png)

Ponle un nombre a tu applet (receta) y confirma haciendo clic en **Create Recipe**:

![ifttt22](../images/ifttt22.PNG)

Ya está, has creado tu «applet» en IFTTT:

![ifttt23](../images/ifttt23.PNG)

Ahora solo queda crear el comando en Jeedom, es bastante sencillo:

![ifttt24](../images/ifttt24.PNG)

Nada especial, solo hay que introducir el nombre del evento de IFTTT en Jeedom y, a continuación, introducir los valores que se van a enviar a IFTTT. En nuestro ejemplo, las condiciones meteorológicas en el ingrediente ``value1``.

> **CONSEJO**
>
> En Jeedom, si realizas un comando del subtipo «mensaje», por ejemplo, puedes introducir la etiqueta ``#message#`` en uno o varios campos «Valor». De este modo, en tu escenario, el valor del mensaje se transmitirá a IFTTT. Lo mismo se puede hacer con ``#title#``, ``#color#`` o ``#slider#``.

# Envío de información desde IFTTT a Jeedom

También es posible hacerlo al revés, es decir, enviar información desde IFTTT a Jeedom.
A continuación te explicamos cómo, por ejemplo, enviar una notificación cuando el teléfono entre en una zona determinada. Lo primero que hay que hacer es crear un nuevo applet:

![ifttt25](../images/ifttt25.png)

A continuación, haz clic en el **+esto**:

![ifttt26](../images/ifttt26.png)

Selecciona **Ubicación**:

![ifttt27](../images/ifttt27.png)

Elige tu activador (en este caso, voy a elegir «cuando se entra en una zona»):

![ifttt28](../images/ifttt28.png)

Selecciona tu zona y, a continuación, haz clic en **Crear activador**:

![ifttt29](../images/ifttt29.png)

Haz clic en **+eso**:

![ifttt30](../images/ifttt30.png)

Busca «Webhooks» y haz clic en él:

![ifttt31](../images/ifttt31.png)

Haz clic en **Realizar una solicitud web**:

![ifttt32](../images/ifttt32.png)

En Jeedom, en tu configuración de IFTTT, crea un comando de tipo «info/otro» (o binario si solo quieres saber si estás en la zona), de esta manera:

![ifttt33](../images/ifttt33.PNG)

Muy importante: recuperar el ID del pedido (aquí ``5369``).

A continuación, volvemos a IFTTT y, en nuestros webhooks, le indicamos la URL a la que debe dirigirse. Este es el paso más complicado: encontrar tu URL de acceso externo:

-   Si utilizas el DNS de Jeedom, entonces es: ``https://XXXXX.dns.jeedom.com/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Atención: si tienes una dirección que termina en /jeedom, no olvides añadirla antes de /core.
-   Si tienes tu propio DNS, la URL tendrá el siguiente formato: ``http://\#VOTRE\_DNS\#/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Atención, si tiene una dirección en / jeedom, debe recordar agregarla antes de / core

Acuérdate de sustituir:

-   ``#APIKEY#`` : mediante tu clave API de JEEDOM (la encontrarás en Ajustes → Sistema → Configuración → API).
-   ``#IDCMD#`` : mediante el número de referencia de tu pedido creado anteriormente.
-   ``#VALEUR#`` : mediante el valor que quieras asignar a tu comando. Ten en cuenta que aquí los espacios deben sustituirse por %20 (y es mejor evitar los caracteres especiales; por ejemplo: ``Hors%20zone``).

Esto es lo que sale:

![ifttt34](../images/ifttt34.png)

Asegúrate de establecer el método en «Get» y, a continuación, haz clic en **Crear acción**.

Ponle un título a tu applet y, a continuación, haz clic en **Crear acción**. Y ya está: en cuanto entres en la zona, Jeedom recibirá una notificación.

> **IMPORTANTE**
>
> También debe hacer una receta para abandonar el área, de lo contrario, Jeedom no
> no recibirá ninguna notificación al salir de la zona.

> **NOTA**
>
> Para obtener la URL del webhook en IFTTT, hay que ir a [aquí](https://ifttt.com/maker_webhooks) y, a continuación, haz clic en «documentación»
