# Complemento de cámara

# Descripción

Complemento que permite crear y gestionar cámaras wifi (visualización y grabación).

# Configuración del complemento

Una vez instalado el complemento, solo tienes que activarlo. Hay que introducir algunos parámetros en la configuración del complemento:

-   **Ruta de los archivos**: indica la ruta en la que Jeedom debe almacenar las imágenes que captura de tus cámaras (no se recomienda modificarla). Si la ruta no se encuentra en la carpeta de instalación de Jeedom, no podrás visualizar las capturas en Jeedom.
-   **Tamaño máximo de la carpeta de grabación (MB)**: indica el tamaño máximo permitido para la carpeta en la que se guardan las capturas (no se recomienda modificarlo). Si se alcanza este límite, Jeedom eliminará las capturas más antiguas.
-   **El complemento de cámara debe reaccionar ante las interacciones**: palabras clave o frases a las que el complemento reaccionará a través de las interacciones de Jeedom.
-   **Panel**: permite mostrar el panel (Menú Inicio → Cámara) y tener una vista general de todas tus cámaras (véase más abajo). No olvides activar el panel en la configuración del complemento para poder acceder a él más adelante.

## Compatibilidad

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=camera) la lista de módulos compatibles con el complemento

# Configuración de los dispositivos

## Equipamiento

Aquí tienes la información principal de tu cámara:

-   **Nombre del equipo de cámara**: nombre de tu equipo de cámara.
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo.
-   **Activar**: permite poner en funcionamiento tu equipo.
-   **Visible**: lo muestra en el panel de control.
-   **IP**: la dirección IP local de tu cámara.
-   **Puerto**: el puerto al que se debe conectar la cámara.
-   **Protocolo**: el protocolo de comunicación de tu cámara (http o https).
-   **Nombre de usuario**: nombre de usuario para iniciar sesión en la cámara (si es necesario). Atención: el complemento no admite caracteres especiales (por lo tanto, hay que limitarse a números y letras en minúsculas o mayúsculas).
-   **Contraseña**: contraseña para iniciar sesión en la cámara (si es necesario). Atención: el complemento aplica el método url_encode al nombre de usuario y a la contraseña, lo cual es obligatorio para algunas cámaras, pero puede causar problemas en otras. Si tienes algún problema, prueba sin caracteres especiales (limítate a números y letras minúsculas y mayúsculas).
-   **URL de la captura**: URL de la «captura» de la cámara. Varía en función de las cámaras. Ten cuidado de no introducir una URL de transmisión, ya que podrías provocar un fallo en Jeedom. Puedes añadir las etiquetas \#username\# y \#password\#, que se sustituirán automáticamente por el nombre de usuario y la contraseña al utilizar este comando.
-   **URL de la transmisión**: URL de la transmisión de vídeo de la cámara de tipo ``rtsp://#username#:#password#@#ip#:554/videoMain`` (ejemplo para las cámaras Foscam).
-   **Transmisión RTSP**: si estás en modo de transmisión de vídeo (URL de la transmisión introducida), podrás ver la cámara en forma de transmisión de vídeo en lugar de imagen por imagen. Atención: esta opción consume muchos recursos y hace que la primera imagen tarde mucho en aparecer.
-   **Convertir el flujo RTSP a x264**: si tu cámara está configurada con el códec de vídeo H265, se convierte sobre la marcha a H264. Atención: esta opción consume muchos recursos y aumenta el retraso.
-   **Vista previa**: permite comprobar si Jeedom recoge correctamente el flujo de vídeo (no olvides guardar antes de realizar la prueba para comprobar si tus cambios funcionan)
-   **Opción de transmisión de vídeo**: si estás en modo de transmisión de vídeo (URL de la transmisión introducida), puedes pasar aquí parámetros adicionales a ffmpeg y avconv (solo para expertos)
-   **Modelo**: permite seleccionar el modelo de la cámara. Atención: si lo cambias, se sobrescribirán tus ajustes de configuración.

