# Registro de cambios de SMS

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

## 11/12/2026

- El código PIN y la clave API ya no aparecen en los registros al iniciar el demonio
- Corrección del corte de los SMS que contienen caracteres acentuados (UTF-8)
- Compatibilidad con emojis y caracteres especiales en los SMS enviados
- Ya no se solicitan los acuses de recibo (corrige un error en algunos módems, p. ej., el SIM7600)
- Un valor no válido en **Número máximo de caracteres por SMS** ya no impide el envío (se utiliza 140)
- El demonio ya solo lee la intensidad de la señal del módem una vez por ciclo.
- Módems sin memoria interna (`ME`): el error `CMS 321` al arrancar ya no se muestra como un error
- **Seguridad**: ahora los números autorizados se comparan de forma exacta (antes, un número que contuviera parte de un número autorizado podía utilizar las interacciones). Los números en formato internacional (`+33…`), con `00`, con espacios, o a nivel nacional (`06…`, `0470…`) siguen siendo reconocidos
- Los SMS de remitentes no numéricos (operador, servicios) nunca pueden activar una interacción; si está activada la opción **Permitir mensajes de números desconocidos**, ahora se transmiten a los comandos **Mensaje** y **Remitente**
- **Seguridad**: se comprueban y se escapan los parámetros de inicio del demonio; el puerto del módem ya no está abierto a todos los usuarios (`chmod 777`)
- Se ignoran los espacios y los separadores introducidos en el código PIN y en la pasarela SMS (SMSC).

## 08/09/2024

- Solución para la recepción de SMS

## 31/08/2024

- Compatibilidad con Debian 12
- Versión mínima requerida de Jeedom: 4.4.8

# 10/01/2024

- Se ha añadido un nuevo comando **Enviar mensaje a** que permite enviar un SMS a un número personalizado sin necesidad de crear el comando del contacto. Esto permite enviar un SMS a un número obtenido, por ejemplo, a través de un comando de información de otro dispositivo en Jeedom. Atención: no se realiza ninguna verificación del número, por lo que hay que introducir los números en formato internacional.
- Desactivación del control de flujo al conectarse al módem para evitar problemas con determinados módems (por ejemplo, el módem Lixee)
- Se han añadido dos nuevas opciones: **Permitir mensajes de números desconocidos** y **Añadir automáticamente los números desconocidos**; consulta la documentación.
- Se ha solucionado un problema por el que algunas claves GSM enviaban caracteres incorrectos al iniciar el demonio.

# 18/10/2022

- Actualización de la lista de comandos para Jeedom v4.3

# 20/07/2022

- Migración del demonio a Python 3

# 17/11/2020

- Optimizaciones generales
- Nuevo diseño de la lista de objetos
- Se ha añadido la etiqueta «Compatibilidad con la versión 4»

# 25/09/2019

- Migración a la interfaz de Jeedom v4

# 11/08/2019

- Compatibilidad con PHP 7.3

# 18/10/2018

- Mejora de la verificación del número del remitente
- Se ha corregido un error que se producía cuando el nivel de registro estaba configurado en «ninguno».

# 26/04/2018

- Actualización de la documentación

# 25/04/2018

- Corrección del enlace de la documentación
