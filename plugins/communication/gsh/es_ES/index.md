# Complemento de Google Smart Home

Este complemento permite:

- utilizar la implementación nativa de Google para la gestión de dispositivos conectados

Puede funcionar de dos maneras:

- Modalidad autónoma: creas las aplicaciones en modo de desarrollo en Google y, a continuación, conectas tu Jeedom al servicio de Google
- Nube: a través de un servicio en la nube proporcionado por Jeedom

> **Importante**
>
> El modo en la nube requiere una suscripción a los servicios de voz (3 meses gratis al comprar el complemento). Puedes gestionar tu suscripción [aquí](https://market.jeedom.com/index.php?v=d&p=profils#services)

> **Importante**
>
> GOOGLE exige que tu Jeedom sea accesible mediante HTTPS (el complemento no funciona con HTTP) y cuente con un certificado válido (por lo tanto, no se admiten certificados autofirmados).
>
> Gracias a los Service Pack Power o Ultimate, se puede acceder a tu Jeedom a través de HTTPS.
> Si dispones de un Service Pack Community, debes instalar tú mismo un certificado SSL emitido por una autoridad de certificación (por ejemplo, Let's Encrypt).

> **Importante**
>
> El complemento no es compatible con dispositivos que tengan funciones duales (2 salidas, como algunos módulos Z-Wave de Fibaro). Es imprescindible utilizar dos dispositivos virtuales para separarlas.

# Modo en la nube

> **IMPORTANTE**
>
> ¡¡¡Es importante seguir los siguientes pasos en el orden indicado!!!

> **IMPORTANTE**
>
> Si aparece un mensaje de error indicando que tu contraseña o tu nombre de usuario no son correctos, debes:
> - Comprueba que Google Home esté activo en el Market.
> - Si es así, ¿estás seguro de que tus datos de acceso son correctos (atención: hay que respetar las mayúsculas y minúsculas)?
> - Si es así, cambia tu contraseña en el Market y en la configuración del servicio de asistente de voz (página de perfil del Market, pestaña «Mis servicios») y guarda los cambios.

Una vez instalado el complemento, solo tienes que ir a la configuración del complemento, seleccionar el modo «Cloud» y hacer clic en «Enviar» (esto enviará los datos de conexión a la API del complemento en el Market).

A continuación, en Jeedom, en Comunicación/Google Smarthome, hay que hacer clic en «Guardar» para enviar la configuración inicial; es necesario que al menos un dispositivo esté en «OK» (de lo contrario, al conectarse a Google Home <-> Jeedom (te dará un error)

A continuación, en la aplicación Google Home, hay que ir a la primera pestaña y hacer clic en «Añadir» (el signo +):

![gsh](../images/gsh29.png)

A continuación, configura un dispositivo:

![gsh](../images/gsh30.png)

En «Funciona con Google»:

![gsh](../images/gsh31.png)

A continuación, en la lista, con el botón de búsqueda (lupa en la esquina superior derecha), busca «Jeedom Smarthome» y haz clic en él:

![gsh](../images/gsh32.png)

Introduce tus datos de acceso a Market (es decir, los de Market, no los de Jeedom).

![gsh](../images/gsh6.png)

En «Plugins» -> «Comunicación» -> «Google Smarthome» puedes configurar tus distintos dispositivos (véase el apartado «Configuración del plugin»).

>**NOTA**
>
>Para pasar del modo autónomo al modo en la nube hay que:
>- En el complemento, cambia a la nube y, a continuación, guarda
>- esperar 24 horas
>- En la aplicación Google Home hay que desvincular «testsmarthome» (tu aplicación independiente)
>- En «Comunicación/Google Smarthome», hay que hacer clic en «Guardar» para enviar tu configuración inicial
>- Vincular Jeedom Smarthome con Google Home


> **IMPORTANTE**
>
>Cualquier cambio en la configuración de los dispositivos conectados a Google Home (añadir un dispositivo, eliminar uno o modificar el tipo genérico de un comando) requiere necesariamente acceder a «Plugin» -> «Comunicación» -> «Google Smart Home» y, a continuación, guardar los cambios.

# Modo autónomo

> **IMPORTANTE**
>
> Dado que Google modifica (muy) a menudo la interfaz, no disponemos de los recursos humanos necesarios para volver a hacer todas las capturas de pantalla cada vez. Por lo tanto, puede haber grandes diferencias entre las capturas y la realidad.

> **IMPORTANTE**
>
> Si has utilizado el modo en la nube, ¡no debes seguir con esta parte bajo ningún concepto! Pasa directamente al capítulo «Configuración del complemento».

> **IMPORTANTE**
>
> El modo autónomo es una «estafa», ya que te obliga a crear una aplicación en Google en modo de desarrollo que solo permite la sincronización durante tres días tras activar el modo de prueba. Por lo tanto, al añadir o modificar dispositivos, hay que reactivar el modo de prueba cada tres días para poder realizar la sincronización. Ojo, estamos hablando específicamente de un cambio en la configuración; si no añades ni modificas ningún dispositivo, no hay que hacer nada, la aplicación funcionará sin límite de tiempo.

> **IMPORTANTE**
>
> Dado que se trata de una aplicación desarrollada por Google, esta puede desactivarla, eliminarla o modificar sus normas en cualquier momento. En tal caso, Jeedom no se hará responsable en absoluto de ningún fallo de funcionamiento.

> **IMPORTANTE**
>
> Para que la aplicación o aplicaciones funcionen, es imprescindible que tu Jeedom utilice el protocolo HTTPS con un certificado válido (si tienes un paquete de servicio, el acceso DNS sirve precisamente para eso).

A modo de recordatorio, el complemento permite:

- utilizar la implementación nativa de Google para la gestión de dispositivos conectados
- Utilizar las interacciones de Jeedom mediante la función «Hablar con...»

Así pues, hay dos aplicaciones de Google: una para la parte de Google Smart Home y otra para la parte de interacción (por supuesto, puedes utilizar solo una de las dos).

## Aplicación Google Smarthome

Vamos [aquí](https://console.actions.google.com) y, a continuación, haz clic en «Añadir/importar proyecto»

![gsh](../images/gsh7.png)

Asigna un nombre al proyecto, cambia el idioma y la región predeterminados y confirma:

![gsh](../images/gsh8.png)

Selecciona «Control doméstico»:

![gsh](../images/gsh9.png)

Haz clic en «Smarthome»:

![gsh](../images/gsh10.png)

Haz clic en «Nombra tu acción de Smart Home»:

![gsh](../images/gsh11.png)

Escribe «test smarthome» y confirma (botón «Save» en la esquina superior derecha):

![gsh](../images/gsh12.png)

A continuación, a la izquierda, haz clic en «Acciones»:

![gsh](../images/gsh13.png)

A continuación, «Añade tu primera acción»:

![gsh](../images/gsh14.png)

Aquí habrá que introducir la URL de destino de Jeedom. Para obtenerla es muy sencillo: en Jeedom, hay que ir a la página de gestión del complemento, seleccionar el modo «Standalone» (y guardar los cambios), y la URL es la que se denomina «Fulfillment URL».

![gsh](../images/gsh15.png)

A continuación, ve a «Vinculación de cuentas» (menú de la izquierda):

![gsh](../images/gsh13.png)

Selecciona «No, solo quiero permitir la creación de cuentas en mi sitio web» y haz clic en «Siguiente»:

![gsh](../images/gsh16.png)


Selecciona «OAuth», luego «Código de autorización» y pulsa «Siguiente»:

![gsh](../images/gsh17.png)

A continuación, rellena los cuatro campos según la página de configuración del complemento y, después, haz clic en «Siguiente»:

![gsh](../images/gsh18.png)

> **NOTA**
>
> Los campos son:
> - el ID del cliente primero
> - y luego el cliente secreto
> - y, a continuación, «URL de autorización» (ten en cuenta que debes seleccionar la de la sección «Smarthome»)
> - y, a continuación, «Token URL» (asegúrate de seleccionar el de la sección «Smarthome»)

Aquí no hay que hacer nada, solo pulsar «Siguiente»:

![gsh](../images/gsh19.png)

Escribe «Toto» y, a continuación, pulsa «Guardar»:

![gsh](../images/gsh20.png)

Ahora hay que configurar la clave API de Homegraph; para ello, ve a [aquí](https://console.developers.google.com/apis/dashboard), y luego, a la derecha, haz clic en «Biblioteca»:

![gsh](../images/gsh21.png)

> **NOTA**
>
> Si no tienes ningún proyecto, tienes que crear uno

Y busca «Homegraph»:

![gsh](../images/gsh22.png)

Haz clic en «homegraphapi», activa la API y haz clic en «Gestionar»:

![gsh](../images/gsh23.png)

Haz clic en el nombre de usuario a la izquierda:

![gsh](../images/gsh24.png)

A continuación, en «Credenciales de API y servicios»:

![gsh](../images/gsh25.png)

Haz clic en «Crear credenciales» y, a continuación, en «Clave API»:

![gsh](../images/gsh26.png)

Copia la clave API generada y pégala en la página de gestión del plugin Google Smarthome, en «Homegraph API Google».

Último paso: hay que introducir el ID del proyecto en Jeedom para gestionar la conexión. Vamos allá [aquí](https://console.actions.google.com) y, a continuación, haz clic en tu proyecto. Copia la URL con el formato «https://console.actions.google.com/u/0/project/monprojet-31023/overview", El ID del proyecto se encuentra entre «project/» y «/overview»; en este ejemplo es «monprojet-31023». Copia este ID en la página de gestión del complemento Google Smarthome, en el campo «ID del proyecto Smarthome».

Ya está, ahora puedes hacer clic con el botón izquierdo en «Acción»:

![gsh](../images/gsh27.png)

A continuación, en la prueba:

![gsh](../images/gsh28.png)

A continuación, en un smartphone **Android** (no funciona en un iPhone), debes conectarte a tu Jeedom a través de **la URL externa** del mismo. A continuación, debes ir a la aplicación «Inicio», luego a «Configurar o añadir», después a «Configurar un dispositivo» y, por último, hacer clic en «Funciona con Google» y, allí, añadir el servicio que has creado anteriormente (empieza por [test]).

## Configuración de JWT

JWT permite notificar automáticamente cualquier cambio en el estado de un dispositivo que se transmita a Google, lo que permite conocer más rápidamente el estado al realizar una consulta a Google Home o en la aplicación de Google Home. Aunque no es obligatorio configurarlo, si marcas la casilla «Notificar el estado», es imprescindible haberlo hecho para que funcione.

Para realizar la configuración hay que

* ir [aquí](https://console.developers.google.com/iam-admin/serviceaccounts); si Google te lo pide, debes seleccionar el proyecto (el que acabas de crear).
* Haz clic en «Crear una cuenta de servicio»
  * Ponle un nombre (puedes poner lo que quieras, pero evita )
  * Copia el correo electrónico que aparece justo debajo y pégalo en la configuración del plugin en Jeedom (campos: Correo electrónico del cliente (JWT))
  * Haz clic en «Crear»
  * Haz clic en «Continuar sin realizar cambios»
  * Haz clic en «Crear una clave»
    * Deja JSON y haz clic en Aceptar
  * Haz clic en «Aceptar»
  * Abre el archivo descargado y copia la parte «private_key» (que empieza por «-----BEGIN PRIVATE KEY-----», incluido, y termina por «-----END PRIVATE KEY-----\n», incluido, sin las comillas) en la configuración del complemento en Jeedom (campos: Clave privada (JWT))

# Configuración del complemento

En tu Jeedom, ve a Plugins -> Comunicación -> Google Smarthome y, en la sección «Equipos», selecciona los equipos que deseas transmitir a Google, así como el tipo de equipo.

![gsh](../images/gsh2.png)

> **IMPORTANTE**
>
> El complemento se basa en los tipos genéricos de Jeedom para los comandos que controlan tu sistema de domótica. Por lo tanto, es muy importante configurarlos correctamente. Puedes ver [aquí](https://doc.jeedom.com/es_ES/core/4.4/types) documentación sobre los genéricos tipo

> **NOTA**
>
> Para el tipo «cámara», es imprescindible que configures la URL de la transmisión (solo hemos probado el protocolo RTSP) para que funcione.
> Cabe señalar que la compatibilidad con las cámaras se encuentra actualmente en fase beta y consume muchísimos recursos

## Equipamiento

En los dispositivos puedes configurar:

* Opciones:
  * Transmitir: envía el dispositivo a Google Home para que pueda controlarlo (atención: la configuración de los genéricos tipo debe estar correcta)
  * Notificar el estado: enviar directamente a Google cualquier información sobre cambios de estado (esto evita que, al solicitar información, Google Home consulte a Jeedom). Véase la sección «Configuración de JWT».
  * Desafío [Ninguno, Código]: si estás en modo código, Google te pedirá un código (el que aparece justo debajo) para cada acción que realices en el dispositivo
* Estado: indica si la transmisión es correcta; si es «NOK», el problema proviene de los tipos genéricos. Si haces clic en «NOK», podrás obtener información sobre los tipos genéricos necesarios.
* Tipo: indica el tipo de equipos
* Nombre de usuario: nombre de usuario del dispositivo; si está vacío, se utiliza el nombre del dispositivo
* Acción:
  * Permite la configuración avanzada del dispositivo para Google Home (depende del tipo que se utilice)
  * Configuración avanzada de los dispositivos: permite acceder a la configuración avanzada de los comandos y, por lo tanto, modificar los tipos genéricos
  * Permite acceder directamente a la página de configuración del equipo

### Tipo

Los tipos de dispositivos son importantes, ya que permiten a Google responder en función de las frases que digas.

> **IMPORTANTE**
>
> Jeedom es compatible con tipos «beta» que aún no están documentados en Google, por lo que pueden funcionar o no en función de las actualizaciones de Google.

> **IMPORTANTE**
>
> El tipo «termostato» solo es totalmente compatible con los dispositivos del complemento «termostato»; de lo contrario, es posible que la gestión de los modos no funcione.
>
> Para gestionar el modo en un termostato de este tipo, hay que:
> - Una información de tipo «otro» que toma como valores «heat», «cool», «off» y «eco», y a la que se le asigna el tipo genérico: Modo del termostato
> - Acciones que realizan los cambios de modo y les asignan el tipo «generic»: Modo del termostato
> - También hay que vincular, en los parámetros del equipo del plugin gsh, la acción al modo correspondiente (sección «Configuración de TemperatureSetting»).

## Guión

También puedes crear escenas en la pestaña «Escenarios», con acciones de entrada y salida.

![gsh](../images/gsh3.png)

> **NOTA**
>
> Para activar un escenario, basta con decir «Activa #nombre del escenario#» o «Desactiva #nombre del escenario#».

> **NOTA**
>
> Al realizar una copia de seguridad, Jeedom solicitará automáticamente una sincronización con Google. Atención: en modo autónomo, si aparece un error (del tipo «Requested entity was not found»), intenta volver a activar la prueba de la aplicación ([aquí](https://console.actions.google.com)) y, a continuación, vuelve a hacer clic en el botón de conexión de la página de configuración del complemento. Comprueba también la configuración (sobre todo la parte de OAuth) de tu aplicación de Google (a veces Google borra los campos).

Ahora solo tienes que asignar los dispositivos a las habitaciones en la aplicación Google Home

# Preguntas frecuentes

>**¿No consigo establecer la conexión en modo nube?**
>
> Hay que comprobar que:
> - Estás conectado a https (si tienes un service pack, utiliza los DNS de Jeedom, que están protegidos de forma predeterminada)
> - ¿Has activado correctamente el Asistente de Google en el Market (página de perfiles, pestaña «Mis servicios» y, a continuación, «Configuración» en la sección «Asistentes de voz»)?
> - Te has suscrito correctamente a la suscripción de servicios de voz y esta sigue siendo válida (requisito obligatorio a partir del 1 de junio de 2019). Puedes comprobarlo en tu página de perfil del Market, en la pestaña «Mis servicios».
> - En «Plugins» -> «Comunicación» -> «Google Smarthome», hay que seleccionar «transmitir» para los dispositivos, indicar correctamente el tipo y, por último, guardar.
> - cómo utilizar correctamente tus datos de acceso a Market
> - Si utilizas un certificado de Let’s Encrypt, no olvides incluir el certificado raíz y el certificado intermedio en la cadena de certificación.
> - sin el módulo «OK» (es obligatorio incluirlo; de lo contrario, Google no permite establecer el enlace)
> - Si estás en tu propio dominio y tienes problemas para resolver el nombre de dominio en IP, no tengo ni idea de por qué. Por parte de Jeedom, los DNS son los que proporciona por defecto OVH (de todos modos, no tenemos control sobre ellos). Incluso he tenido el caso de un usuario que tenía el DNS en OVH y, sin embargo, era imposible resolverlo en nuestros equipos…
> - Hay un problema con el teléfono: en algunas marcas, el navegador o bien no está actualizado o bien no es Chrome por defecto, y eso dificulta la conexión.
> - Si sigues teniendo problemas a pesar de todo, intenta enviar solo un módulo, por ejemplo, uno de iluminación.


>**¿Qué comandos se pueden utilizar?**
>
>Los comandos de voz (así como las respuestas) los gestiona exclusivamente Google, así que aquí está la [documentación](https://support.google.com/googlehome/answer/7073578?hl=fr)

>**El asistente me pide que asigne las habitaciones, pero no sé a qué corresponde cada dispositivo.**
>
>Sí, el asistente no muestra el nombre real del dispositivo, solo el apodo. Por lo tanto, hay que salir del asistente y volver a la página de inicio del control doméstico. Allí, al hacer clic en el dispositivo, aparecerá su nombre y podrás asignarlo a una habitación.

>**¿Por qué hay que asignar habitaciones a cada dispositivo?**
>
>Como Google no permite hacerlo a través de la API, es imprescindible que lo hagas manualmente.

>**Me aparece el mensaje de error «OpenSSL unable to sign data»**
>
>Debes haber marcado la casilla «Enviar el estado» (en la configuración avanzada, el botón verde con la rueda dentada) sin haber realizado la configuración de JWT

>**Me aparece el mensaje de error «No se encuentra el recurso 404» al guardar**
>
>No te preocupes, todo está bien guardado; simplemente no se ha realizado la sincronización automática. Para llevarla a cabo, dile a tu asistente: «Sincronizar mis dispositivos». Para intentar solucionar este problema:
> Ve a la página siguiente [aquí](https://console.cloud.google.com/cloud-resource-manager). En esta página verás la lista de todos los proyectos, incluso aquellos que no aparecen en la página de Google Actions. Elimina todos los proyectos que no utilices.
> A continuación, vuelve a seguir el tutorial desde el paso «Configurar la clave API de Homegraph» (activación, generación de la clave, desvincular Jeedom de tu cuenta de Google y volver a vincularlo).


>**Si aparece un error de enlace o no se puede actualizar el parámetro, comprueba tu conexión en modo nube**
>
>En Jeedom, en el complemento, hay que añadir dispositivos, guardar los cambios y volver a vincular Jeedom Smarthome en la aplicación Google Home. Atención: también hay problemas con la aplicación Google Home, por lo que hay que vaciar su caché para que la conexión funcione.

>**Me aparece el error «Al parecer, Jeedom Smart Home no está disponible en este momento» o «Lo siento, no puedo establecer la conexión con Jeedom Smart Home».**
>
>Intenta desvincular y volver a vincular la aplicación Google Smart Home. Asegúrate de utilizar la aplicación oficial y no una aplicación [TEST] si antes has utilizado el modo autónomo. Si el problema persiste, comprueba (especialmente en una escena) que el tiempo de ejecución sea inferior a 2 s (el máximo permitido por Google).

>**Al añadir los dispositivos, me aparecen mensajes de error**
>
>Solo tienes que hacer clic en el NOK y aparecerá una ventana que te indicará los tipos de mandos genéricos que debes utilizar en los controles del equipo para que funcione. Puedes ver [aquí](https://doc.jeedom.com/es_ES/concept/generic_type) documentación sobre los tipos genéricos

>**No funciona el cambio de velocidad de un ventilador**
>
>Tras analizarlo, se ha comprobado que Google no envía ninguna orden cuando se realiza una acción relacionada con la velocidad. Por lo tanto, hay que esperar a que Google lo corrija.

>**Me aparece un error 404 al vincularlo con Google Home**
>
>Se trata de un error en la aplicación Google Home. Para solucionarlo, puedes intentar borrar la caché de la aplicación Google Home o, al iniciar sesión, puedes pedirle que abra la página de inicio de sesión en el navegador en lugar de en la aplicación Google Home.