Los parámetros ONVIF:
-   **Puerto ONVIF**: el puerto utilizado para ONVIF
-   **Token de perfil**: token que se utiliza para ejecutar comandos a través de ONVIF
-   **Velocidades X, Y y Z**: velocidad de movimiento del PTZ (entre 0 y 1)
-   **Retardo antes de la orden de parada (en ms)**: retardo antes de la orden de parada del PTZ
    - Hay que introducir el comando «Stop» en cada comando de movimiento PTZ, en el campo previsto para ello.

> **NOTA**
>
> Puedes encontrar [aquí](https://www.ispyconnect.com/cameras) configuraciones para bastantes cámaras, por lo que podrás integrar tú mismo tu cámara en Jeedom si no aparece en la lista

## Imagen

En esta sección puedes configurar la calidad de la imagen. De hecho, Jeedom reduce el tamaño de la imagen o la comprime antes de enviarla a tu navegador. Esto permite que las imágenes se muestren con mayor fluidez (ya que pesan menos). También en esta sección puedes configurar el número de imágenes por segundo que se van a mostrar. Todos los ajustes se pueden seleccionar para: móvil/ordenador y miniatura/normal.

-   **Actualización(es)**: tiempo en segundos entre la visualización de dos imágenes (aquí puedes introducir valores inferiores a 1).
-   **Compresión (%)**: cuanto menor sea el valor, menor será la compresión de la imagen; al 100 % no se aplica ninguna compresión.
-   **Tamaño (% - 0: automático)**: cuanto mayor sea el porcentaje, más se acercará el tamaño a la original de la imagen. Al 100 % no se produce ningún cambio en el tamaño de la imagen.

> **NOTA**
>
> Si estableces una compresión del 0 % y un tamaño del 100 %, Jeedom no modificará la imagen en modo normal. Esto no se aplica en el modo miniatura, donde el tamaño máximo de la imagen es de 360 píxeles.

## Captura

-   **Duración máxima de una grabación**: duración máxima de las grabaciones.
-   **Convertir siempre en vídeo**: obliga a Jeedom a convertir siempre las grabaciones en vídeo antes de guardarlas.
-   **Número de fotogramas por segundo del vídeo**: número de fotogramas por segundo de los vídeos.
-   **Borrar todas las capturas de la cámara**: borra todas las capturas y grabaciones de la cámara.

## Suministro eléctrico

-   **Comando ON**: Comando que permite encender la cámara.
-   **Comando OFF**: Comando que permite cortar la alimentación de la cámara.

## Controles

-   **ID** del comando (utilizarlo con los comandos de tipo «info» para, por ejemplo, enviar la información sobre el movimiento de la cámara a Jeedom a través de la API; ver más abajo)
-   **Nombre** del comando, con la posibilidad de sustituir el texto por un icono (para eliminarlo, hay que hacer doble clic en el icono en cuestión)
-   **Tipo** y subtipo del comando
-   **Solicitud** que se debe enviar a la cámara para que realice una acción (cambio al modo nocturno, PTZ, etc.). Puedes utilizar las etiquetas \#username\# y \#password\#, que se sustituirán automáticamente por el nombre de usuario y la contraseña al utilizar este comando.
-   **Comando de parada**: en el caso de las cámaras PTZ, suele haber un comando que detiene el movimiento; aquí es donde hay que especificarlo
-   **Mostrar**: permite mostrar o no el comando en el panel de control
-   **Configuración avanzada (ruedecillas dentadas)**: permite visualizar la configuración avanzada del control (método de registro histórico, widget, etc.)
-   Probar: permite probar el comando
-   **Eliminar (signo -)**: permite eliminar el comando

# El widget

En esta pantalla se muestra la imagen de la cámara, los controles definidos en la configuración, el botón para hacer una captura, el botón para iniciar la captura de varias imágenes y el botón para desplazarse por dichas capturas.

> **CONSEJO**
>
> En el panel de control y en la pantalla principal es posible cambiar el tamaño del widget para adaptarlo a tus necesidades.

Al hacer clic en la imagen, esta se muestra en una ventana y en un formato más grande.

Si haces clic en el último comando para ver las capturas, se mostrarán estas.

Aquí encontrarás todas las capturas organizadas por día y, a continuación, por fecha; para cada una de ellas, puedes:

-   Para verla más grande, haz clic en la imagen
-   descargarla
-   eliminarla

En el móvil, el widget es un poco diferente: si haces clic en la imagen de la cámara, aparecerá una versión ampliada de la misma con los controles disponibles.

# Los paneles

El complemento de cámaras también pone a tu disposición un panel que te permite ver todas tus cámaras de un solo vistazo; puedes acceder a él desde Inicio → Cámaras.

> **NOTA**
>
> Para poder utilizarla, hay que activarla en la página de configuración del complemento.

Por supuesto, también está disponible en el móvil a través del complemento → Cámara.

# Grabación y envío de capturas

Este comando, algo específico, permite, tras realizar una captura de pantalla, enviarla (compatible con el complemento de Slack, correo electrónico y transferencia).

La configuración es bastante sencilla: solo tienes que llamar a la acción de envío de captura (denominada «Grabación») en un escenario. En la sección del título, introduces las opciones.

Por defecto, basta con introducir el número de capturas deseadas en el campo «número de capturas u opciones», pero puedes ir más allá con otras opciones (consulta los detalles más abajo en «opciones avanzadas de capturas»). En la sección de mensajes, solo tienes que indicar el comando del complemento (actualmente Slack, correo electrónico o reenvío) que se encarga de enviar las capturas. Puedes introducir varios, separados por &&.

## Opciones avanzadas de captura

-   ``nbSnap`` : número de capturas; si no se especifica, las capturas se realizan hasta que se solicite detener la grabación o apagar la cámara
-   ``delay`` : intervalo entre dos capturas; si no se especifica, el intervalo es de 1 s
-   ``wait`` : tiempo de espera antes de iniciar las capturas; si no se especifica, no se realiza ningún envío
-   ``sendPacket`` : número de capturas que activan el envío de un paquete de capturas; si no se especifica, las capturas solo se enviarán al final
-   ``movie=1`` : una vez finalizada la grabación, las imágenes se convierten en vídeo
-   ``sendFirstSnap=1`` : envío de la primera captura de la grabación

> **Ejemplos**
>
> nbSnap=3 delay=5 ==> envía 3 capturas realizadas con un intervalo de 5 segundos (envío activado mediante el escenario) movie=1 sendFirstSnap=1 graba un vídeo hasta que se ejecute el comando «Detener grabación», que debe insertarse en el escenario. El vídeo se almacenará en tu Jeedom.

# Envío de la detección de movimiento a Jeedom

Si tienes una cámara con detección de movimiento y quieres transmitir las imágenes a Jeedom, esta es la URL que debes introducir en tu cámara:

``https://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_CAMERA#&plugin=camera&type=event&id=#CMD_ID#&value=#VALUE#``

Por supuesto, antes de crear un comando de tipo «info» en tu cámara, es necesario

# Preguntas frecuentes

>**¿Dónde están las grabaciones?**
>
>Por defecto, las grabaciones se encuentran en plugins/camera/data/records/*ID\_CAM*; ten en cuenta que esto puede variar si has configurado Jeedom para que las guarde en otra ubicación.

>**¿No consigues configurar los dispositivos?**
>
>A través de SSH o en Administración -> SO/BD -> Sistema, haz lo siguiente: ``dpkg --configure -a``.

>**¿Qué requisitos debe cumplir mi cámara para que sea compatible con Jeedom (si no figura en la lista de compatibilidad)?**
>
> La única condición es que la cámara tenga una URL que muestre una imagen (sí, una imagen, no un flujo de vídeo).
