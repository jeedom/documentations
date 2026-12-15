# Registro de cambios: Anuncio Bluetooth

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 14/12/2026

- Nuevo modelo: Xiaomi LYWSD03MMC con firmware alternativo atc1441 o pvvx (medidas recibidas en modo «advertising», sin clave de emparejamiento)
- Nuevo modelo: cinta LED Triones RGB
- Nuevo modelo: sensor de temperatura y humedad BeeWi BBW200 (Otio)
- Nuevo modelo: persiana enrollable Schneider Wiser Odace

# 11/12/2026

- Corrección del botón **Añadir comando** en la pestaña Comandos
- Corrección de la lectura de la batería del Xiaomi LYWSD02

# 23/05/2025

- Corrección de la fuga de memoria en Debian 11
- Desactivación del reinicio automático del demonio por la noche

# 22/09/2024

- Se ha corregido un problema que se producía al reiniciar el demonio por la noche y que a veces impedía que se reiniciara correctamente.

# 02/09/2024

- Se ha añadido un reinicio del demonio por la noche (para reducir los problemas de memoria)

# 29/06/2024

- Se ha corregido un error en la función de excepciones de AJAX.

# 06/04/2021

- Eliminación de la comprobación de la versión de bluepy

# 20/11/2020

- Optimizaciones generales
- Nuevo diseño de la lista de objetos
- Se ha añadido la etiqueta «Compatibilidad con la versión 4»

# 30/08/2019

- Incorporación de una gestión de excepciones

# 22/08/2019

- Incorporación del Divoom Tivoo
- Mejoras menores

# 19/08/2019

- Se ha añadido un mensaje para recordar que hay que cambiar el nivel de la API en Jeedom si utilizas antenas
- Se han añadido algunos dispositivos DIVOOM (atención: es necesario reiniciar las dependencias). No lo añado en la gestión de dependencias porque se trata únicamente de dependencias específicas para ellos, por lo que no tiene sentido obligar a todo el mundo a reiniciar las dependencias.
- Incorporación del indicador de nivel de batería en los Cleargrass
- Mejoras menores

# 30/07/2019

- Se ha corregido un error en Dotti relacionado con la transición a Python 3

# 29/07/2019

- Correcciones menores
- Separación de los dispositivos desconocidos en la página de equipos
- Posibilidad de eliminar todos los dispositivos desconocidos con un solo clic (solo aquellos que no estén asignados a un objeto)
- Se ha corregido un error en el escaneo selectivo «Desconocido»
- Mejoras generales

# 20/07/2019

- Cambio de método para toda la gama Playbulb (una única configuración y elementos visuales); ya no hay dependencias respecto a las diferentes versiones (ahora, al incluirlo, se recuperan las direcciones de los diferentes métodos).
- Se ha añadido la función de pesaje V2 con peso e impedancia (y un montón de medidas calculadas). Gestión de usuarios para los cálculos (en el botón «Configuración avanzada»).
- Cambio de la versión V1 (habrá que volver a crear los usuarios), pero se obtiene algo más de información.
- En cuanto a las Playbulbs, recomiendo volver a incluir todos los dispositivos
- Se ha corregido un error en el gráfico de red en modo sin local
- Se ha corregido un error en la regeneración de los comandos bajo demanda
- Al realizar la incorporación, los campos de antena de emisión y recepción se rellenan automáticamente con los datos de la antena que ha permitido la incorporación.
- Cambio en el concepto de «presencia» (ya no es necesario utilizar «repetition» en todos los casos, ni «return state» ni «return state time»); ahora hay un comando de presencia por antena y por local, y un comando de presencia que depende de los demás.
- Ahora es posible ajustar el intervalo de escaneo y el número de escaneos cuando un dispositivo no es visible para marcarlo como ausente (mejora en la detección de presencia y, sobre todo, de ausencia).
- Posibilidad de actualizar todas las antenas con un solo clic
- Posibilidad de reiniciar todas las antenas con un solo clic
- Al actualizar el complemento, las antenas se actualizan y se reinician (a veces puede fallar).
- Funciona en modo de escaneo pasivo, salvo durante el proceso de aprendizaje (con la memoria de la configuración de Jeedom para identificar cada dispositivo)
- Migración a Python 3
- Modificación personalizada de bluepy, con una mejor gestión de errores (quizá ya no se cuelgue tanto en ProxMOW y VMware)
- Se ha añadido un tiempo de espera de conexión dentro del propio Bluepy para evitar que un intento de conexión se quede en bucle
- Si el demonio Local se encuentra en estado NOK, las presencias locales se ponen a 0
- Si una antena lleva más de un minuto sin comunicarse, los datos de presencia de dicha antena se ponen a 0
- Se ha añadido la posibilidad de recuperar las nuevas configuraciones sin actualizar el complemento
- Incorporación de un modo pasivo o activo para el escaneo
- Reorganización de la página «Equipamiento»
- Se ha añadido una opción de número de escaneos para tener en cuenta ausencias específicas del equipo (si se define, sustituirá a la opción global para ese equipo).
- Se ha añadido la posibilidad de definir con un solo clic todos los equipos conectados a una antena o a una sala.
- Posibilidad de elegir exactamente el tipo de producto que se quiere incluir en un escaneo (con la opción de seleccionarlos todos)

# 26/06/2019

- Incorporación del Xiaomi Cleargrass
- Incorporación del lywsd02 de Xiaomi
- Inicio de la gestión dinámica de modelos
- Comienzo de la reescritura de la gama Playbulb para que ya no haya diferencias en función de los firmwares
- Corrección de un error en el estado del demonio en determinados casos
- Desbloqueo de las funciones de actualización y retardo: cada usuario hace lo que quiere (pero con cuidado)
- Nota: ya no es necesario actualizar la página para los altavoces Xiaomi HT y Miflora: ahorro de batería, mejor alcance y más datos. Recomiendo no activar la actualización forzada, ya que ya no es necesaria, salvo que tu dispositivo parezca no anunciarse correctamente.

# 22/05/2019

- Actualización de la página de equipos para que cumpla con la versión 4.
- Mejora del higrotermógrafo de Xiaomi (ya no hace falta conexión para los datos). Gracias, @kipk
- Mejoras en Miflora (ya no es necesaria una conexión para los datos)

# 09/03/2019

- Se ha añadido la gestión automática del daemon en las antenas.
- Gestión de temperaturas negativas
- Corrección en la actualización de los NUT (información sobre la batería)

# 16/01/2019

- Se ha corregido un problema relacionado con el valor máximo posible de un comando

# 07/06/2018

- Mejora del script de dependencias.
- Se han eliminado las comprobaciones de dependencias, que, de todos modos, seguirán apareciendo en verde mientras tanto (recuerda ejecutar las dependencias durante la instalación).

# 06/04/2018

- Probable corrección de un error en la actualización de notificaciones en Hygrothermographe y Miflora (probablemente sea necesario reiniciar las dependencias para los usuarios afectados)

# 28/03/2018

- Añadir configuración de DreamScreen
- modificación del demonio para especificar los registros
- Modificación del reconocimiento de MI_SCALE V1
- Watchdog bluepy-helper (en fase de prueba)

# 10/02/2018

- Se ha corregido un error en la ventana modal del gráfico de red en caso de que un dispositivo no tuviera ningún objeto

# 01/03/2018

- Se ha añadido la configuración para el termómetro/higrómetro con pantalla de Xiaomi
- Incorporación de algunas configuraciones de Awox Mesh
