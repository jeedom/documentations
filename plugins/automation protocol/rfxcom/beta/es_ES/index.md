# Complemento RFXcom

Complemento que permite utilizar una llave RFXcom con Jeedom. Este complemento funciona tanto de forma local como remota (con el complemento Jeedom Link).

El complemento RFXcom permite comunicarse con todos los dispositivos compatibles con el módulo RFXCOM USB. Entre estos dispositivos se encuentran las siguientes marcas: Oregon, LaCross, Chacon, X10, DI-O, Blyss, etc.

# Configuración del complemento

Una vez instalado el complemento, solo tienes que activarlo y configurar el puerto en «auto»; tras guardar los cambios, el demonio debería iniciarse. El complemento ya viene configurado por defecto, por lo que no tienes que hacer nada más. No obstante, puedes modificar esta configuración. A continuación se detallan los parámetros:

-   **Dependencias**: en esta sección se muestra el estado de las dependencias; si no están correctas, puedes iniciarlas manualmente o esperar 5 minutos, y Jeedom las iniciará por sí mismo.
-   **Demonio**: esta sección te muestra el estado del demonio; si no está en orden, puedes iniciarlo manualmente o esperar 5 minutos, y Jeedom lo iniciará por sí solo.
-   **Configuración**: esta sección permite configurar los parámetros generales del complemento.
    -   *Excluir los siguientes ID*: permite proporcionar una lista de identificadores RFXcom a Jeedom para que este no cree los dispositivos correspondientes. Los identificadores deben estar separados por espacios. Ejemplo: «1356AD87 DB54AF».
-   **Demonio**: parámetros de configuración del demonio.
    -   *Puerto RFXcom*: el puerto USB al que está conectada tu interfaz RFXcom.
        > **Consejo**
>
        > Si no sabes qué puerto USB se utiliza, puedes indicar simplemente «Auto». Pero ten en cuenta que algunos módulos pueden entrar en conflicto con la detección automática (tipo Téléinfo) y la selección automática no funcionará.

    -   *Velocidad de comunicación*: velocidad de comunicación del
puerto RFXcom.

        > **Consejo**
>
        > Déjalo en el valor por defecto, a menos que utilices un modelo antiguo de controlador.

    -   \_Puerto interno (modificación peligrosa: permite cambiar el puerto de comunicación interno del demonio).
        > **Importante**
>
        > No lo cambies a menos que sepas lo que estás haciendo.

-   *Protocolos*: permite seleccionar los protocolos activos de la interfaz RFXcom.

    > **Importante**
>
    > No los actives todos, ya que algunos son incompatibles entre sí; aquí tienes la tabla de compatibilidad:

Para iniciar el demonio en modo de depuración, basta con activar el modo de depuración en la configuración de los registros del complemento, guardar los cambios y reiniciar el demonio.

> **Importante**
>
> En este modo, el demonio es muy «hablador». Una vez finalizada la depuración, ¡no olvides hacer clic en «Reiniciar» para salir del modo de depuración!

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos RFXcom desde el menú «Plugins» y, a continuación, «Protocolo de domótica». Aquí encontrarás:

-   un botón para crear un dispositivo manualmente
-   un botón para pasar al modo de inclusión
-   un botón para mostrar la configuración del complemento
-   un botón que te muestra el estado de todos tus dispositivos RFXcom
-   Por último, más abajo encontrarás la lista de tus dispositivos

Al hacer clic en uno de tus dispositivos, accederás a la página de configuración del mismo, que incluye dos pestañas: «Dispositivo» y «Comandos».

-   **Pestaña «Equipamiento»**:
-   **Nombre del dispositivo RFXcom**: nombre de tu dispositivo RFXcom
-   **ID**: el ID de tu sensor (no lo modifiques a menos que sepas lo que estás haciendo)
-   **Activar**: permite poner en funcionamiento tu equipo
-   **Visible**: lo muestra en el panel de control
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo
-   **Categoría**: las categorías del equipo (puede pertenecer a varias categorías)
-   **No comprobar la batería**: indica a Jeedom que no te avise si el dispositivo envía un mensaje de batería baja (algunos módulos no gestionan correctamente esta información y generan falsas alertas)
-   **Tiempo máximo permitido entre dos mensajes (min)**: el tiempo máximo permitido entre dos mensajes antes de que Jeedom declare que el dispositivo ha entrado en «timeout».
-   **Recuperar el ID (cambio de pila)**: el RFXcom tiene la particularidad de cambiar el ID del sensor al cambiar la pila; Jeedom ofrece un asistente para facilitar la operación. Debes:
    -   Cambiar la pila de tu sensor
    -   espera a que se cree en Jeedom y ve a la nueva sonda creada
    -   pulsa el botón «Recuperar ID (cambio de pila)»
    -   En la ventana, en el menú desplegable, selecciona el sensor antiguo,
    -   Confirmar
