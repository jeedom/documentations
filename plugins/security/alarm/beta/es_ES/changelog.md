# Registro de cambios de la alarma

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 08/12/2025

- Cambio de la etiqueta #trigger# por #alarm_trigger# para que sea compatible con Jeedom 4.5

>**IMPORTANTE**
>
> Atención: es necesario actualizar tus escenarios y las acciones de tus alarmas. Este cambio se debe a un conflicto entre las etiquetas de los escenarios y las etiquetas de las alarmas, que tenían el mismo nombre y, por lo tanto, se sobrescribían entre sí.

# 03/01/2024

- Preparación para Jeedom 4.4
- Se ha corregido un problema con la opción «separar zonas» al cambiar de modo
- Mejora de la interfaz

# 22/01/2020

- Mejora de los registros en caso de alarmas múltiples

# 21/10/2019

- Se ha corregido un error que se producía al crear un dispositivo

# 14/10/2019

- Se ha corregido un error que se producía al cambiar el nombre de un modo

# 28/04/2019

- Corrección de errores

# 23/04/2019

- Corrección de errores

# 17/01/2019

- Posibilidad de utilizar variables o cálculos para los tiempos de mantenimiento (s), activación y desactivación
- Actualización de la documentación

# 18/07/2018

- Actualización de la documentación
- Corrección de un error en el cambio de nombre de los modos
- Si la alarma ya está activada, el armado no la reactiva
- Se ha añadido una opción para la activación multizona (si otra zona entra en estado de alerta, se activa la alarma).
- Añadir una acción al reanudar la supervisión de un sensor
- Añadir la etiqueta #zona#
- Se ha añadido un botón para duplicar una alarma

# 06/03/2018

- Se ha añadido la gestión de pedidos huérfanos
- Si se desactivan los sensores, las acciones de activación «ok» ya no se activan.
- Corrección de errores
- Los detectores que tienen un tiempo de activación y que siguen activos tras dicho tiempo ya no activan la alarma, sino que activan un estado «KO», con supervisión de dicho detector excluido hasta que se restablezca la normalidad.

# 12/02/2018

- Se ha corregido un error relacionado con el desplazamiento de las acciones en los desencadenantes

- Posibilidad de añadir un tiempo de retardo de un activador antes de que se active la alarma

# 01/12/2017

-   Se ha corregido un error relacionado con la desactivación de los detectores

-   Gestión de las segundas en el tiempo de activación (JEED-63)

-   Repaso a la no activación de acciones inmediatas si
el plazo de activación está vacío o es nulo

-   Si, en el momento de la activación, un sensor está en estado de alerta y no tiene tiempo de retardo
de activación, por lo que la alarma se activa de todos modos, ignorando este sensor
(a menos que vuelva al estado de reposo)

-   Se ha añadido una acción de activación global (ya no se filtra por zona, sino que
Se recomienda utilizar esta opción en lugar de las acciones de
activación por zona)

-   Optimización del código

-   ATENCIÓN: la alarma ya no ejecuta las acciones inmediatas si no hay
¡¡¡¡¡No hay tiempo de activación!!!!!! ⇒ Cancelado

-   Posibilidad de filtrar la ejecución de las acciones en función de
modo de alarma

-   Se ha añadido el comando «pausa/reanudar»

-   Mejora de la interfaz de configuración
