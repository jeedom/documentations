# Registro de cambios del IPX 800 v4

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 20/02/2025

- Se ha corregido un problema relacionado con el envío de la orden de parada para las persianas enrollables
- Se ha corregido un error que se producía al realizar una copia de seguridad del IPX si el puerto no era el 80

# 26/08/2024

- Compatibilidad con persianas enrollables EnOcean
- Posibilidad de configurar el puerto de comunicación con la IP (por defecto, el 80)
- Compatibilidad con imágenes personalizadas de los dispositivos (Jeedom 4.5)

# 08/01/2024

- ¡¡¡¡¡ATENCIÓN!!!!!! Cambio en el funcionamiento de las persianas: se ha invertido el sentido; el complemento ya no indica el porcentaje de cierre, sino el porcentaje de apertura.
- Comprobación del código de respuesta del IPX durante un comando y, en caso de error, Jeedom volverá a intentar el comando 150 ms más tarde
- Preparación para Jeedom 4.4

# 07/02/2022

- Actualización para Jeedom 4.2

# 25/10/2021

- Añadir plantilla
- Compatibilidad con pulseUP y pulseDOWN para el control de las lamas de las persianas enrollables

# 06/07/2020

- Se ha corregido un error en la lectura del valor de la extensión 0-10 V

# 09/05/2020

- Se ha añadido compatibilidad con la extensión 0-10 V
- Optimización

# 30/12/2019

- Corrección de un error en el termostato
- Corrección de un error en la URL del evento que se debe proporcionar al IPX800

# 18/09/2019

- Optimizaciones

# 14/08/2019

- Corrección de un error en las plantillas
- Compatible con PHP 7.3

# 13/06/2019

- Incorporación de un sistema de copia de seguridad automática diaria del ipx800v4
- Compatibilidad con PWM solo en un color
- Se ha eliminado la necesidad de reiniciar el demonio cada vez que se realiza un cambio en los equipos (ahora, cuando modifiques un equipo, tendrás que reiniciar el demonio manualmente).

# 24/04/2018

-	Compatible con los sensores THL 9 a 14

# 19/03/2018

-   Corrección de los números de los sensores analógicos enOcean

# 05/03/2018

- 	Añadir el X-dimmer (no olvides marcar la casilla «G» en la configuración del complemento para las solicitudes de X-dimmer)

#  18/02/2018

-	Se ha añadido una opción a las solicitudes al IPX800 (posibilidad de seleccionar el tipo de solicitud para reducir la carga)

-   Mejoras en la compatibilidad con enOcean

-   Corrección de errores en la recuperación de la información de los
ampliaciones

-   Incorporación de la extensión VR

-   Optimización de la sincronización con el ipx800

-   Compatibilidad con los módulos THL

-   Incorporación de un motor de plantillas para la generación de comandos
