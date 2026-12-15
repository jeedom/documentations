# Complemento de Philips Hue

# Descripción

Este complemento te permitirá integrar tu ecosistema Philips Hue en Jeedom. El complemento ofrece la posibilidad de controlar hasta dos puentes Philips Hue simultáneamente.

# Configuración

## Configuración del complemento

Al igual que cualquier plugin de Jeedom, el plugin **Philips Hue** debe activarse tras su instalación.

Una vez activado el complemento, tendrás que introducir la dirección IP en la que se puede acceder a tu puente Philips Hue. Normalmente, el complemento debería pedirte que pulses el botón del puente durante la primera sincronización.

>**CONSEJO**
>
>Puedes configurar hasta 2 puentes Philips Hue que podrán comunicarse con Jeedom simultáneamente.

El complemento **Philips Hue** utiliza su propio demonio para mantenerse en contacto constante con el puente o los puentes de Philips Hue. Puedes comprobar su estado en la página de configuración del complemento.


## Compatibilidad

Todos los módulos compatibles con el puente Hue son compatibles con el complemento de Jeedom.

## Configuración de los dispositivos

Para acceder a los distintos dispositivos **Philips Hue**, ve al menú **Plugins → Comunicación → Philips Hue**.

# Transición

Un comando un poco especial, diseñado para utilizarse en un escenario. Permite definir la duración, en segundos, de la transición entre el estado actual y el siguiente comando.

Por ejemplo, por la mañana quizá quieras simular la salida del sol en 3 minutos. En tu escenario, solo tienes que llamar al comando «transition» con ``180`` como parámetro y, a continuación, ejecutar el comando de color para seleccionar el color deseado.
