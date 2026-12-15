# Envío automático de informes a Alexa

La opción **Enviar los cambios de estado a Alexa**, en la configuración del
complemento que permite actualizar Alexa cuando se envía una orden de información desde Jeedom
cambia, sin esperar a que Alexa te pregunte. Está desactivada por defecto.

## Activación

1. Implementar la versión de servicio en la nube compatible con Alexa Events y los
autorizaciones de Amazon. El procedimiento para desarrolladores se describe en
`jeedom/cloud-service`, archivo `docs/alexa-events.md`.
2. Instala esta versión de ASH y comprueba los tipos genéricos y los comandos
información sobre los equipos transmitidos.
3. Marca la casilla **Enviar los cambios de estado a Alexa** y, a continuación, guarda los cambios.
4. Reiniciar la detección de dispositivos en Alexa para actualizar sus
capacidades. Se conservan los identificadores existentes.

Las únicas propiedades de Alexa a las que se puede acceder mediante comandos de información son
declaradas como proactivas. Las escenas y las acciones sin respuesta de estado no
no generan estados erróneos. Reiniciar el proceso de detección tras la activación para
que Alexa conozca estas propiedades proactivas.

## Funcionamiento

Un listener ligero captura el valor y la fecha del evento en una cola local
en disco. El envío HTTP se realiza en un proceso en segundo plano. Las transiciones
Las acciones rápidas, por ejemplo, abrir y luego cerrar, se mantienen en su orden; una
un valor idéntico repetido no activa un nuevo envío. Las conversiones y
Las marcas de tiempo UTC se comparten junto con las respuestas a las preguntas de Alexa.

Los comandos de acción nunca se ejecutan para leer un estado. Un cambio
capturado durante la tramitación de un pedido; Alexa está marcada `VOICE_INTERACTION`.
En cuanto al resto de eventos, para los que Jeedom no proporciona un origen común fiable,
la causa utilizada es `PHYSICAL_INTERACTION`. El origen de una respuesta asíncrona
Por lo tanto, la respuesta tardía no siempre puede vincularse a la orden de voz inicial.

Disponibilidad `Alexa.EndpointHealth` se adjunta a los informes y se puede consultar en los
respuestas a las preguntas de Alexa. El estado de Jeedom `timeout` sirve para detectar un
Equipo inaccesible. Esta propiedad no declara eventos proactivos
autónomos: Jeedom no proporciona un evento inmediato y fiable para cada
cambio en la disponibilidad.

Si falla el envío a la nube, se guarda el evento y la tarea programada cada minuto vuelve a intentar el envío.
La nube envía directamente el cambio a Amazon y confirma el envío una vez que este se ha
respuesta. Por lo tanto, el complemento vuelve a intentar la operación en caso de que se produzca un error temporal de Amazon.
Solo hay una cola, en Jeedom, limitada a 5.000 eventos; los que superen ese límite
de 24 horas se descartan. Contiene estados, pero no tokens de Amazon. La nube
almacena los tokens en su tabla OAuth existente y gestiona su renovación.

El enrutamiento tiene en cuenta la instalación, la cuenta Market, las cuentas multideposito y las
grupos de equipos, a partir de los callbacks existentes y de la clave API de ASH
actual. Los eventos pendientes utilizan la nueva clave tras su rotación.

## Diagnóstico

- **No se ha actualizado ningún estado**: comprueba la opción, la respuesta de estado de Jeedom y la recepción
autorizaciones `AcceptGrant` en el servidor y, a continuación, volver a realizar un proceso de detección de Alexa.
- **Recuperación diferida** en el registro ASH: el servidor no ha confirmado la recepción
En proceso. La cola se mantiene y se volverá a intentar el envío.
- Un retraso en la red, un fallo en la nube o en Amazon puede retrasar las actualizaciones.
El funcionamiento habitual de las órdenes y consultas sigue estando disponible.

Al desactivar la opción, se eliminan los listeners y se borran los estados locales en
espera. Para desactivar también las funciones ya anunciadas en Alexa, vuelve a
un hallazgo tras la copia de seguridad.

Validación local: `php tests/report-state.php`, sin necesidad de instalar Jeedom ni
Acceso a Amazon. Queda por probar una skill y una cuenta de desarrollo de Amazon
necesario antes de la publicación.
