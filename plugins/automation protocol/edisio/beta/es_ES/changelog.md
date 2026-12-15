# Registro de cambios de Edisio

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 14/12/2026

- Inicio del demonio: breve pausa (50 ms) entre el envío de las identificaciones de los módulos

# 11/12/2026

- Los dispositivos ya no se guardan cada noche si no se ha cambiado el tipo de pila.
- Actualización del complemento: se ignoran los dispositivos sin modelo conocido (ya no aparecen avisos de PHP)
- Visualización de un dispositivo: solo se recorre la carpeta de su modelo para mostrar las imágenes
- Envío al demonio: los errores (demonio detenido) ahora se indican en los registros del complemento
- Demonio: limpieza del código (sin cambios en el funcionamiento)
- Un módulo rechazado (bloqueado o incompleto) ya no interrumpe el procesamiento de los demás módulos recibidos al mismo tiempo
- Corrección de la imagen de los dispositivos sin imagen seleccionada y de las imágenes de la ventana «Estado».

# 21/03/2025

- Corrección de un error en el demonio (`AttributeError: 'dict' object has no attribute 'has_key'`)

# 02/02/2025

- Corrección de una fuga de memoria en Debian 11
- Compatibilidad con Debian 12
- Corrección de errores menores
- Versión mínima de Jeedom: 4.4
- Versión mínima: Debian 11

# 06/08/2020

- Corrección de errores

# 10/01/2020

- Se ha corregido un problema con la visualización de imágenes y modelos

# 11/09/2019

- Adaptación para Jeedom v4

# 13/08/2019

- Compatibilidad con PHP 7.3

# 15/01/2018

- Corrección de un error 500 al enviar los valores de la batería

# 18/10/2018

- Se ha corregido un error que se producía cuando el nivel de registro estaba configurado en «ninguno».
- Eliminación de los botones «Eliminar» y «Guardar» duplicados