-   **Equipo**: permite definir el modelo de tu equipo (solo hay que configurarlo cuando se crea un equipo manualmente; si se hace de forma automática, Jeedom configura este campo por sí solo)
-   **Creación**: te indica la fecha de creación del equipo
-   **Comunicación**: te indica la fecha de la última comunicación con el dispositivo (puede estar en blanco en el caso de un enchufe, por ejemplo)
-   **Batería**: nivel de batería del equipo
-   **Estado**: estado del equipo (puede ser, por ejemplo, «timeout»)
-   **Pestaña «Comandos»**:
  -   el nombre que aparece en el panel de control
  -   el tipo y el subtipo
  -   la clave de la información, si se trata de un dato, o bien el código hexadecimal que hay que enviar cuando se trata de una acción. Las configuraciones permiten rellenar estos campos automáticamente (hay que crear el dispositivo, elegir la configuración y, a continuación, guardar).
  -   El grupo permite una gestión sencilla de los dispositivos compatibles con el concepto de grupo. Sustituye la etiqueta \#GROUP\# en la cadena hexadecimal al ejecutar el comando
  -   «Valor de retorno de estado» y «Duración antes del retorno de estado»: permiten indicar a Jeedom que, tras un cambio en la información, su valor debe volver a Y, X minutos después del cambio. Ejemplo: en el caso de un detector de presencia que solo emite una señal cuando detecta presencia, resulta útil establecer, por ejemplo, 0 como valor y 4 como duración, de modo que, 4 minutos después de detectar un movimiento (y si no se han producido más desde entonces), Jeedom restablezca el valor de la información a 0 (ya no se detecta movimiento).
  -   registrar en el historial: permite registrar los datos en el historial
  -   Mostrar: permite mostrar los datos en el panel de control
  -   evento: en el caso de RFXcom, esta casilla debe estar siempre marcada, ya que no es posible consultar un módulo RFXcom
  -   unidad: unidad de datos (puede estar vacía)
  -   mín./máx.: límites del dato (pueden estar vacíos)
  -   configuración avanzada (ruedecillas dentadas): permite mostrar la configuración avanzada del control (método de registro histórico, widget…​)
  -   Probar: permite probar el comando
  -   eliminar (signo -): permite eliminar el comando

# Operaciones con los equipos RFXcom

En la parte superior de la página de configuración del equipo, hay tres botones que permiten activar determinadas opciones:

-   Duplicar: permite duplicar el equipo
-   Configuración avanzada: el mismo principio que para los controles; permite una configuración avanzada del equipo
-   Eliminar: Elimina tu equipo
-   Guardar: guarda tu configuración y los posibles cambios realizados

# Incorporación de un dispositivo RFXcom

Añadir un dispositivo RFXcom es muy sencillo: solo hay que pasar al modo de inclusión y esperar a que el dispositivo envíe un mensaje; cuando lo haga, Jeedom te indicará que ha incluido un nuevo dispositivo y lo creará automáticamente.

## Compatibilidad

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=rfxcom) la lista de módulos compatibles con el complemento

# Añadir un enchufe

Este procedimiento es válido para enchufes, receptores de iluminación, etc. Ve al menú «Plugins», luego a «Protocolo de domótica» y, por último, a «RFXcom».

Haz clic en «Añadir» para añadir un módulo, asigna un nombre al módulo y haz clic en «Aceptar».

Selecciona «Toma de corriente - Predeterminada» en «Equipos» y, a continuación, haz clic en «Guardar».

-   Ve a la pestaña «Comandos»
-   Pon tu módulo o enchufe en modo de aprendizaje. (Pulsa el botón de aprendizaje de tu módulo o enchufe. Algunos enchufes no tienen botón; en ese caso, basta con desenchufarlo y volver a enchufarlo; durante los tres primeros segundos tras la conexión, el enchufe estará en modo de aprendizaje).
-   Haz clic en «Probar» junto a un comando.
-   Si la conexión se ha realizado correctamente, puedes hacer clic en «Guardar»; de lo contrario, puedes volver a realizar este paso.

