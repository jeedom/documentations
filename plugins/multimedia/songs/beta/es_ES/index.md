# Complemento de sonido

Este complemento permite interceptar determinadas solicitudes de TTS (que pasan por el TTS de Jeedom y solo por este) y sustituirlas por el sonido que elijas.

# Configuración

Este complemento no requiere ninguna configuración especial.

# Incorporación de sonido

Solo tienes que ir a Plugins → Multimedia → Sonidos, hacer clic en **Añadir** y, a continuación:

- **Nombre del sonido**: nombre del sonido para poder encontrarlo fácilmente.
- **ID*: identificador del sonido; se recomienda introducir aquí solo letras o números. Este identificador es el que habrá que utilizar en la solicitud TTS.
- **Sonidos**: Envía el sonido que se va a reproducir (la extensión del archivo debe ser ``mp3``, 50 MB como máximo).

# Uso

Una vez que hayas añadido el sonido, puedes incluirlo en el mensaje TTS ``#id#`` *(siendo «id» el identificador del sonido creado anteriormente)*.
