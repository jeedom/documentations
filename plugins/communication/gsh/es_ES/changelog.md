# Registro de cambios de Google Smarthome

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 15/12/2026

- Actualización de la biblioteca JWT (parche de seguridad)
- Compatibilidad con la nueva API de Market para la configuración de Google Home
- Autenticación segura en la nube de Jeedom a través de la sesión del Core

# 24/08/2026

- Actualización de las traducciones
- Corrección de errores

# 11/06/2025

- Incorporación del tipo «decodificador»
- Se ha añadido la consideración de los diferentes modos en un dispositivo de tipo termostato
- Corrección de un error en PHP 8
- Corrección de la gestión del MFA

# 06/11/2024

- Corrección de un error en PHP 8
- Mejor gestión de los modos

# 24/10/2024

- Se ha corregido un error en los dispositivos de tipo «modo»
- Corrección en los equipos de tipo termostato
- Se ha corregido un error en la lectura del valor de humedad

# 11/08/2024

- Compatibilidad con los interruptores de palanca

# 09/05/2024

- Corrección de errores

# 29/04/2024

- Corrección de un error con Jeedom 4.4
- Versión compatible únicamente con Jeedom 4.4 o superior

# 03/01/2024

- Preparación para Jeedom 4.4
- Mejora de la compatibilidad con las luces
- Corrección de errores
- Mostrar solo los dispositivos activos

# 14/10/2023

- Se ha añadido el tipo «Barra de sonido»
- Se ha corregido un error en la autenticación en modo autónomo (gracias, @bad)
- Mejora en la gestión de la temperatura de color (gracias, @apern)
- Corrección de errores

# 12/09/2022

- Se ha corregido un error en la respuesta de los sensores (atención: todavía no aparece nada en Google Home ni hay respuesta de voz; hay que esperar a que Google termine la implementación).
- Se ha añadido la gestión del modo Eco para los termostatos. Gracias, @Corentin3011

# 02/06/2022

- Optimización del proceso de giro de la llave API

# 17/05/2022

- Actualización de la documentación

# 12/05/2022

- Mejor gestión de los gráficos de enlace cuando se utiliza un dispositivo, un comando o un escenario en Google Smarthome
- Actualización de la documentación

# 27/09/2021

- Posibilidad de bloquear cualquier consulta de Google en función de una condición
- Posibilidad de no introducir ningún código al solicitar el desbloqueo de una cerradura

# 05/04/2021

- Migración a Node.js 14

# 02/03/2021

- Añadir un nuevo tipo de dispositivo
- Posibilidad de activar la rotación automática de la clave API
- Corrección de errores

# 25/09/2020

- Corrección de errores en la respuesta tras la activación de la alarma

# 21/09/2020

- Mejora de la compatibilidad con los termostatos (que no proceden del complemento «thermostat»)
- Mejora de la ventana de configuración de los dispositivos de Google Smarthome
- Corrección de errores

# 02/08/2020

- Corrección de errores

# 07/07/2020

>**IMPORTANTE**
>
>Es IMPRESCINDIBLE volver a solicitar la sincronización de los dispositivos y reenviar la configuración al Market desde Jeedom para que el complemento funcione

>**IMPORTANTE**
>
>Esta actualización es importante y, a pesar de las numerosas pruebas realizadas, puede contener errores. Haremos todo lo posible por corregirlos lo antes posible.

- Rediseño del complemento para que admita más tipos (atención: puede haber regresiones que no se hayan detectado durante la fase de pruebas)
- Se han añadido numerosos tipos
- Se han añadido numerosas acciones e información

# 25/05/2020

- Se ha corregido un problema con la respuesta en caso de que haya un código para el pedido y este sea incorrecto
- Se ha añadido una opción para solicitar a Google una confirmación al realizar un comando.
- Eliminación de un mensaje de error falso al guardar

# 15/05/2020

- Activación por defecto de la ejecución local en casa

# 15/05/2020

- Migración a los nuevos servidores (actualización obligatoria para poder añadir o eliminar nuevos dispositivos)

# 07/05/2020

- Mejora de la instalación de las dependencias

# 04/05/2020

- Optimizaciones

# 30/04/2020

- Se ha corregido un error en la sincronización de los dispositivos

# 29/04/2020

- Corrección de errores

# 28/04/2020

- Corrección de errores
- Optimización general

# 23/01/2020

- Mejora de la compatibilidad con los termostatos (posibilidad de elegir cualquier comando de calefacción/refrigeración/apagado)
- Compatibilidad con la temperatura de color
- Preparación del soporte para la sincronización sin caché

# 11/12/2019

- Mejora en la gestión de los ventiladores (ahora solo encendido/apagado)
- Se ha añadido compatibilidad con campanas extractoras
- Actualización de la documentación

# 15/10/2019

- Envío automático de la configuración al mercado durante la instalación

# 26/08/2019

- Corrección de errores

# 23/08/2019

- Actualización de la documentación

# 08/06/2019

- Actualización de la documentación

# 03/06/2019

- Corrección de errores
- Actualización de la documentación
- Se ha añadido información sobre el estado de la suscripción a los servicios de voz

# 31/05/2019

- Actualización de la documentación
- Corrección de errores
- Añadir tipo
- Posibilidad de obtener información sobre los tipos genéricos necesarios al hacer clic en la etiqueta NOK
- IMPORTANTE: a partir del 1 de junio de 2019, los servicios de voz pasarán a ser de pago. Puedes consultar tu estado en tu página de perfil del Market, en la pestaña «Mis servicios».

# 13/05/2019

- Actualización de la documentación

# 09/05/2019

- Inversión de la inversión de las persianas (para adaptarse a Google)
- corrección de errores
- compatibilidad con nuevos tipos de equipos
- diversas mejoras

# 24/04/2019

- Corrección de errores

# 08/02/2019

- Compatibilidad con los modos de alarma en Jeedom (todavía no funciona en Google...)
- Incorporación de la función de inversión en las contraventanas y las persianas
- Añadir televisores (requiere Jeedom 3.3.x o superior)
- Se ha añadido el control de volumen y de reproducción multimedia (detener, pausar, reproducir, siguiente, anterior) para el tipo de altavoz (requiere Jeedom 3.3.x o superior)
- Se ha corregido un problema por el que la transmisión no se desactivaba al desactivar un dispositivo

# 07/01/2018

- Actualización de la documentación
- Se ha añadido una opción para invertir la apertura y el cierre de las persianas
- Incorporación de opciones para el termostato
- Compatibilidad con el estado de aplazamiento
- Soporte para una confirmación durante una acción (atención: el modo de validación tiene un error por parte de Google; el modo de código funciona)
- Incorporación de sensores (todavía no funciona, no hay documentación por parte de Google)
- Incorporación de persianas
- Añadir ventanas (todavía no funciona, no hay documentación al respecto por parte de Google)
- Añadir puertas (todavía no funciona, no hay documentación al respecto por parte de Google)

# 25/11/2018

- Actualización de la documentación

# 04/10/2018

- Compatibilidad con persianas (atención: no es oficial por parte de Google)

# 31/07/2018

- Corrección de errores

# 17/07/2018

- Actualización de la documentación

# 10/07/2018

- Corrección de errores

# 06/07/2018

- Corrección de errores
