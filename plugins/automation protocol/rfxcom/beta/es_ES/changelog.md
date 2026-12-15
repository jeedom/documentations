# Registro de cambios de RFXcom

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

- Limpieza de código

# 21/11/2024

- Se ha corregido un error que podía saturar los registros

# 27/07/2024

- Se ha añadido compatibilidad con Debian 12 (se requiere la versión 4.4.7 de Jeedom para Debian 12)
- Corrección en la gestión de la detención del demonio en caso de problemas de configuración o de conexión con rfxcom

# 11/06/2024

- El complemento es menos estricto con el firmware del rfxcom (permite el uso de firmware no actualizado)
- Rediseño del demonio para corregir un problema de fuga de memoria en Debian 11 (gracias, @Mips2648)

# 03/01/2024

- Preparación para Jeedom 4.4

# 26/09/2022

- Se ha corregido un problema que se producía si el usuario había configurado de forma permanente en la ROM del RFXCom la activación de los protocolos

# 07/02/2022

- Solución al problema de instalación de las dependencias en Jeedom 4.2

# 03/02/2022

- Solución al problema de instalación de las dependencias en Jeedom 4.2
- Corrección de un error en los módulos de tipo 0x71 (gracias, @Doubledom)

# 08/02/2021

- Posibilidad de permitir únicamente determinados tipos de paquetes en el procesamiento de la información de un equipo (caso poco frecuente)
- Se ha corregido un error en la configuración 0x1A: el motor Somfy RTS, que en algunos casos podía no aparecer.

# 07/01/2020

- Corrección de errores y optimización (gracias, @Doubledom)

# 07/12/2020

- Se ha corregido un error en los dispositivos Somfy (ID de 8 en lugar de 6)

# 03/12/2020

- Corrección de errores en el proceso de actualización
- Corrección de la dirección del viento (división por 10 en exceso)

# 01/12/2020

- Corrección de errores

# 29/11/2020

- Corrección de errores en la gestión de las baterías
- Corrección de errores en el control de las estufas MCZ de 2 ventiladores
- Corrección de errores

# 26/11/2020

- Rediseño completo del demonio del plugin
- Migración a Python 3
- Compatibilidad total con todos los módulos RFXcom

ATENCIÓN: Esta actualización es importante y requiere volver a instalar las dependencias. También es posible que haya que volver a añadir algunos sensores.

# 27/05/2019

- Corrección de errores

# 02/10/2019

- Mejora de la función de detección de conexión del rfxcom

# 16/05/2019

- Corrección de un error en la interfaz

# 03/05/2019

- Eliminación del soporte MCZ de 3 ventiladores

# 30/04/2019

- Corrección de un error

# 29/04/2019

- Se ha corregido un error que se producía cuando el nivel de registro estaba configurado en «ninguno».
- Soporte para el MCZ de 3 ventiladores
- Actualización de la documentación

# 08/10/2018

- Corregir la comparación entre los protocolos «expected» y «wanted» en minúsculas

# 08/10/2018

- Revisión del inicio del demonio (por Sarakha)
- Compatible con la última versión de RFXCOM (de Sarakha)
- Separación en subprocesos de la escucha del socket y la clave RFXCOM (por Sarakha)

# 14/04/2018

- Se ha corregido un error por el que el demonio podía pasar por alto algunos mensajes si estos llegaban antes del envío a Jeedom, al mismo tiempo y con el mismo tipo de paquete.

# 17/03/2018

- Actualización de la documentación

# 28/02/2018

- Se ha corregido un error relacionado con el cambio de pilas

# 01-12-2017

- Los comandos de acción para los módulos de tipo mando a distancia son
creadas automáticamente
