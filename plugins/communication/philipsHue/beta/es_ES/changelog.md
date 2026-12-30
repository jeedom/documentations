# Registro de cambios de Philips Hue

# Registro de cambios del complemento Philips Hue

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 30/12/2026

- Se ha corregido un error 500 en PHP 8 que impedía la actualización de los elementos cuando una lámpara devolvía coordenadas de color no válidas

# 11/12/2026

- Corrección de un error 500 al sincronizar una lámpara sin valor de luminosidad
- Sensores: eliminación de avisos de PHP y actualizaciones de comandos con un valor vacío cuando el puente no envía los datos
- Se ha añadido la imagen del TRADFRI Driver 30W

# 22/09/2024

- Corrección de un aviso que aparecía al iniciar el demonio
- Solución de un problema con Node.js 20
- Corrección de un aviso

# 13/08/2024

- Se ha corregido un error en la detección del estado del demonio
- Mejora de los controles de activación y desactivación de los sensores
- Gestión de módulos con varios servicios iguales (como los módulos con doble salida de relé)
- Optimización del demonio

# 28/02/2024

- Mejor gestión de los casos en los que dos escenas tienen el mismo nombre
- Se han añadido las imágenes que faltaban en los módulos

# 10/02/2024

- Corrección de errores

# 07/02/2024

- Se ha corregido un error que modificaba la configuración de los controles de las habitaciones, los grupos de luces y las zonas durante la sincronización.

# 25/01/2024

- Mejora de la gestión de las transiciones

# 24/01/2024

- Se ha corregido un error que, en algunos casos, podía provocar que los eventos se repitieran.

# 19/01/2024

- Solución provisional para corregir el error de luminosidad al activar el API v2 de Hue

# 17/01/2024

- Restablecimiento de la intensidad luminosa anterior al encender
- Incorporación de transiciones en las zonas, estancias y luces agrupadas
- Rediseño completo de la creación de controles: ya no es necesario realizar ninguna configuración para que tu lámpara tenga los controles adecuados, todo viene del puente
- Incorporación del comando «alerta»
- IMPORTANTE: para aquellos que tengan enchufes, es posible que se produzca un error durante la sincronización; por lo tanto, hay que eliminar el comando de estado de los enchufes y volver a iniciar la sincronización.

# 16/01/2024

- Se han añadido imágenes de los productos HUE (LTV001, LTA011, LTA009, 5047431P6, 929003479601)

# 15/01/2024

- Mejora de la gestión de las transiciones
- LTC002 (Hue Ambiance Ceiling)

# 10/01/2024

- Compatibilidad con escenas en las zonas

# 08/01/2024

- Reescritura completa del complemento para utilizar la API Hue 2.0
- Necesita una resincronización para funcionar
- ATENCIÓN: En el caso de los sensores, los comandos cambian por completo, por lo que es necesario revisar tus escenarios
- IMPORTANTE: algunos comandos ya no estarán disponibles en esta nueva versión, entre ellos las alertas, el arcoíris y las animaciones.
- IMPORTANTE: Las escenas ahora son del tipo «acción otra», por lo que hay un comando «no escena».
- MUY IMPORTANTE: Solo el puente v2 es compatible; si tienes el puente v1, no debes actualizarlo bajo ningún concepto, ya que Philips Hue no ha adaptado la API v2 al puente v1.


# 04/10/2021

- Añadir módulo
- Corrección de errores

# 16/06/2021

- Corrección de «adaptive_light» por «adaptive_lighting»

# 07/06/2021

- Incorporación de una animación «adaptive_light»
- Se ha corregido un problema relacionado con la detección de escenas en el segundo puente Hue

# 15/03/2021

- Incorporación de la bombilla Hue White Bulb A67 E27 de 1600 lm
- Optimizaciones y correcciones de errores
- Modernización de la interfaz
- Optimización de imágenes
- Incorporación del nuevo interruptor regulador Hue
- Incorporación del enchufe inteligente (solo encendido/apagado; por el momento, sin información sobre el estado)

# 11/12/2020

- Se ha corregido un error de sobrecarga de la CPU al desactivar un sensor (es necesario reiniciar el demonio tras la actualización para aplicar la corrección)

# 25/06/2020

- Compatibilidad con varios puentes (2 por el momento)

# 11/05/2020

- Se ha añadido un comando para saber si se puede acceder a la bombilla o no

# 02/01/2020

- Añadir imagen para las bombillas genéricas

# 10/10/2019

- Se ha corregido el reinicio a 0 del estado de la lámpara al volver a encenderla

# 23/09/2019

- Corrección de errores
- Optimizaciones

# 01/08/2019

- Compatibilidad con el Feller EDIZIOdue colore
- Mejora de los registros de sincronización

# 24/04/2019

- Se ha añadido un botón para eliminar un comando
- Corrección de las configuraciones de las bombillas de Ikea (atención: hay que eliminarlas de Jeedom y volver a sincronizarlas)

# 20/04/2019

- Compatibilidad con el SML002
- Compatibilidad con la información de estado de los enchufes OSRAM SMART (atención: requiere una nueva incorporación)

# 17/01/2019

- Incorporación de la lámpara LTC016
- Se ha añadido un botón de sincronización en la página de gestión de equipos

# 16/01/2019

- Incorporación de la configuración de luces genéricas, tanto de colores como sin colores
- Compatibilidad con Niko de 4 botones
- Corrección de errores

# 15/01/2019

- Actualización de la documentación
- Se ha corregido un error relacionado con el estado de los botones al reiniciar el puente
- Incorporación de la tira de luces Hue para exteriores

# 16/10/2018

- Se ha corregido un error relacionado con la inversión de la presencia en el sensor de movimiento (para los ya creados, habrá que marcar la casilla de inversión en la línea del comando «Presencia»).

# 12/10/2018

- Se ha corregido un error relacionado con el estado de las habitaciones (encendida/apagada) cuando no hay ninguna lámpara de color en ellas.
- Incorporación del RB 145
- Incorporación de LPT003

# 09/07/2018

- Incorporación del Living White Plug

# 27/06/2018

- Corrección de errores (gracias, @mixman68)

# 31/05/2018

-	LTC001 (Hue Ambiente de techo)

# 14/04/2018

- Corrección de la hora de los valores de los sensores
- Panel FLOALT WS 30 x 90
- Bombilla TRADFRI E14 WS opalina 400 lm
-	TRADFRI E27 WS opalino 980 lm
-	TRADFRI E27 color 600 lm

# 23/02/2018

-	Bombilla TRADFRI E27 W opalina 1000 lm
-	Bombilla TRADFRI GU10 WS 400 lm
-	Bombilla TRADFRI E27 opalina 1000 lm

# 21/01/2018

- Transición al nuevo sistema de documentación
- Incorporación del modelo MWB001
- Incorporación del modelo ltw010
- Incorporación del modelo OSRAM
- Incorporación del modelo TRADFRI bombilla GU10 W 400 lm

# 20/11/2017

- Incorporación del modelo LCT015

# 28/03/2017

- Se han añadido animaciones de amanecer y atardecer (atención: todas las
(las lámparas no son necesariamente compatibles)

# 21/01/2017

- Compatibilidad con Hue Motion
- Compatibilidad con Hue Tap
- Corrección de escenas
- Corrección del desajuste de colores
- Añadir imágenes de los módulos
- Compatibilidad con más módulos
- Incorporación de la gestión de la temperatura del color