Tu módulo o enchufe ya está conectado a JEEDOM; no olvides activarlo y hacerlo visible para que aparezca en el panel de control.

# Añadir una persiana Somfy

Desde el lanzamiento del nuevo módulo RFXcom RFXtrx433E, ahora es posible controlar los dispositivos Somfy RTS (RFY/RFU) desde Jeedom. (Que es compatible con este módulo a través del complemento RFXcom)

Para añadir un nuevo dispositivo, ve al menú Complementos &gt; Protocolo de domótica &gt; RFXcom

Haz clic en el botón «+Añadir» y asigna un nombre a tu dispositivo. Por ejemplo: «Persiana de la terraza acristalada».

Accede al nuevo «Périphérique» creado y, en el menú desplegable «Equipamiento», selecciona «0x1A: Somfy RTS Velux» para una Velux o «0x1A: Somfy RTS Motor» para cualquier otro tipo de actuador RTS; aprovecha para asignarle un objeto principal y una categoría si lo deseas y haz clic en «Guardar».

Los comandos necesarios para controlar la persiana enrollable se generan automáticamente. Ahora solo queda emparejar la persiana con este dispositivo Jeedom. Para ello, pulsa el botón de emparejamiento del mando a distancia de la persiana que quieras controlar durante 2 o 3 segundos, hasta que la persiana haga un ligero movimiento de ida y vuelta.

Una vez que la persiana haya indicado que está a la espera de una orden para el emparejamiento, haz clic en el botón «Probar» correspondiente a la orden «Programa» en Jeedom.

Para confirmar que se ha aprendido el nuevo comando, la persiana volverá a realizar un breve movimiento de ida y vuelta.

Para probarlo ahora mismo, puedes hacer clic en los botones «Probar» correspondientes a los comandos «Subir», «Bajar» y «Parar». El botón «My» corresponde al comando «Parar».

Activa y haz visible el dispositivo marcando las casillas correspondientes para poder verlo y utilizarlo en el panel de control.

Ahora puedes controlar tu persiana Somfy RTS con Jeedom.

# Preguntas frecuentes

>**Simular/reconocer un mando a distancia RFXCOM chino (sin codificar).**
>
>   **Programación de mandos a distancia chinos con código en Jeedom**
>
>En el plugin RFXCom → Gestión de protocolos RFXCom:
>
>-   NO marques la casilla «Undecoded»
>-   Marcar Lightning4
>
>Para recuperar los códigos del mando a distancia: pon el nivel de registro en modo de depuración y reinicia el demonio. A continuación, en «Análisis» -> «Registro» y luego en «rfxcom», recupera los ID pulsando las teclas
>teclas de los mandos a distancia que se parecen a Mensaje: 0913004C410A24015970, subtipo = ARC, Id = 400A24 …​ Ejemplo «Mensajes»
>de un mando a distancia de 4 teclas: 0913006D410A21015E70 0913006E410A22015970 0913006F410A24015970 09130070410A28015970
>
>Para simular que se pulsa el comando (emisión), hay que seleccionar un dispositivo del tipo «Lightning4 (13) Predeterminado». A continuación, hay que añadir un comando del tipo Acción / Predeterminado e introducir el valor «Mensaje» en el ID de software (del tipo 0913006D410A21015E70). El botón «Probar» permite comprobar que todo funciona correctamente.
>
>Para la recepción, es imprescindible utilizar el comando generado automáticamente por Jeedom (uno por tecla) con el valor Id = 400A24 en el campo ID situado en la parte superior izquierda, seleccionando al mismo tiempo un dispositivo de tipo «Lightning4 (13) Defaut». Esta es la información «Pulse» que se recibe cada vez que se pulsa el mando a distancia y que, por lo tanto, permite activar eventos en Jeedom.

>**Módulo de relé chino ak-rk01-12 controlado desde Jeedom**
>
>Para controlar un relé desde Jeedom en tiempo real: coloca el puente en la posición 1-2 (lado del LED rojo y los 3 bornes) para activar el modo Latch con los comandos ON y OFF desincronizados. En Jeedom, crea un comando ON con el valor 09130038410B20015C70 (lo importante es la cadena del medio: 410B20 para ON y 410B21 para OFF). Es posible variar los códigos con las cuatro primeras letras «410B», pero hay que mantener los finales «20» y «21» para los comandos ON y OFF. También se puede colocar el puente en la posición 2-3 y utilizar solo el primer comando para invertir el estado ON/OFF cada vez que se envía el comando.

