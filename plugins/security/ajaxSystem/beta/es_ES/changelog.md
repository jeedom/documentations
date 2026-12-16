# Registro de cambios de Ajax Systems

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 16/12/2026

- Se ha eliminado el comando «Modo nocturno» de los grupos: Ajax no admite el modo nocturno por grupos (se aplica a toda la central), por lo que este comando fallaba sistemáticamente. Utiliza el comando «Modo nocturno» del hub. Recuerda actualizar los escenarios que lo utilizaban ([#58](https://github.com/jeedom/plugin-ajaxSystem/issues/58))

# 10/12/2026

- Compatibilidad con la autenticación de dos factores (2FA) de las cuentas de Ajax al iniciar sesión
- La contraseña de Ajax ya no se transmite sin cifrar (hachado SHA-256, tal y como exige la API de Ajax)
- Mensaje en el centro de mensajes cuando caduca la sesión de Ajax (7 días sin doble autenticación, 1 año con ella)
- Corrección del nivel de batería del hub, que se mostraba al 1 % tras una actualización
- Mejor gestión de grupos en sistemas con varios hubs
- Corrección de las actualizaciones en tiempo real de los grupos y su migración en instalaciones con varios hubs
- La sincronización continúa a pesar de que un dispositivo o un concentrador no se pueda leer, y la respuesta no válida se registra en el registro.
- La sincronización se ejecuta en segundo plano y espera 60 segundos cuando la nube de Jeedom limita el número de solicitudes, en lugar de fallar
- Corrección de la renovación de sesiones Ajax durante solicitudes simultáneas y tras el rechazo del token de sesión
- Mejor diagnóstico de los errores de conexión, sin mostrar los tokens en los registros

# 15/04/2026

- Gestión de equipos dobles (tipo interruptor doble)

# 12/01/2026

- Corrección de errores
- Mejora de la sincronización de los equipos

# 25/11/2025

- Incorporación del Fire Protect 2
- Incorporación del Fire Protect 2 plus

# 02/07/2025

- Incorporación del concentrador Superior Hub Hybrid (4G)

# 17/06/2025

- Incorporación del sistema «waterstop»
- Mejor gestión de las solicitudes en la nube
- Incorporación de códigos de eventos en el mando a distancia (Space Control)
- Incorporación de FireProtect2PlusSb
- Incorporación de KeypadTouchscreen

# 07/09/2024

- Versión mínima del núcleo 4.4
- Corrección de un error en determinadas configuraciones de equipos

# 01/09/2024

- Mejor limpieza de los pedidos de SIA
- Mejor gestión de eventos (los eventos de tipo alarma ahora se transmiten al hub)

# 10/08/2024

- Se ha corregido un problema con la ventana de inicio de sesión de Ajax, que en ocasiones podía aparecer debajo de la ventana de configuración del complemento.

# 07/08/2024

- Mejor gestión de eventos (si la fuente es el usuario y no el hub)
- Eliminación de la parte SIA (demasiado complicada de mantener y que funciona muy pocas veces)
- Se ha añadido compatibilidad con el módulo MotionCamPhod

# 06/01/2024

- Se ha corregido un problema con la instalación de las dependencias

# 03/01/2024

- Preparación para Jeedom 4.4
- Mejora de la gestión del SIA
- Corrección de errores

# 06/06/2023

- Incorporación del concentrador de fibra

# 23/08/2022

- Se ha añadido la gestión de grupos
- Mejora de la compatibilidad con el multitransmisor

# 09/06/2022

- Se ha desactivado la actualización automática de la información cada hora para limitar el número de solicitudes a Ajax y evitar que se supere el límite de cuota.

# 21/02/2021

- Se ha corregido un error relacionado con el protocolo SIA

# 05/01/2021

- Se ha corregido un problema con Socket

# 04/01/2022

- Optimización de la instalación de los edificios anexos
- Corrección de la gestión del color de los dispositivos
- Incorporación del Dual Curtain Outdoor
- Añadir interruptor de pared

# 11/12/2021

- Gestión del color de los módulos para mostrar la imagen correcta (es necesario volver a sincronizarlos)
- Se ha corregido un problema con las entradas externas de DoorProtect (es necesario eliminar los dispositivos y volver a sincronizarlos)
- Corrección de un problema en el demonio SIA
- Actualización de la documentación

# 02/12/2021

- Incorporación de comandos de encendido/apagado para los relés
- Incorporación de un demonio SIA para la recuperación local de determinada información (lee atentamente la documentación para la configuración)
- Añadir dispositivos compatibles

# 19/08/2021

- Desfase aleatorio del cron de actualización para intentar solucionar el problema «Has superado el límite de 100 solicitudes por minuto»

