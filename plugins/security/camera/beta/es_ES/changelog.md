# Registro de cambios de la cámara

>**IMPORTANTE**
>
>Si no hay información sobre la actualización, es porque esta se refiere únicamente a cambios en la documentación, la traducción o el texto.

# 17/12/2026

- Se han añadido 37 modelos de cámaras UniFi Protect (de la G3 a la G6, gama AI) con su imagen y su perfil, y se ha corregido el nombre de los perfiles «G3 Dome» y «G4 Doorbell».

*Las siguientes modificaciones solo afectan a los equipos de tipo ONVIF:*

- Correcciones y mejoras en la biblioteca ponvif.
- Mejora de la gestión de la conexión (`getOnvifClient`).
- Guardar la URL del servicio detectado en lugar de darla por supuesta `/onvif/device_service`.

# 12/12/2026

*Las siguientes modificaciones solo afectan a los equipos de tipo ONVIF:*

- Correcciones y mejoras en la biblioteca ponvif.
- Añadir un botón (`Analyse`) que permite recuperar la configuración de la cámara.
- Añadir un botón (`Importer`) que permite recuperar los ajustes preestablecidos (presets) y la posición inicial (gotohome), así como crear automáticamente los comandos correspondientes.

# 03/08/2026

- Correcciones y mejoras menores
- Versión mínima requerida del núcleo de Jeedom: 4.4

# 23/07/2026

- Se ha añadido una opción para convertir los flujos H265 a H264
- Se ha corregido un error relacionado con el acceso a las grabaciones de vídeo
- Mejora en la gestión de los saltos de línea en el widget
- Incorporación de la cámara Reolink TrackMix
- Incorporación de la cámara Ubiquiti G5 Turret Ultra
- Corrección de la tarea de limpieza diaria *(detención de las transmisiones HLS obsoletas y rotación de la clave de acceso local)*
- Versión mínima requerida del núcleo de Jeedom: 4.3.1

# 24/01/2024

- Mejora del widget

# 17/01/2024

- Corrección de un error en el widget

# 16/01/2024

- Se ha corregido un error relacionado con el tamaño del widget en los diseños

# 05/01/2024

- Se ha corregido un error en la visualización de las cámaras en el móvil

# 03/01/2024

- Preparación para Jeedom 4.4

# 26/09/2023

- Compatibilidad con los comandos PTZ de ONVIF

# 10/02/2022

- Se ha corregido un problema por el que la clave API no se veía

# 31/01/2022

- Actualización de la llamada a la API

# 11/12/2021

- Compatibilidad con nuevas cámaras
- Se ha añadido un botón para ver una vista previa de la cámara en la página de configuración

# 31/08/2021

- Modificación para permitir la recuperación desde una función de otro complemento (se utilizará para un futuro complemento de Unifi Protect)
- Añadir la cámara Ubiquiti G4 bullet (atención: hay que activar las conexiones anónimas en la cámara)

# 04/02/2021

- Se ha corregido un problema por el que la recuperación de imágenes no se detenía aunque ya no se mostrara ninguna cámara.

# 29/11/2020

- Se ha corregido un problema de visualización de imágenes en los diseños

# 24/11/2020

- Nuevo diseño de la lista de objetos
- Se ha añadido la etiqueta «Compatibilidad con la versión 4»

# 30/08/2020

- Incorporación de la cámara Foscam FI9926P

# 07/07/2020

- Se ha corregido un problema con el puerto predeterminado de la URL del flujo de las cámaras Foscam. Gracias, @nebz.
- Se ha añadido la cámara Reolink RLC-410-5MP. Gracias, @Dorsad.
- Se ha añadido RocketCam (Freebox). Gracias, @JAG.

# 26/06/2020

- Incorporación de una cámara Dahua
- Añadir una cámara Foscam
- Desactivación de la detección de movimiento
- Se ha añadido el inodoro Panasonic NP502. Gracias, @Flobul
- Se ha añadido la cámara para iOS. Gracias, @Flobul.

# 16/06/2020

- Se ha corregido el problema al abrir el historial en modo flujo

# 14/06/2020

- Mejora del sistema de limpieza de los archivos de flujo de vídeo (atención: la función aún se encuentra en fase beta, por lo que es posible que nuestra configuración sea un poco demasiado agresiva)
- Se ha corregido un error en la recuperación de la información de movimiento de las cámaras Foscam HD
- Se ha corregido un problema que se producía cuando un usuario que no era administrador intentaba ver la transmisión de vídeo
- Se ha corregido un error de visualización en los diseños en modo «solo flujo».
- Corrección de errores

# 11/0/2020

- Añadir configuración
- Posibilidad de ver la cámara en streaming (y ya no imagen a imagen) - Beta
- Rediseño del sistema de preconfiguración de las cámaras

# 11/05/2020

- Vuelve la función de detección de ONVIF (gracias, @Aidom)
- Posibilidad de utilizar comandos (tipo script) para controlar las cámaras

# 17/10/2019

- Optimización de la función de limpieza de las carpetas de capturas de las cámaras

# 10/10/2019

- Corrección de un error en la grabación de vídeo en Debian 10

# 25/09/2019

- Corrección de un error en el RTSP en Debian 10

# 23/09/2019

- Corrección de errores
- Se ha añadido un campo para configurar las opciones de transmisión de vídeo (RTSP)

# 20/09/2019

- Corrección de errores

# 14/09/2019

- Se ha corregido un error por el que la tarea cronHourly del complemento de la cámara no se completaba.
- Se ha corregido un error en la vista previa del historial de capturas

# 28/08/2019

- Mejora de la compatibilidad con RTSP
- Corrección de errores

# 06/06/2019

- Se ha corregido un problema que se producía si había caracteres «&» en la URL del streaming RTSP
- Mejora de la seguridad en el flujo de vídeo
- Corrección de un problema si hay espacios en la URL del flujo de vídeo

# 21/01/2019

- Actualización de la documentación
- Se ha corregido un error en el panel

# 17/01/2019

- Actualización de la documentación
- Solución de un problema en la configuración de Wanscam q3(s)

# 15/01/2019

- Incorporación de la cámara Wanscam q3(s)
- Selección automática del modo en función de la URL de captura y del flujo de vídeo (RTSP)
- Corrección de errores
- Se ha añadido la sustitución de #username# y #password# en los comandos
- Se ha corregido un problema relacionado con las dependencias

# 01/06/2018

- Rediseño del panel: ahora se selecciona el número de cámaras por línea en la configuración del complemento, y su tamaño se calcula automáticamente.
- Mejora del widget en el móvil
- Compatibilidad con flujos de vídeo RTSP/MJPEG... Atención: dado que se realiza una conversión, solo debes utilizarlo si no tienes otra opción; es preferible utilizar instantáneas (son más rápidas y suponen menos carga para Jeedom).

# 03/04/2018

- Actualización de la documentación

# 10/03/2018

- Actualización de la documentación
- Optimización del código

# 05/03/2018

- Corrección de errores

# 12/02/2018

- Corrección de errores
- Se ha añadido una opción para desactivar toda la compresión de imágenes en Jeedom
