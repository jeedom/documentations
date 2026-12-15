# Edisio

Complemento que permite utilizar el protocolo Edisio con Jeedom

# Configuración

El complemento edisio permite comunicarse con todos los dispositivos compatibles con el módulo USB de edisio.

## Configuración del complemento

Una vez descargado el complemento, solo tienes que activarlo y configurar el puerto en «auto». Tras guardar los cambios, el servicio debería iniciarse. El complemento ya viene configurado por defecto, por lo que no tienes que hacer nada más. No obstante, puedes modificar esta configuración. A continuación te mostramos los detalles (algunos parámetros solo son visibles en modo experto):

![edisio1](../images/edisio1.JPG)

-   **Dependencias**: en esta sección se muestra el estado de las dependencias; si no están correctas, puedes iniciarlas manualmente o esperar 5 minutos, y Jeedom las iniciará por sí mismo.
-   **Demonio**: esta sección te muestra el estado del demonio (tanto en modo local como remoto); si no está en orden, puedes iniciarlo manualmente o esperar 5 minutos, y Jeedom lo iniciará por sí solo.
-   **Configuración**: esta sección permite configurar los parámetros generales del complemento.
    -   *Excluir los siguientes ID*: permite proporcionar una lista de identificadores de Edisio a Jeedom para que este no cree los dispositivos correspondientes. Los identificadores deben estar separados por espacios. Ejemplo: «1356AD87 DB54AF».
-   **Demonio local**: parámetros de configuración local (o remota, según el título) del demonio.
    -   *Puerto edisio*: el puerto USB al que está conectada tu interfaz edisio.
        > **Consejo**
>
        > Si no sabes qué puerto USB se utiliza, puedes seleccionar simplemente «Auto».
    -   *Puerto interno (modificación peligrosa, debe tener el mismo valor en todos los Jeedom remotos edisio)*: permite modificar el puerto de comunicación interno del demonio.

> **Importante**
>
> No lo cambies a menos que sepas lo que estás haciendo.

Para iniciar el demonio en modo de depuración, basta con activar el modo de depuración en la configuración de los registros del complemento, guardar los cambios y reiniciar el demonio.

> **Importante**
>
> En este modo, el demonio es muy «hablador». Una vez finalizada la depuración, ¡no olvides hacer clic en «Reiniciar» para salir del modo de depuración!

## Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos edisio desde el menú del complemento:

![edisio10](../images/edisio10.JPG)

Así es como se ve la página del plugin Edisio (aquí ya con cuatro dispositivos):

![edisio2](../images/edisio2.JPG)

> **Consejo**
>
> Al igual que en muchos otros lugares de Jeedom, al colocar el ratón en el extremo izquierdo aparece un menú de acceso rápido (puedes configurarlo en tu perfil para que esté siempre visible).

Aquí encontrarás:

-   un botón para crear un dispositivo manualmente
-   un botón para activar el modo de inclusión
-   un botón para mostrar la configuración del complemento
-   un botón que te muestra el estado de todos tus dispositivos Edisio
-   Por último, más abajo encontrarás la lista de tus dispositivos

Al hacer clic en cualquiera de ellos, aparecerá lo siguiente:

![edisio3](../images/edisio3.JPG)

Aquí encontrarás toda la configuración de tu equipo:

-   Nombre del dispositivo edisio: nombre de tu dispositivo edisio
-   ID: el identificador de tu sensor (no lo modifiques a menos que sepas lo que estás haciendo)
-   Activar: permite poner en funcionamiento tu equipo
-   Visible: lo muestra en el panel de control
-   Objeto principal: indica el objeto principal al que pertenece el equipo
-   Categoría: las categorías del equipo (puede pertenecer a varias categorías)
-   No comprobar la batería: indica a Jeedom que no te avise si el dispositivo envía un mensaje de batería baja (algunos módulos no gestionan correctamente esta información y generan falsas alertas)
-   Tiempo máximo permitido entre dos mensajes (min): el tiempo máximo permitido entre dos mensajes antes de que Jeedom declare que el dispositivo ha entrado en «timeout». Atención: este parámetro requiere que se haya configurado la opción «Forzar la repetición de los mensajes cada (min)» y debe ser superior a ese valor.
-   Comentario: te permite añadir comentarios sobre el equipo (p. ej.: pila cambiada el XX/XX/XXXX)
-   Equipo: permite definir el modelo de tu equipo (solo hay que configurarlo si se crea un equipo manualmente; si se hace de forma automática, Jeedom configura este campo por sí solo)
-   Creación: te indica la fecha de creación del equipo
-   Comunicación: te indica la fecha de la última comunicación con el dispositivo (puede estar en blanco en el caso de un enchufe, por ejemplo)
-   Batería: nivel de batería del equipo
-   Estado: estado del equipo (puede ser, por ejemplo, un tiempo de espera)

A continuación encontrarás la lista de comandos:

-   el nombre que aparece en el panel de control
-   el tipo y el subtipo
-   la clave de la información, si se trata de un dato, o bien el código hexadecimal que hay que enviar cuando se trata de una acción. Las configuraciones permiten rellenar estos campos automáticamente (hay que crear el dispositivo, elegir la configuración y, a continuación, guardar).
-   «Valor de retorno de estado» y «Duración antes del retorno de estado»: permiten indicar a Jeedom que, tras un cambio en la información, su valor debe volver a Y, X minutos después del cambio. Ejemplo: en el caso de un detector de presencia que solo emite una señal cuando detecta presencia, resulta útil establecer, por ejemplo, 0 como valor y 4 como duración, de modo que, 4 minutos después de detectar un movimiento (y si no se han producido más desde entonces), Jeedom restablezca el valor de la información a 0 (ya no se detecta movimiento).
-   registrar en el historial: permite registrar los datos en el historial
-   Mostrar: permite mostrar los datos en el panel de control
-   evento: en el caso de Edisio, esta casilla debe estar siempre marcada, ya que no se puede consultar un módulo Edisio
-   unidad: unidad de datos (puede estar vacía)
-   mín./máx.: límites del dato (pueden estar vacíos)
-   configuración avanzada (ruedecillas dentadas): permite mostrar la configuración avanzada del control (método de registro histórico, widget…​)
-   Probar: permite probar el comando
-   eliminar (signo -): permite eliminar el comando

## Intervención en los equipos de Edisio

En la parte superior de la página de configuración del equipo, hay tres botones que permiten activar determinadas opciones:

-   Duplicar: permite duplicar el equipo
-   configurar (ruedecillas dentadas): el mismo principio que para los mandos; permite una configuración avanzada del equipo

## Inclusión de un equipo Edisio

Añadir un dispositivo Edisio es muy sencillo: solo hay que pasar al modo de inclusión y esperar a que el dispositivo envíe un mensaje; cuando lo haga, Jeedom te indicará que ha incluido un nuevo dispositivo y lo creará automáticamente.

# Lista de módulos compatibles

Aquí encontrarás la lista de módulos compatibles [aquí](https://doc.jeedom.com/es_ES/edisio/equipement.compatible)
