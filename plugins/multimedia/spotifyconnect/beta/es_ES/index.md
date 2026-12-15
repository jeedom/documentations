# Complemento Spotify Connect

Este complemento permite obtener el estado de los reproductores de Spotify Connect y controlarlos a través de Jeedom.

# Configuración

## Configuración del complemento

Al igual que cualquier plugin de Jeedom, el plugin **Spotify Connect** debe activarse tras su instalación. Una vez activado, hay que vincular Jeedom con tu cuenta de Spotify; para ello, ve a Plugins -> Gestión de plugins -> Spotify y, a continuación, haz clic en el botón para vincularlo con una cuenta de usuario.

### Descubre los lectores

Los reproductores Spotify Connect se detectan automáticamente cuando se utilizan. Por lo tanto, basta con iniciar la reproducción de un contenido multimedia en el dispositivo Spotify Connect y esperar 30 segundos para que el reproductor aparezca automáticamente en Jeedom.

También tienes la opción de hacer clic en el botón **Sincronizar la lista de reproductores** para forzar esta detección.

### Frecuencia de consulta

Para ahorrar el máximo de recursos, el complemento utiliza dos frecuencias de actualización diferentes en función del estado de los dispositivos Spotify Connect:

- **No hay ningún dispositivo en reproducción**: el complemento consultará los servidores de Spotify con la **frecuencia de actualización** estándar de 20 segundos por defecto.
- **Al menos un dispositivo está reproduciendo**: en ese caso, el complemento consultará los servidores de Spotify con mayor frecuencia (**Frecuencia de actualización durante la reproducción**, establecida por defecto en 5 segundos).

>**IMPORTANTE**
>
>Te recomendamos que no modifiques estos ajustes, ya que, de lo contrario, tu cuenta de Spotify podría quedar bloqueada durante varias decenas de minutos debido a una frecuencia de consulta demasiado elevada.

### Vinculación de cuentas de usuario

El complemento permite conectarse a dos cuentas distintas de Spotify Connect.

Para ello, basta con marcar la casilla que permite activar el usuario y, a continuación, guardar. A continuación, haz clic en el botón **Vincular a Jeedom** en cada usuario para establecer la conexión entre Spotify y Jeedom.

### El caso particular de los Chromecast

Normalmente no es posible iniciar la reproducción en un dispositivo Spotify Connect desde el complemento *(se trata de una limitación de Spotify)*, salvo en el caso de los dispositivos de tipo **Chromecast**.

Dado que Spotify no permite que aplicaciones de terceros inicien la reproducción en un dispositivo Chromecast, debes seguir este procedimiento para obtener las dos cookies necesarias *(con el navegador Google Chrome)*:

- Cita [en esta dirección](https://open.spotify.com/) e inicia sesión si es necesario,
- Pulsa la tecla F12 del teclado y, a continuación, ve a la pestaña **Aplicación** en la ventana que se ha abierto,
- Comprueba que te encuentras en **Almacenamiento → Cookies → https://open.spotify.com** en el menú de la izquierda,
- Realiza una búsqueda en el campo **Búsqueda/Filtro** escribiendo ``sp_``,
- Por fin puedes recuperar los valores de las cookies ``sp_key`` y ``sp_dc`` e introdúcelas en los campos previstos para ello en la configuración del complemento.

>**IMPORTANTE**
>
>Esta función no está autorizada por Spotify ni documentada por Google, por lo que Jeedom SAS no puede ofrecer soporte oficial para ella. Funciona en menos del 50 % de los usuarios (depende de un parámetro externo que, lamentablemente, no podemos definir).

>**IMPORTANTE**
>
>Estas cookies son específicas de cada usuario. Por lo tanto, habrá que repetir el proceso para cada uno de ellos, iniciando sesión cada vez en la cuenta de Spotify correspondiente.

## Configuración de los dispositivos

Los dispositivos **Spotify Connect** no tienen ajustes específicos, salvo los dispositivos de tipo **Chromecast**, que, como ya se ha señalado, son los únicos capaces de controlar la reproducción de un archivo multimedia.

Para estos dispositivos, habrá que introducir su dirección IP tras asegurarse de haber introducido correctamente las cookies necesarias en la configuración del complemento (véase el apartado **Caso particular de Chromecast**).

Los dispositivos disponen de dos comandos para reproducir listas de reproducción: «reproducir lista de reproducción» y «reproducir URI»:

- «Reproducir lista de reproducción» permite reproducir en el equipo una lista de reproducción de tu biblioteca personal. El comando consta de dos elementos: el título de la lista de reproducción deseada (introduce el nombre exacto sin comillas) y la opción (solo se tiene en cuenta «random» para reproducir las canciones de forma aleatoria).
- La función «Reproducir URI de lista de reproducción» permite que el dispositivo reproduzca una lista de reproducción, un artista o una canción disponible en Spotify gracias a su URI (un código único asociado a ese elemento). Para obtenerlo, hay que hacer clic con el botón derecho del ratón en el elemento deseado (pista, artista, lista de reproducción...) en la interfaz web de Spotify, seleccionar «Compartir», mantener pulsada la tecla Ctrl (Windows) o Alt (Mac) y, a continuación, «Copiar URI de Spotify». Pega la línea obtenida en el campo «URI» del comando.

>**IMPORTANTE**
>
>El dispositivo Chromecast debe estar necesariamente en la misma red local que Jeedom.
