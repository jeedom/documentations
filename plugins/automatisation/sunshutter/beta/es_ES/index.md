# Complemento de gestión de persianas

El complemento **Gestión de persianas** te permitirá gestionar fácilmente la posición automática de tus persianas en función de la elevación y el acimut del sol y/o de otras condiciones que elijas. Todos los cálculos los realiza directamente el complemento sin necesidad de conexión a Internet.

Si se utiliza correctamente, este complemento puede sustituir todos los escenarios relacionados con la apertura, el cierre o el posicionamiento de tus persianas. Puedes encontrar un ejemplo de uso en [esta entrada del blog escrita por Loïc](https://blog.jeedom.com/5543-gestion-de-mes-volets/).

>**IMPORTANTE**
>
>El complemento **Gestión de persianas** solo funciona con dispositivos que dispongan de **un mando de acción/cursor** que permita **ajustar la persiana a un determinado porcentaje de apertura o cierre**. Si tu persiana solo funciona en modo de apertura o cierre, no podrás utilizar este complemento.

# Configuración

El complemento **Gestión de persianas** solo hay que activarlo tras la instalación y no requiere ninguna otra configuración.

## Configuración de las persianas

Para acceder a los distintos dispositivos de **Gestión de persianas**, hay que ir al menú **Plugins → Automatización → Gestión de persianas**.

>**INFORMACIÓN**
>   
>El botón **+ Añadir** permite añadir una nueva persiana para automatizar.

Toda la configuración de automatización de cada persiana se realiza desde la primera pestaña del equipo:

- **Nombre de la persiana**: Nombre del equipo.
- **Objeto principal**: Indica el objeto principal al que pertenece el equipo.
- **Categoría**: Permite seleccionar la categoría del equipo.
- **Opciones**:
    - **Activar**: Permite activar el equipo.
    - **Visible**: Hace que el equipo sea visible.

A continuación, podremos configurar el propio motor de gestión automática:

- **Condición para la verificación**: Condición que debe cumplirse para que se active la gestión automática; si esta condición no se cumple, el complemento no modificará la posición de la persiana *(por defecto está vacía = siempre activa)*.
- **Frecuencia de comprobación**: Frecuencia con la que se comprueban las excepciones y las condiciones de posicionamiento.
- **Recuperar el control**: Permite o no que el sistema de gestión automática modifique la posición de la persiana si esta se ha accionado manualmente.
>*Ejemplo: el sistema cierra la persiana y, unos minutos más tarde, usted la abre manualmente; en ese caso, la gestión automática solo se activará si la opción **Retomar el control** está en «**Sí**», si se ha superado el plazo para retomar el control o si se ha activado el comando **Retomar gestión**.*

- **Reanudar al cambiar de modo**: Marca la casilla para reanudar la gestión automática en caso de cambio de modo.
- **Acción inmediata prioritaria**: Marca la casilla para que las excepciones con acción inmediata se ejecuten independientemente de las demás condiciones, incluso en caso de suspensión.

>**IMPORTANTE**
>
>Los «modos» a los que se hace referencia aquí se refieren a los modos definidos en la pestaña **Comandos** de cada dispositivo del complemento **Gestión de persianas** y no hacen referencia en ningún caso a posibles modos del complemento **Modo**.

A continuación, habrá que indicar las coordenadas del edificio para poder calcular la posición del sol:

- **Utilizar la configuración general**: Marca la casilla para utilizar los datos introducidos en la configuración general de Jeedom.

o

- **Latitud**: La latitud del edificio o de la persiana.
- **Longitud**: La longitud del edificio o de la persiana.
- **Altitud**: La altitud del edificio o de la persiana.

Por último, solo queda introducir los datos relativos al control de la persiana:

- **Porcentajes de cierre/apertura**: Indica el porcentaje mínimo de cierre *(normalmente 0)* y el máximo de apertura *(normalmente 99 o 100)*.
- **Duración de un movimiento**: Tiempo máximo, en segundos, para realizar un movimiento completo de apertura o cierre.
- **Comando de estado**: Introduce el comando info/numérico que indica la posición actual de la persiana.
- **Comando de posicionamiento**: Indica el comando de acción/cursor que permite posicionar la persiana.
- **Comando de actualización**: Introduce el comando de acción que permite actualizar la posición de la persiana *(opcional)*.
- **Acción por defecto**: Acción que se llevará a cabo por defecto si no hay ninguna excepción ni posición válida.

![Configuración](../images/sunshutter_eqLogicConfig.png)

# Excepciones

Esta pestaña permite definir reglas específicas que constituirán excepciones a las condiciones relativas a la posición del sol que se indican en la siguiente pestaña. Las reglas se comprueban una tras otra; el motor de gestión automática se detiene en la primera regla válida y coloca la persiana en la posición indicada.

- **Condición**: La condición que debe cumplirse para que la regla sea válida *(opcional)*.
- **Modo**: Si se especifica, la condición solo será válida si la persiana se encuentra actualmente en el modo indicado. Se pueden especificar varios modos separándolos con comas *(opcional)*.
- **Excepción inmediata**: Marca la casilla para que la regla se ejecute inmediatamente en cuanto se cumpla la condición. Atención: esto solo funciona cuando cambia el estado de los controles. Si, por ejemplo, pones `#hour# == 1022` La excepción inmediata no funcionará. Lo mismo ocurre con las variables.
- **Suspender**: Marca la casilla para suspender la gestión automática mientras la regla sea válida.
- **Posición**: La posición deseada en porcentaje si la regla es válida *(vacío = ninguna acción)*.
- **Etiqueta**: Etiqueta asociada a la validación de la regla de excepción *(opcional)*.

![Excepciones](../images/sunshutter_exceptions.png)

# Posicionamiento

En esta pestaña podrás gestionar la posición de la persiana de forma automática en función de la posición del sol.

- **Condición**: Condición, complementaria a la posición, que debe cumplirse para que se valide la posición de la persiana *(opcional)*.
- **Azimut**: Introduce los valores de azimut del sol en grados entre los que se aplicará la condición.
- **Elección**: Introduce los valores de elevación del sol en grados entre los que se aplicará la condición.
- **Posición**: La posición deseada expresada en porcentaje si las condiciones de posicionamiento (y las complementarias, si las hubiera) son válidas.
- **Etiqueta**: Etiqueta asociada a la validación de la condición de posicionamiento *(opcional)*.

![Condiciones](../images/sunshutter_conditions.png)

>**CONSEJO**
>
>La página web [suncalc.org](https://www.suncalc.org){:target="\_blank"} te permite, una vez introducida tu dirección, visualizar la posición del sol y los ángulos de acimut y elevación en función de la hora del día *(solo tienes que arrastrar el solito de la parte superior)*.

# Programación

Esta pestaña solo aparece si el complemento **Agenda** está instalado en tu Jeedom. Recoge las programaciones del complemento **Agenda** que intervienen en la gestión automática de esta persiana para, por ejemplo, programar una suspensión y una reactivación manual durante las horas de siesta de un niño.

# Controles

Esta última pestaña da acceso a la lista de comandos y permite definir o eliminar modos para la gestión automática de la persiana:

- **Azimut del sol**: Ángulo de azimut actual del sol.
- **Altitud del sol**: Ángulo de altitud actual del sol.
- **Actualizar**: Fuerza la actualización de los controles **Azimut del sol** y **Elección del sol**.
>Por supuesto, es posible utilizar los valores de los comandos **Azimut del sol** y **Elección del sol** en otras partes de Jeedom.

- **Estado de gestión**: Estado actual de la gestión automática en formato binario *(0 = suspendida / 1 = activa)*.
- **Forzar acción**: Obliga a calcular la posición de la persiana en función de la posición del sol y de las excepciones, y aplica el posicionamiento independientemente del estado de la gestión automática *(suspendida o no)*.
- **Última posición**: Última posición solicitada a la persiana por el complemento.
- **Etiqueta**: Etiqueta correspondiente a una excepción o a una condición de posicionamiento válida.
- **Pausar**: Pausa el control automático de la persiana.
- **Suspender (Etiqueta)**: Estado actual de la suspensión de la gestión automática de la persiana *(Ninguna / Manual / Automática)*.
- **Reiniciar**: Obliga a reiniciar la gestión automática.
>Este es el comando que deberá ejecutar para volver al modo automático si ha modificado manualmente la posición de su persiana y ha configurado **Tomar el control** en «**No**».

- **Modo**: Modo actual de la persiana.

El botón azul **Añadir un modo** permite añadir un nuevo comando de acción cuyo nombre se corresponderá con el nuevo modo activo desde el momento en que se ejecute.

>**CONSEJO**
>
>Por ejemplo, puedes definir un modo **Día** y un modo **Noche** y configurar la apertura y el cierre de tus persianas en función de estos dos modos.

# Salud

El complemento **Gestión de persianas** cuenta con una ventana **Estado**, en la página general de equipos, que permite visualizar de un solo vistazo las configuraciones de cada control automático.

# Panel

El complemento también cuenta con un panel de gestión disponible tanto en versión de escritorio como móvil. Para activarlo, basta con ir a **Complementos → Gestión de complementos**, hacer clic en el complemento **Gestión de persianas** y marcar las casillas para mostrar los paneles en la parte inferior derecha.
