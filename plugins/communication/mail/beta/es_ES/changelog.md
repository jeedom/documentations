# Registro de cambios por correo electrónico

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

- Recepción de correos electrónicos (IMAP): un dispositivo puede supervisar un buzón de correo y activar escenarios cada vez que se reciba un nuevo correo electrónico
    - Nueva pestaña «Recepción»: servidor, seguridad (SSL/TLS, STARTTLS), carpeta supervisada, marcar los correos como leídos
    - Filtros por remitente y asunto
    - Nuevos comandos de información: fecha de recepción, remitente, nombre del remitente, destinatario, texto, HTML, archivos adjuntos y asunto. El comando «Asunto» se actualiza en último lugar para que sirva de desencadenante, incluso en el caso de dos correos consecutivos con el mismo asunto.
    - Almacenamiento opcional de archivos adjuntos, con eliminación automática tras un número de días configurable
    - Recepción instantánea (IMAP IDLE) con reconexión automática; los correos recibidos mientras Jeedom está inactivo se procesan al reiniciarse
    - Nuevo demonio de recepción, que solo se inicia si al menos un dispositivo tiene la recepción activada (sin dependencias adicionales)
- Autenticación OAuth2 para Google (Gmail, Google Workspace) y Microsoft (Microsoft 365, Outlook.com, Hotmail), tanto para el envío (SMTP) como para la recepción (IMAP)
    - Nuevo campo «Autenticación» en los dispositivos, con los servidores ya rellenados
    - Inicio de sesión en la cuenta desde el dispositivo, renovación automática del acceso
    - Datos de identificación de las aplicaciones OAuth2 que hay que introducir en la configuración del complemento
- Se ha añadido una página de configuración del complemento y un botón «Configuración» en la página del complemento
- Las contraseñas IMAP y los accesos OAuth2 se cifran de forma nativa
- Actualización de la documentación
- Compatibilidad con imágenes personalizadas de los dispositivos (Jeedom 4.5)
- Cambio al modo «dependencias»

# 24/08/2024

- Actualización de la documentación

# 15/01/2024

- Preparación para Jeedom 4.4
- Mejor compatibilidad con PHP 8
- Actualización de la biblioteca de gestión de correos electrónicos

# 18/03/2022

- Actualización de la presentación de la pantalla de configuración de los dispositivos

# 06/04/2021

- Posibilidad de utilizar los servicios de Jeedom Cloud para el envío de correos electrónicos (en fase beta, limitado a 5 correos al día)

# 19/11/2020

- Nuevo diseño de la lista de objetos
- Se ha añadido la etiqueta «Compatibilidad con la versión 4»
- Actualización del icono del complemento

# 02/08/2019

- Compatibilidad con PHP 7.3

# 30/03/2018

- Corrección de la desaparición del icono
