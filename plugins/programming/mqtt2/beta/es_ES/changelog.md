# Registro de cambios de MQTT Manager

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

- Añadir configuración para Shelly 1PM Gen4
- Mejora en la gestión de la autenticación MQTT durante la copia de seguridad #55
- Se ha corregido la pérdida de mensajes cuando llegan varias cargas útiles seguidas a un mismo tema durante un ciclo (ahora, el lote en espera se envía antes de ser sobrescrito). En concreto, se ha corregido el funcionamiento de los sensores zwavejs-ui del tipo Shelly Wave Door/Window (Door state / Door state (simple)).
- Se ha corregido un error de inicialización de las contraseñas que obligaba a actualizar la página durante la primera instalación.
- Corrección de errores
- Optimización del código y del rendimiento

# 01/12/2025

- Corrección para la notificación del estado de las baterías en modo MQTT Link

# 16/05/2025

- Incorporación de la plantilla She - Tarjeta MIO MQTT

# 25/11/2024

- Complemento compatible con Debian 11 y versiones posteriores

# 07/10/2024

- Se ha corregido un problema por el que algunos mensajes podían procesarse por duplicado

# 01/10/2024

- Se ha corregido un error que se producía al aplicar determinadas plantillas

# 22/09/2024

- Se ha corregido un aviso que aparecía al iniciar el demonio
- Corrección de un error con Node.js 20
- Si un comando es de tipo binario o numérico y Jeedom recibe una matriz u objeto, se ignora el valor (corrige un problema con los Shelly 2.5)
- Se ha corregido un error en la gestión de las baterías de los dispositivos conectados a Jeedom

# 09/09/2024

- Implementación de medidas de optimización en la gestión de los dispositivos conectados con Jeedom 4.5
- Se ha añadido una medida de seguridad para evitar que un tema utilizado por un complemento se coloque en el tema raíz
- Se ha añadido un asistente para conectar fácilmente dos Jeedom a Mosquitto
- Se ha añadido la posibilidad de enviar información a la nube de Jeedom para que dos dispositivos Jeedom se comuniquen a través de Internet (esta función aún no está disponible para los usuarios)
- Activación del descubrimiento automático por defecto (se puede desactivar en Complementos -> Programación -> Gestor MQTT)
- Se ha corregido un error en la creación del comando que indica el estado de un Jeedom remoto (a través del dispositivo «Jeedom monitor» del complemento virtual).
- Se ha añadido el tema SYS (para obtener la información interna de MQTT)
- Se ha añadido una plantilla mosquitto.sys que permite obtener información sobre el bróker (mensajes recibidos/enviados en total/en 1 min/5 min/15 min, carga de memoria, etc.).
- Comprobación del listener cada vez que se inicia el demonio

# 20/08/2024

- Se ha añadido un mensaje «online» y «offline» al iniciar y detener (de forma intencionada o no) el demonio en topic_racine/state
- Si tienes un dispositivo jeedom::monitor desde el complemento virtual, el complemento añadirá automáticamente el comando de estado (en línea o fuera de línea); si ya tienes este dispositivo, debes reiniciar la detección.
- Se ha corregido un error en la transmisión del tipo real del dispositivo (al transferir dispositivos entre Jeedom).
- Se ha corregido un error relacionado con la duplicación de la tarea de escucha de eventos
- En los dispositivos exportados, si el complemento de origen existe en el Jeedom de destino, Jeedom mostrará el icono del complemento.
- No se producen errores en los registros durante la transmisión de comandos (evita que Jeedom deje de funcionar si se detiene el demonio)
- Mejor gestión de los pedidos huérfanos
- Se ha corregido un error en la ejecución de comandos de tipo mensaje

# 12/08/2024

- Se ha corregido un error en el envío de dispositivos desde la ventana de configuración
- Añadir un botón para ver los registros de Mosquitto (si está en modo broker local)
- Actualización de la documentación para explicar mejor cómo sincronizar temas entre dos Mosquitto

# 10/08/2024

- Se ha corregido un error en el envío de las baterías (método sin llamada estática).

# 09/08/2024

- Mejora de la visualización de la ventana de configuración para los dispositivos transmitidos
- Se ha corregido un error relacionado con los comandos huérfanos durante la transmisión a través de MQTT

# 08/08/2024

- En el caso de los dispositivos que transmiten datos a través de MQTT, el complemento envía ahora cada noche el nivel de batería.
- El complemento para gestionar el nivel de batería transmitido entre Jeedom
- Gestión correcta de las órdenes de actualización en los widgets de los dispositivos comunicados a través de Jeedom
- Al enviar la solicitud de detección entre Jeedom, también se transmiten los valores de los comandos (ya no es necesario esperar a que se actualice el valor para que aparezca en el dispositivo de destino). Es necesario volver a enviar la solicitud de detección.
- Al transmitir dispositivos entre Jeedom, el complemento ahora gestiona el tipo real del dispositivo para que sea compatible con las aplicaciones móviles. Es necesario volver a realizar la detección.
- Se ha añadido una ventana de configuración general para la transmisión de datos entre dispositivos en Jeedom

# 05/08/2024

- Con Jeedom 4.4.8 o superior, existe la posibilidad de no enviar todos los dispositivos al broker MQTT, sino solo algunos (se debe configurar en los ajustes avanzados del dispositivo que se desea transmitir).
- Corrección de errores (especialmente para la compatibilidad con PHP 8)
- Discovery entre Jeedom (para que dos Jeedom se comuniquen entre sí mediante MQTT)
- Posibilidad de eliminar la suscripción a un complemento desde la página de configuración del mismo

# 22/03/2024

- Solución de un problema en PHP 8
- Corrección de un error en Debian 12

# 23/02/2024

- Eliminación de una comprobación de si el demonio se puede iniciar (se realiza al iniciar el demonio en todos los casos)

# 15/01/2024

- Preparación para Jeedom 4.4
- Mejora de la gestión de Mosquitto en Docker

# 27/10/2023

- Se ha corregido un error relacionado con el estado del demonio (aparecía como iniciado cuando en realidad no lo estaba).

# 05/10/2023

- Se ha corregido un error relacionado con el estado del brocker

# 02/10/2023

- Posibilidad de modificar la QOS predeterminada
- Corrección de errores
- Inicio de la incorporación del sistema de detección automática
- Mejora de la gestión de Mosquitto en modo local

# 22/03/2023

- Corrección de errores

# 07/03/2023

- Se ha añadido un sistema de detección automática para algunos módulos en fase beta (esphome, tasmota y shelly)
- Incorporación de la imagen de los módulos
- Corrección de un error en el ID del cliente (si hay varios Jeedom en el mismo broker)
- Soporte de un subnivel en los temas de equipamiento
- Corrección de errores

# 23/12/2022

- Se ha corregido un error relacionado con el tiempo máximo permitido para la instalación de las dependencias
- Incorporación de un sistema de plantillas de equipos (beta)

# 18/11/2022

- Se ha añadido un mensaje en el que se recomienda restablecer los permisos de las carpetas antes de instalar Mosquitto en caso de que se produzca el error **No se ha encontrado ninguna carpeta SSL**

# 13/11/2022

- Se ha añadido un botón que permite desinstalar un broker Mosquitto local en la página de configuración general del complemento
