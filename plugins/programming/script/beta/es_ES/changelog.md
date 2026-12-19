# Script de registro de cambios

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 19/12/2026

- Corrección del error `content-hash` al reinstalar las dependencias de Script. Si tus comandos HTML dejan de funcionar, vuelve a ejecutar las dependencias del complemento tras la actualización, aunque su estado sea «OK».

# 11/12/2026

- Uso de `python3` para scripts de Python sin shebang (corregido `python: not found` en Debian 13)

# 28/05/2026

- Correcciones en las condiciones de los pedidos JSON

# 15/04/2026

- Se ha corregido el error de visualización de las opciones para el tipo «HTTP» al crear un comando cuando en ese momento se ha seleccionado el tipo «script».
- Compatibilidad con la directiva «shebang» para los comandos de scripts
- Actualización de la documentación

# 26/11/2025

- Compatibilidad con imágenes personalizadas de los dispositivos (Jeedom 4.5)

# 01/07/2024

- Corrección de errores
- Aislamiento del sistema de actualización de equipos mediante cron para aumentar su fiabilidad

# 06/05/2024

- Cambio interno para evitar efectos secundarios no deseados. La función «refresh» de la clase *script* ha pasado a llamarse «refreshAllInfo» y la de la clase *scriptCmd* ha pasado a llamarse «refreshInfo». Si utilizabas estos métodos en tus escenarios de bloques de código, debes corregirlos.

# 11/01/2024

- Se ha corregido un error en la actualización de los comandos de información durante una acción

# 10/01/2024

- Se ha corregido un error en las solicitudes HTTP de tipo GET

# 08/01/2024

- Preparación para Jeedom 4.4
- Eliminación del editor de scripts integrado para pasar a utilizar el del núcleo
- Compatibilidad con etiquetas en las URL de los pedidos de tipo XML, JSON y HTML, tal y como ya ocurría con los pedidos HTTP.
- Mejor compatibilidad con JSON en las acciones de tipo http, json y xml (lee atentamente la documentación para saber cómo hacerlo)

# 17/10/2022

- Actualización de la lista de comandos para Jeedom v4.3

# 24/06/2020

- Corrección de la interfaz

# 14/05/2020

- Se ha corregido un error en la actualización de los comandos de información tras una acción
- Traslado de los scripts de «core/recursos» a «data» (actualización importante que hay que realizar y que, de no hacerse, podría provocar la pérdida de todos los scripts en futuras actualizaciones del núcleo)

# 12/05/2020

- Posibilidad de añadir un retraso en la actualización de los comandos de información tras una acción

# 31/03/2020

- Corrección de errores

# 01/08/2019

- Compatibilidad con PHP 7.3

# 05/06/2018

- Mejora de la seguridad del directorio de recursos

# 25/05/2018

- Mejora de la interfaz
- Añadir un mensaje si el JSON no es válido o no se puede descodificar
- Se ha añadido un campo para configurar los controles de tipo «select»

# 25/04/2018

- Actualización de la documentación
- Al guardar el script, ya no se cierra la ventana de edición del mismo

# 30/03/2018

- Corrección de la desaparición del icono

# 13/03/2018

- Corrección de errores en la actualización automática de los comandos
