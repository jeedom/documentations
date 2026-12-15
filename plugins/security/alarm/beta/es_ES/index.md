# Complemento de alarma

El complemento «Alarma» permite a Jeedom disponer de un auténtico sistema de alarma para su domótica, muy fácil de usar y configurar.

## Configuración del complemento

Una vez descargado el complemento, solo tienes que activarlo; no es necesario realizar ninguna configuración adicional.

## Concepto básico

Se trata de un concepto muy importante del complemento «Alarma» y es fundamental comprenderlo bien. Para simplificarlo, es como si tuvieras dos alarmas: la primera, la alarma inmediata, que no tiene en cuenta los plazos de activación (atención: sí tiene en cuenta los plazos de activación), y una segunda alarma que, por su parte, sí tiene en cuenta los plazos de activación.

**¿Por qué esta idea tan espontánea?**

Esta función inmediata permite activar acciones muy concretas. Por ejemplo: llegas a casa y no has desactivado la alarma; antes de que suene la sirena, puede ser conveniente reproducir un mensaje que recuerde que hay que desactivar la alarma y, si no se hace en el plazo de un minuto (es decir, con un retraso de activación de un minuto), activar la sirena.

Este concepto se aplica a diferentes tipos de acciones; en cada caso se detallará su funcionamiento.

## Equipos

Se puede acceder a la configuración de los dispositivos de alarma desde el menú «Plugin» => «Seguridad».

Una vez añadida una alarma, tendrás:

-   **Nombre del dispositivo de alarma**: nombre de tu alarma,
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo,
-   **Categoría**: la categoría del equipo (seguridad en general, en el caso de una alarma),
-   **Activar**: permite poner en marcha tu equipo,
-   **Visible**: hace que tu equipo aparezca en el panel de control,
-   **Siempre activa**: indica que la alarma estará siempre activa (por ejemplo, en el caso de una alarma de detección de incendios),
-   **Armado visible**: permite mostrar o ocultar el control de armado de la alarma en el widget,
-   **Estado inmediato visible**: permite que se vea el estado inmediato de la alarma (véase más abajo la explicación),
-   **Registro del estado y la situación de la alarma**: permite decidir si se registran o no el estado y la situación de la alarma.
-   **Separar zonas**: permite que las zonas sean independientes en cuanto a las alertas. Normalmente, si una zona está en alerta, el complemento ignorará las demás zonas. Al separar las zonas, repetirá las acciones para las demás zonas que entren en alerta.
-   **Reactivación automática**: cuando se activa la alarma, esta se reactiva por completo para evitar activaciones posteriores (en condiciones normales, no se reactiva hasta que se haya realizado una acción, ya sea mediante un escenario predefinido o por intervención humana, para hacerlo).
-   **No realizar las acciones inmediatas si el sensor no tiene tiempo de retardo**: indica a la alarma que no realice las acciones inmediatas si el sensor no tiene tiempo de retardo; por lo tanto, la alarma solo llevará a cabo las acciones

> **Consejo**
>
> Para cada acción, es posible especificar el modo en el que debe ejecutarse o en todos los modos

## Zonas

Parte principal de la alarma. Aquí es donde se configuran las diferentes zonas y las acciones (inmediatas y diferidas por zona; cabe señalar que también es posible configurarlas de forma global) que se deben llevar a cabo en caso de activación. Una zona puede ser tanto volumétrica (por ejemplo, para el día) como perimetral (para la noche), o bien zonas concretas de la vivienda (garaje, dormitorio, dependencias…​.).

Un botón situado en la parte superior derecha te permite añadir tantos como quieras.

> **Consejo**
>
> Es posible editar el nombre de la zona haciendo clic en él (junto a la etiqueta «Nombre de la zona»).

Una zona está formada por diferentes elementos: - activador, - acción inmediata, - acción.

## Activador

Un disparador es un comando binario que, cuando tiene el valor 1, activa la alarma. Es posible invertir el disparador para que sea el estado 0 del sensor el que active la alarma, seleccionando «invertir» en SÍ. Una vez elegido el disparador, puedes especificar un tiempo de activación en minutos (no es posible establecer un valor inferior a un minuto). Este tiempo permite, por ejemplo, que si activas la alarma antes de salir de casa, esta no se active hasta pasado un minuto (el tiempo necesario para que puedas salir). En otro caso, algunos detectores de movimiento permanecen en modo activado (valor 1) durante un tiempo determinado aunque no se detecte nada, por ejemplo, 4 minutos; por lo tanto, es recomendable retrasar la activación de estos sensores entre 4 y 5 minutos para que la alarma no se active inmediatamente después de la activación. A continuación está el retardo de activación: a diferencia del retardo de activación, que solo se aplica una vez al activar la alarma, este se aplica tras cada activación de un sensor. El funcionamiento es el siguiente: cuando se activa el sensor (apertura de una puerta, detección de presencia), si los retrasos de activación ya han transcurrido, la alarma pondrá en marcha las acciones inmediatas, pero esperará a que finalice el retraso de activación antes de ejecutarlas. Por último, dispone del botón «invertir», que permite invertir el estado de activación del sensor (0 en lugar de 1).

También dispone de un parámetro **Mantenimiento** que permite especificar un tiempo de mantenimiento del disparador antes de activar la alarma. Por ejemplo, si tienes un detector de humo que a veces da falsas alarmas, puedes especificar un tiempo de 2 s. Cuando se active la alarma, Jeedom esperará 2 s y comprobará si el detector de humo sigue en estado de alerta; si no es así, no activará la alarma.

