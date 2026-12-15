# Complemento «Notification Manager»

Este complemento permite gestionar las notificaciones (recuperación en caso de error, generación de texto, etc.).

# Configuración del complemento

Una vez descargado el complemento, solo hay que activarlo; no es necesaria ninguna otra configuración.

# Configuración de los dispositivos

## Equipamiento

Se puede acceder a la configuración de los dispositivos **Notification Manager** desde el menú Plugins → Comunicación. Aquí encontrarás la configuración de tu dispositivo:

- **Nombre del notificador**: nombre del equipo.
- **Objeto principal**: indica el objeto principal al que pertenece el equipo.
- **Activar**: permite poner en funcionamiento tu equipo.
- **Visible**: hace que tu equipo aparezca en el panel de control.

## Pedido

Aquí es donde podrás añadir comandos de notificaciones. Para cada comando de notificaciones, podrás definir los comandos de tipo mensaje que se utilizarán por orden de prioridad.

![Presentación de Notification Manager](../images/notifmanager1.png)

Las opciones disponibles son:

- **Prueba de ejecución**: permite añadir una prueba antes de ejecutar la notificación. Si la prueba da falso, el complemento no hará nada; si da verdadero, ejecutará las notificaciones por orden de prioridad hasta encontrar una que funcione. Si el campo está vacío, se ignora la prueba.

> **NOTA**
>
> También tienes una prueba por comando en la notificación.

> **IMPORTANTE**
>
> El complemento no admite el cambio de nombre de los comandos de notificación. Si quieres cambiar el nombre de un comando de notificación, tendrás que revisar todos los escenarios y dispositivos que lo utilicen para actualizarlo.


**Ejemplo sencillo**

*Puedes poner primero un comando de tipo Slack y luego uno de tipo SMS. Si el envío por Slack no funciona, se enviará el mensaje por SMS.*

**Ejemplo más complejo**

*Puedes poner primero un comando de tipo Slack y un comando SMS (en la misma casilla, separados por ``&&``), y luego por correo electrónico. El complemento enviará primero el mensaje por Slack y SMS; si ninguno de los dos funciona, enviará la notificación por correo electrónico.*

# Generación de texto

El complemento también ofrece la posibilidad de generar texto para que los mensajes no sean siempre iguales. El sistema es el mismo que para las interacciones:

- ``[Coucou|Salut] ca va ?`` devolverá o bien «*Hola, ¿qué tal?*» o bien «*Hola, ¿qué tal?*»

# Texto condicional

También es posible insertar texto condicional en forma de ``{(test) ? vrai : faux}``.

> **IMPORTANTE**
>
> Es imprescindible poner la condición entre paréntesis.

Aquí tienes un ejemplo sobre el tiempo de la mañana con texto condicional y generación de texto:

``[Bonjour|Salut|Coucou] [j'espères que tu as bien dormi ?|bien dormi ?|ça va ?]. [Aujourd'hui il fera|Aujourd'hui le temps sera|La météo annonce] #[Maison][Météo][Condition]# [et la température sera de|avec] {(#[Maison][Météo][Température Max]# < 6) ? [oula il va faire froid|oula il caille]: } #[Maison][Météo][Température Max]# degrés.``

# Preguntas frecuentes

>**¿El complemento es compatible con Ask?**
>
>Sí, el complemento es compatible con Ask.