>**No veo el puerto USB del rfxcom**
>
>Comprueba que no tengas instalado brltty (`sudo apt-get remove brltty` (para eliminarlo)


>**Al cabo de unas horas o días, dejo de recibir actualizaciones de mis sensores; reiniciar el demonio soluciona el problema**
>
>Comprueba tu cable USB (un cable USB defectuoso suele provocar este tipo de problemas; además, no debe ser demasiado largo) y comprueba también la fuente de alimentación; se recomienda encarecidamente utilizar un concentrador USB

>**Me aparece un mensaje que indica que el puerto no existe**
>
>Comprueba que el puerto esté bien configurado y que la configuración se haya guardado (hay que guardar los cambios; de lo contrario, no se aplicarán).

>**No se detectan mis sensores**
>
>Asegúrate de haber marcado correctamente la casilla para la creación automática de dispositivos. Comprueba que el demonio se haya iniciado correctamente. También es posible reiniciar el demonio en modo de depuración para comprobar si recibe correctamente los mensajes de los sensores. Comprueba asimismo que estén activados los protocolos correctos (ten cuidado de no activar demasiados, ya que, de lo contrario, tampoco funcionará).

>**Al iniciar en modo depuración, me aparece el mensaje: «can not bind socket address» o «Cannot assign requested address»**
>
>Probablemente se deba a una dirección IP incorrecta configurada en el menú General/Administración/Configuración, en la sección «Configuración de red», luego en «Acceso interno» y en «Dirección URL o IP».

>**El demonio no arranca**
>
>Intenta iniciar el demonio en modo de depuración para ver el error.

>**¿Por qué la configuración de un enchufe es más compleja en Jeedom que en otras soluciones de domótica?**
>
>En otras soluciones de domótica, a menudo basta con pulsar los botones del mando a distancia para controlar el enchufe que este controla, ¿por qué no es así en Jeedom?
>
>Jeedom separa el mando a distancia del enchufe; con el método anterior, los botones deben controlar el enchufe, y si se rompe la asociación entre el enchufe y el mando a distancia, el sistema domótico ya no puede controlar el enchufe.
>
>Con Jeedom es diferente: la configuración es más compleja, pero ya no es necesario que el mando a distancia tenga X botones dedicados exclusivamente al control del enchufe. Estos botones pueden utilizarse para controlar un grupo de enchufes que combine varias tecnologías (Z-Wave, Enocean y RFXcom, por ejemplo).

>**Mi conector DIO no se conecta con Jeedom**
>
>Esto suele ocurrir cuando la memoria interna del enchufe está llena. Para borrar la memoria de los enchufes DIO/Chacon (que no admiten más de 3 códigos diferentes) en Jeedom, hay que crear un comando «reset» con el valor 0B110006\#ID\#09030070. En ese momento, el LED rojo parpadea dos veces y el enchufe puede aceptar una nueva asociación con Jeedom.

>**La batería de mis sensores no se recarga correctamente**
>
>Comprueba que tu equipo dispone de un comando de batería con el «logicalId» «battery».

>**Me aparece el error [Errno 5] Error de entrada/salida**
>
>Lamentablemente, este error es de carácter técnico (problema de comunicación con el RFXcom). A menudo se debe a un problema con la alimentación o con el cable USB, por lo que puedes probar a cambiar el cable USB y/o a utilizar un concentrador USB con alimentación propia.

>**No consigo que se reconozca un sensor concreto a pesar de haber activado el protocolo correcto**
>
> Comprueba que el firmware esté actualizado. Si sigue sin funcionar, prueba con el rfxmng.

>**Me aparece el error «Timeout waiting status»**
>
> Esto suele ocurrir en dos casos:
>- Tu módulo RFXCOM no está actualizado, consulta [aquí](http://www.rfxcom.com/epages/78165469.sf/nl_NL/?ObjectPath=/Shops/78165469/Categories/Downloads)
>- Has elegido el complemento RFXCOM aunque tienes un RFPLAYER, así que tienes que elegir el complemento RFPLAYER

>**Tengo problemas con la lectura de los sensores y la única solución es reiniciar todo**
>
> Hay que configurar de forma permanente en el RFXCom, mediante Windows y el RFXManager, si se activan o no los distintos protocolos.
