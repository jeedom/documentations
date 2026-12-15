# Complemento Alexa Smarthome

Para enviar automáticamente los cambios de estado a Alexa, consulta
[Envío automático de informes](state-reporting.md).

Este complemento permite conectar tu Jeedom con Alexa

Puede funcionar a través de un servicio en la nube que ofrece Jeedom.

> **Importante**
>
> El complemento requiere una suscripción a los servicios de voz. Puedes gestionar tu suscripción [aquí](https://www.jeedom.com/market/index.php?v=d&p=profils#services)

> **Importante**
>
> AMAZON exige que tu Jeedom sea accesible a través de HTTPS (el complemento no funciona con HTTP) y cuente con un certificado válido (por lo tanto, no se admiten certificados autofirmados).
>
> Gracias a los Service Pack Power o Ultimate, se puede acceder a tu Jeedom a través de HTTPS.
> Si dispones de un Service Pack Community, debes instalar tú mismo un certificado SSL emitido por una autoridad de certificación (por ejemplo: Let's Encrypt, etc.).

> **Importante**
>
> El complemento no es compatible con dispositivos con doble función (2 salidas, como algunos módulos Z-Wave de Fibaro). Es imprescindible utilizar dos dispositivos virtuales para dividirlo.

# Configuración de la conexión con Alexa

> **IMPORTANTE**
>
> ¡¡¡Es importante seguir los siguientes pasos en el orden indicado!!!

## Configuración de Market

Una vez instalado el complemento, solo tienes que ir a la sección de configuración del complemento y hacer clic en «Enviar la configuración al mercado».

## Configuración de Alexa

Una vez que el servicio esté activo, hay que ir a la aplicación de Alexa o al [página web](https://alexa.amazon.fr/spa/index.html) Ve a la sección de habilidades, busca la habilidad «Jeedom» y actívala; a continuación, te pedirá tus datos de acceso; debes introducir los del Market (atención: introduce tus datos de acceso del Market y no los de tu Jeedom).

> **IMPORTANTE**
>
> Si aparece un mensaje de error indicando que tu contraseña o tu nombre de usuario no son correctos, debes:
> - Comprueba que Amazon Alexa esté activa en la tienda de aplicaciones
> - Si es así, ¿estás seguro de que tus datos de acceso son correctos (atención: hay que respetar las mayúsculas y minúsculas)?
> - Si es así, cambia tu contraseña en el Market y en la configuración del servicio de asistente de voz (página «Perfiles» del Market, pestaña «Mis servicios») y guarda los cambios.

> **IMPORTANTE**
>
>Cualquier cambio en la configuración de los dispositivos transmitidos a Alexa (añadir un dispositivo, eliminar un dispositivo, cambiar el tipo genérico de un comando) requiere necesariamente acceder a «Plugin» -> «Comunicación» -> «Alexa», guardar los cambios y, a continuación, volver a realizar la detección en la aplicación de Alexa.

## Configuración del complemento

El complemento permite enviar dispositivos o escenas a Alexa. Es necesario indicar qué dispositivos o escenas se quieren enviar a Alexa.
En tu Jeedom, ve a Complementos -> Comunicación -> Alexa.

La pestaña que aparece por defecto se refiere a los dispositivos que se van a transmitir: en esta sección hay que seleccionar los dispositivos que se van a transmitir a Alexa, así como el tipo (una categoría para Alexa) del dispositivo (este tipo es diferente de los tipos genéricos de Jeedom que se aplican a los comandos). Para obtener más detalles sobre las categorías de Alexa (véase [aquí](https://developer.amazon.com/fr-FR/docs/alexa/device-apis/alexa-discovery.html#display-categories))

> **IMPORTANTE**
>
> El complemento se basa en los tipos genéricos de Jeedom para los comandos que controlan tu sistema domótico. Por lo tanto, es muy importante configurarlos correctamente. Puedes ver [aquí](https://doc.jeedom.com/es_ES/core/4.2/types) explicaciones sobre los genéricos de tipo

> **IMPORTANTE**
>
> Para los modos se necesitan como MÍNIMO dos; de lo contrario, Amazon rechaza la configuración y nada se sincronizará.

También puedes crear escenas en la pestaña «Escena», con acciones de inicio y fin.

> **IMPORTANTE**
>
> Si no envías ningún dispositivo (no hay ningún «OK» en la lista de dispositivos del complemento de Alexa), Amazon lo considera un error y recupera la última configuración conocida. Por lo tanto, si borras todo y no envías ningún dispositivo, Amazon recuperará la última configuración conocida y, por lo tanto, hará que todo vuelva a aparecer.

# Preguntas frecuentes

>**He leído que el complemento requiere una suscripción, ¿por qué?**
>
> Es bastante sencillo: Jeedom es una solución que no utiliza la nube (es decir, todo está en tu casa; no hay ningún servidor por nuestra parte para tu Jeedom), pero Alexa solo puede enviar solicitudes a un único servidor por cada skill. Por eso nos hemos visto obligados a crear un servidor que reciba todas las solicitudes de Alexa y las reenvíe a tu Jeedom. Por desgracia, este servidor (además del coste de desarrollo y mantenimiento) supone un gasto de alquiler por nuestra parte. Por eso habrá una suscripción para el servicio «Asistente de voz» que cubrirá tanto a Amazon como a Google (no te preocupes por el precio, será mínimo; el objetivo es simplemente amortizar el coste del servidor).

>**¿Para abrir o cerrar las persianas tengo que decir «encender» o «apagar»?**
>
> Es normal que Alexa no sea compatible con dispositivos de tipo «abrir/cerrar» (por motivos de seguridad), por lo que hay que hacerle creer que se trata de una luz. Sin embargo, gracias a las rutinas, puedes decirle «abre» o «cierra».

>**Alexa me dice «el dispositivo no responde», aunque la acción se ha realizado correctamente**
>
> Revisa tus tipos genéricos; Alexa necesita SIN FALTA una respuesta de estado; de lo contrario, te indicará que el dispositivo no responde. Presta atención también al tiempo de respuesta de la acción; si tarda demasiado, aparecerá el mensaje de que el dispositivo no responde.

>**Al conectarme, me aparece un error (pero no se debe a un problema con la contraseña ni con el nombre de usuario)**
>
>Si te aparece un error al vincularte con Jeedom, seguramente se deba a que no has añadido ni transmitido ningún dispositivo antes de realizar la vinculación. Para solucionarlo, ve a Plugins -> Comunicación -> Alexa, marca al menos un dispositivo que quieras transmitir y guarda los cambios (comprueba que el dispositivo esté en «OK»; si está en «NOK», haz clic en «NOK» para ver el motivo o consulta los tipos genéricos en Jeedom). A continuación, vuelve a realizar la asociación.

>**Al añadir los dispositivos, me aparecen mensajes de error**
>
>Solo tienes que hacer clic en el NOK y aparecerá una ventana que te indicará los tipos genéricos que deben figurar en los controles del equipo para que funcione. Puedes ver [aquí](https://doc.jeedom.com/es_ES/concept/generic_type) documentación sobre los tipos genéricos

>**La incorporación de dispositivos o escenas no aparece en la aplicación de Alexa**
>
> Se necesita:
> - He eliminado todos mis dispositivos conectados (verde: OK) desde el complemento de Alexa
> - guardar correctamente
> - «He olvidado» todos mis dispositivos Jeedom visibles en la sección «Hogar conectado» de Alexa.amazon.com (o en la aplicación).
> - En «Plugins» -> «Gestión de plugins», en «Alexa», haz clic en «Enviar la configuración al Market».
> - Realizar una detección desde Alexa
> - entregar los equipos
> - Volver a realizar una detección desde Alexa
