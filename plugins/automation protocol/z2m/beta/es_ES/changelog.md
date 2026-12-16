# Registro de cambios de JeeZigbee

>**IMPORTANTE**
>
>Si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

- Configuración: el tipo **Ember** ahora se indica para cualquier controlador con firmware EmberZNet 7.4 o superior, y un mensaje explica cuándo es preferible utilizar Ember en lugar del controlador EZSP (descontinuado por Zigbee2MQTT). EZSP sigue siendo el tipo predeterminado de los dispositivos ([#84](https://github.com/jeedom/plugin-z2m/issues/84))
- Documentación: se ha añadido una sección titulada «EZSP o Ember» con el procedimiento para pasar a Ember
- El comando **Actualizar** ya no solicita a Zigbee2MQTT los valores que no se pueden leer bajo demanda (lo que evita los errores «No converter available»).
- Corrección de **Detener la inclusión**, que volvía a abrir la red Zigbee durante 180 s en lugar de cerrarla (Zigbee2MQTT 2.x)
- Se ha corregido un problema con el botón de actualización del firmware, que no se veía en el modo Ember.
- Se ha añadido una opción para corregir el gestor de arranque si ha fallado la actualización del firmware en Luna

# 11/04/2026

- No hay cambios en el complemento; esta actualización solo sirve para probar un nuevo sistema de traducción y gestión de documentación.
- Corrección de errores

# 09/04/2026

- Modificación de la comprobación del estado del demonio para evitar falsos positivos

# 17/03/2026

- Se ha corregido un error en «La Luna» o el complemento que obligaba a volver a la versión 1.42.0 de Zigbee2MQTT

# 16/03/2026

- Configuración automática del complemento en los dispositivos oficiales *(Jeedom 4.5.3 mini)*

# 11/03/2026

- Se ha corregido un error que se producía al recibir un «action_code» vacío y que impedía que se actualizara el comando.

# 29/12/2025

- Error tipográfico
- Se ha añadido la opción NODE_OPTIONS=--max_old_space_size=1536 para el inicio de zigbee2mqtt
- Mejora del proceso de instalación

# 25/11/2025

- Mejora en la actualización del firmware
- Corrección de un error de traducción

# 18/11/2025

- Informe sobre la actualización del firmware Zigbee para Luna

>**IMPORTANTE**
>
>Ahora ya es posible instalar Zigbee2MQTT 2.X (actualmente la versión 2.6.0) en una Luna, pero primero hay que actualizar el firmware (desde la configuración del complemento, pulsando el botón de actualización del firmware) y, a continuación, hay que cambiar de EZSP a Ember (también desde la configuración del complemento JeZigbee). Si tienes algún problema, no dudes en ponerte en contacto con el servicio de asistencia.

# 22/10/2025

- Se ha corregido un problema con la actualización del firmware en algunos modelos de Luna

# 17/09/2025

- Se ha corregido un problema que se producía al actualizar el firmware de la Luna

# 16/09/2025

- Mejor gestión de los derechos al iniciar el demonio
- Incorporación de un nuevo firmware (8.0.3.0) para Luna

>**IMPORTANTE**
>
>Ahora ya es posible instalar Zigbee2MQTT 2.X (actualmente la versión 2.6.0) en una Luna, pero primero hay que actualizar el firmware (desde la configuración del complemento y, a continuación, pulsando el botón de actualización del firmware) y, después, hay que cambiar de EZSP a Ember (siempre desde la configuración del complemento iZigbee).

# 24/06/2025

- Versión predeterminada de Zigbee2MQTT: 2.4 (excepto para los Luna)
- Corrección de un problema visual al incluirlo en z2m 2.3 o superior

# 14/01/2025

- Actualización de la documentación

# 07/01/2025

- La versión predeterminada de zigbee2mqtt es ahora la 1.42.0
- Compatibilidad con la instalación de la versión 2.0.X de zigbee2mqtt (atención: por el momento, la instalación es posible, pero no se garantiza que todo funcione, aunque las primeras pruebas son alentadoras)
- Corrección de errores

# 16/12/2024

- Actualización de la documentación
- El botón de actualización del firmware aparece oculto si estás en modo remoto
- Mejora del inicio del demonio
- Por defecto, el complemento está en modo local (en lugar de estar a la espera de configuración)
- La versión predeterminada de zigbee2mqtt es la 1.41 (de forma temporal, hasta que se lance la 2.0).
- Eliminación del botón de actualización del firmware en los dispositivos Luna (temporal)

# 27/09/2024

- Cambio en los requisitos mínimos de versión: Core 4.4 y sistema operativo Debian 11 como mínimo

# 24/09/2024

- Se ha añadido un enlace en la página del dispositivo que redirige a la página «zigbee2mqtt» del mismo para obtener más información.

# 10/09/2024

- En los routers que tengan un dongle de Elelabs, existe la posibilidad de flashear el firmware Ember (esto es experimental y puede estropear completamente el dongle; además, no estará cubierto ni por la garantía ni por el servicio técnico).
- Se ha corregido un error que se producía si el tema raíz no era «zigbee2mqtt»

# 05/08/2024

- Mejora de la gestión de imágenes
- Corrección de la velocidad de transmisión en Deconz
- Se ha corregido un error de visualización de la ventana de configuración de un nodo cuando se elimina un dispositivo que se está utilizando en un enlace con otro.

# 16/07/2024

- Se ha corregido un error que indicaba una actualización de zigbee2mqtt cuando la versión ya estaba actualizada
- Incorporación del tipo de llave Ember
- Se ha corregido un problema que se producía al iniciar el demonio por primera vez, relacionado con los permisos del archivo de registro
- Se ha solucionado un problema con algunas imágenes

# 22/04/2024

- Se ha corregido un error relacionado con la duplicación de comandos (en las escenas).
- Se ha corregido un error en los controles deslizantes con valores negativos

# 03/04/2024

- Se ha corregido un error en la imagen de la última versión de zigbee2mqtt

# 20/03/2024

- Se ha corregido un error con el comando «refresh»

# 13/03/2024

- Restricción de la actualización del firmware Zigbee a Luna en los dispositivos Luna (evita que se estropee el chip Zigbee en caso de elegir una opción incorrecta)

# 26/02/2024

- Solución de un problema con la instalación de MQTT
- Se ha realizado un cambio en el subtema (ahora es un campo de configuración específico del comando); asegúrate de actualizar tus comandos si los has utilizado.
- Se ha modificado la sintaxis del campo «logicalId» para las acciones (ahora se utiliza el formato JSON::). Para conocer la nueva sintaxis, consulta la documentación del complemento.
- Incorporación del puerto /dev/ttyAMA0 para raspbee2 en RPi
- Corrección de errores
- Se ha añadido un botón para desactivar el modo de inclusión
- Mejora de la detección del modo de inclusión
- Corrección de un error (el complemento ahora ignora los valores vacíos en los comandos)

# 19/02/2024

- Solución de un problema con la instalación de MQTT


# 17/01/2024

- Mejora en la actualización del firmware en Luna
- Mejor gestión del puerto en Luna
- Simplificación de la lista de puertos
- Posibilidad de enviar un mensaje en un subtema del comando «set»: arm_mode/mode::arming_stay
- Corrección de errores
- Gestión de la información de estado de los grupos

# 26/12/2023

- Mejora en el proceso de detención del demonio Zigbee2MQTT
- Corrección de errores

# 21/12/2023

- Eliminación del concepto de instancia
- Posibilidad de iniciar una inclusión directamente en un módulo de router
- Se ha añadido compatibilidad con la Conbee 3
- Se ha añadido compatibilidad con la Raspberry Pi 2

# 08/12/2023

- Se ha añadido la opción «No permitir mensajes si no se ha detectado el dispositivo desde hace más de (s)» (Solo para usuarios avanzados)

# 05/12/2023

- Compatibilidad con la actualización del firmware Zigbee en Luna (beta)
- Compatibilidad con «logicalId» de tipo «long» en los comandos
- Posibilidad de crear un comando «refresh» (hay que añadir un comando, seleccionar el tipo «acción/por defecto» y, en el campo «ID lógico», introducir «refresh»)
- Posibilidad de añadir una tarea programada que solicite la actualización de los valores (atención: no hay garantía de que el módulo los actualice realmente; es necesario que lo admita)
- Se ha corregido un error en la última versión de Zigbee2MQTT


# 06/11/2023

- Se ha corregido un error en la gestión de grupos
- Optimización del código
- Corrección de errores durante la instalación del complemento (error 500)

# 22/09/2023

- Posibilidad de elegir la versión de Zigbee2MQTT

>**IMPORTANTE**
>
>Para aquellos que tengan problemas para conectarse a los módulos tras las últimas actualizaciones, deben restaurar una copia de seguridad de Jeedom anterior a la actualización y, a continuación, volver a realizar la actualización. Pido sinceras disculpas por este error que les está ocurriendo a algunos de vosotros; se debe a un comportamiento inesperado de Zigbee2MQTT que no he detectado en mis distintos entornos de prueba.

# 20/09/2023

- Corrección de un error en la versión de Zigbee2MQTT

# 19/09/2023

- Corrección de un error en la actualización de las dependencias (Zigbee2MQTT) si has restaurado Jeedom

# 08/09/2023

- Se ha corregido un error que impedía la creación correcta de los comandos

# 04/09/2023

- Posibilidad de configurar el puerto de escucha de Zigbee2MQTT
- Se ha corregido un problema con los comandos de tipo «color»
- Se ha corregido un error en la generación de comandos que, en algunos casos, podía no funcionar.
- Mejora en la denominación de los comandos
- Posibilidad de que los dispositivos Atlas con controladores del tipo Elelabs actualicen el firmware desde Jeedom

# 03/07/2023

- Se ha corregido un problema que se producía al enviar un comando de posicionamiento (tipo persiana).

# 27/06/2023

- Se ha corregido un problema de detección de determinados módulos (entre ellos, Profalux).

# 30/05/2023

- Versión inicial
