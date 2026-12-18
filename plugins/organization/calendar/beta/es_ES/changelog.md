# Agenda de cambios

>**IMPORTANTE**
>
>Si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 18/12/2026

- Se han corregido las fechas de la pestaña «Programación», que aparecían vacías (dd/mm/aaaa --:--) al modificar un evento desde un móvil o una tableta.
- El registro de depuración detalla las acciones de inicio y fin de cada evento y su transmisión al Core.
- Los errores detectados durante el procesamiento de un evento aparecen en el registro de Agenda.

# 11/12/2026

- Mejora del rendimiento: el recuento de ocurrencias se limita al intervalo solicitado
- Corrección de los días festivos más allá del año siguiente
- Corrección de avisos de PHP 8
- Se ha corregido un posible desfase de una hora en las repeticiones programadas tras el cambio al horario de verano

# 12/08/2026

- Se han corregido dos errores graves que podían producirse al restaurar una copia de seguridad
- Nuevo método para traducir la documentación y el registro de cambios

# 09/06/2026

- Actualización de la biblioteca `fullcalendar` de la versión 6.1.9 a la 6.1.20

# 08/06/2026

- Sustitución de jQuery por JavaScript nativo en las vistas de escritorio
- Bloqueo y confirmación del cierre de la ventana de edición de un evento que se está modificando
- Se han corregido varios errores de visualización en la lista de eventos
- Compatibilidad con las traducciones en el widget
- Versión mínima requerida del núcleo de Jeedom: 4.4.12

# 26/08/2024

- Se corrigió un error en la repetición de un evento cada hora
- Compatibilidad con imágenes personalizadas de los dispositivos (Jeedom 4.5)

# 23/01/2024

- Se corrigió un error al eliminar una ocurrencia de un evento recurrente

# 08/01/2024

- Preparándose para el apuro 4.4
- Los usuarios con derechos limitados ahora pueden realizar cambios desde el widget

# 01/12/2023

- Optimización del cálculo de las ocurrencias **Incluir/Excluir por fecha**

# 27/11/2023

- Actualización de la biblioteca `fullcalendar` de la versión 6.0.1 a la 6.1.9
- Se ha añadido una vista **Año**
- La vista seleccionada se guarda al guardar el equipo

# 17/03/2023

- Puesta a disposición de una API para listar, añadir, modificar y eliminar un evento.

# 22/12/2022

- Actualización de la biblioteca `fullcalendar` de la versión 3.10.5 a la 6.0.1
- Se ha añadido una vista **Planificación** que muestra todos los eventos de la semana
- Versión mínima requerida del núcleo de Jeedom: 4.2

# 25/01/2022

- Se corrigió un error que podía cambiar los eventos repetidos con una fecha de inicio o finalización entre las 2 a. m. y las 3 a. m
- Optimizaciones V4.2

# 02/12/2021

- Correcciones de errores
- Preparación para Jeedom 4.2
- Cambiar a la versión estable

# 08/11/2021

- Posibilidad de incluir / excluir fechas según todos los eventos de un diario

# 21/10/2021

- Adición del diseño de equipos en modo mesa

# 11/12/2020

- Actualización de la biblioteca de visualización del calendario *(corrige un error de visualización en el modo semanal)*

# 07/12/2020

- Se corrigió un error en el color de los eventos en la agenda en V4

# 29/10/2020

- Se corrigió un error en las repeticiones anuales y el sistema operativo de 32 bits

# 20/03/2020

- Corrección de errores en español

# 15/11/2019

- Correcciones de errores

# 23/10/2019

- Mejora de widgets

# 14/10/2019

- Interfaz mejorada

# 03/06/2019

- Correcciones de errores

# 13/05/2019

- Correcciones de errores

# 09/05/2019

- Correcciones de errores

# 28/04/2019

- Correcciones de errores

# 08/04/2019

- Correcciones de errores
- Interfaz mejorada

# 18/03/2019

- Al eliminar un evento ya no se ejecutan las acciones finales
- Interfaz mejorada
- Correcciones de errores

# 08/01/2018

- Se corrigió un error al incluir/excluir fechas si están excluidas/incluidas

# 14/10/2018

- Corrección de errores en eventos no repetidos

# 12/10/2018

- Agregar una reprogramación de todos los eventos todos los días a las 00:00

# 16/10/2018

- Corrección menor de interfaz
- Adición de orden para la inclusión / exclusión de fecha de los escenarios

# 15/10/2018

- Corrección de un error en la inclusión de la fecha

# 29/03/2018

- Corrección de un error en "hasta" si la repetición no es una simple repetición

# 26/03/2018

- Corrección de un error en las imágenes de la página de configuración
- Se ha corregido un error que se producía al calcular la periodicidad de los eventos cuando no se definía ningún límite.

# 02/03/2018

- Si hay un evento en curso cuando se reactiva la agenda, se lanzan las acciones de inicio

# 27/02/2018

- Eliminación de los comandos de activación/desactivación *(para desactivar un programa desde un escenario, ahora hay que utilizar la función de desactivación de equipos)*