Un pequeño ejemplo para entenderlo bien: en el primer activador (*\[Salón\]\[Ojo\]\[Presencia\]*) tengo aquí un retraso de activación de 5 minutos y de disparo de 1 minuto. Esto significa que, cuando activo la alarma, durante los primeros 5 minutos no se podrá producir ningún disparo de la alarma debido a este sensor. Transcurrido ese plazo de 5 minutos, si el sensor detecta un movimiento, la alarma esperará 1 minuto (el tiempo necesario para que yo pueda desactivarla) antes de activar las acciones. Si hubiera configurado acciones inmediatas, estas se habrían activado de inmediato sin esperar a que finalizara el plazo de activación; las acciones no inmediatas se habrían ejecutado después (1 minuto después de las acciones inmediatas).

### Acción inmediata

Como se ha descrito anteriormente, se trata de acciones que se activan en cuanto se produce el evento desencadenante, sin tener en cuenta el tiempo de activación (aunque sí se tiene en cuenta el tiempo de ejecución). Solo tienes que seleccionar el comando de acción deseado y, en función de este, rellenar los parámetros de ejecución.

> **Nota**
>
> Cuando se activan varias zonas sucesivamente, solo se ejecutan las acciones inmediatas de la primera zona activada.

## Modos

Los modos son bastante sencillos de configurar; solo hay que indicar las zonas activas en función del modo.

> **Consejo**
>
> Es posible cambiar el nombre del modo haciendo clic en su nombre (junto a la etiqueta «Nombre del modo»). Atención: al cambiar el nombre de un modo, es imprescindible revisar los escenarios y los dispositivos que utilizan el nombre anterior para actualizarlo al nuevo.

> **Nota**
>
> Al cambiar el nombre de un modo, hay que volver a pulsar sobre el modo en cuestión en el widget de la alarma para que el cambio se aplique por completo (de lo contrario, Jeedom seguirá en el modo anterior).

> **Importante**
>
> Es imprescindible crear al menos un modo y asignarle zonas; de lo contrario, la alarma no funcionará.

## Activación correcta

En esta sección se definen las acciones que deben realizarse tras la activación de la alarma. Aquí también encontrarás el concepto de «inmediato», que hace referencia a las acciones que deben realizarse inmediatamente después de armar la alarma; a continuación, vienen las acciones de activación, que se ejecutan una vez transcurridos los plazos de activación.

En este ejemplo, enciendo una luz roja para indicar que se ha tenido en cuenta la activación del sistema y la apago una vez que la activación se ha completado (ya que, normalmente, ya no hay nadie dentro del perímetro de la alarma; de lo contrario, esta se activaría).

> **Importante**
>
> Las acciones de activación «OK» no tienen en cuenta los retrasos en la activación. Si hay un retraso en la activación de un sensor de apertura, aunque la puerta esté abierta, se ejecutarán las acciones de activación.

## Activación KO

Estas acciones se ejecutan si se activa un sensor tras la activación de la alarma o tras el tiempo de activación de un sensor si este se encuentra en estado de alerta

Aquí también puedes añadir acciones que se ejecutarán cuando se reanude la supervisión de un sensor

## Activación

Permite configurar las acciones generales que se deben realizar cuando se activa la alarma. No es necesario añadir ninguna si ya has configurado acciones específicas por zona.

## Desactivación correcta

Estas acciones se ejecutan cuando la alarma está desactivada y no se ha activado. Por ejemplo, al llegar a casa, al abrir la puerta se activa la alarma, pero si has configurado un tiempo de retardo en el sensor y desactivas la alarma antes de que finalice dicho tiempo, se ejecutarán las acciones de desactivación «OK». Sin embargo, si hubieras desactivado la alarma una vez finalizado el tiempo de retardo, esto no habría ocurrido.

## Restablecimiento

En esta sección puedes definir las acciones que se deben realizar cuando se activa y se desactiva la alarma. Aquí también hay acciones inmediatas y diferidas. Veamos un ejemplo: llegas a casa, los plazos de activación ya han pasado, pero al abrir la puerta se activa la alarma. Si la desactivas (antes de que finalicen los plazos de activación), se ejecutarán las acciones de reinicio inmediato, pero no las de reinicio normal. Si la desactivas después de que finalicen los plazos de activación, se ejecutarán tanto las acciones de reinicio inmediato como las de reinicio normal.

## Preguntas frecuentes

>**¿Qué etiquetas se pueden utilizar?**
>
> Las etiquetas posibles son:
>
> - #modo#: nombre del modo actual
> - #alarm_trigger#: nombre del comando que ha activado la alerta
> - #zona#: nombre de la zona del comando que ha activado la alerta

>**¿Cómo se reactiva una alarma permanente?**
>
>Solo tienes que hacer clic en uno de los modos de la alarma (incluso en el que esté activo).

>**¿Se pueden configurar los tiempos de espera en segundos?**
>
>Es posible hacerlo con el «Retardo de activación» (hay que introducir números con decimales, p. ej., 0,5 para 30 segundos), pero no con el «Retardo de desactivación» (no introduzcas números con decimales en este parámetro).

>**No lo entiendo, mi alarma no funciona**
>
>Comprueba que la alarma tenga un modo de activación
