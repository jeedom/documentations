
# Complemento BLEA (anuncios Bluetooth)

Este complemento permite recibir eventos de determinados dispositivos Bluetooth (como los NIU de Nodon y otros).

# Configuración del complemento

> **Consejo**
>
> Para utilizar el complemento, debes descargarlo, instalarlo y activarlo como cualquier otro complemento de Jeedom.

A continuación, accederás a esta página:

![gestión](../images/gestion.jpg)

En esta página hay pocas cosas que hacer. Se recomienda encarecidamente iniciar la instalación de las dependencias (aunque parezcan estar bien). A continuación, al finalizar, actualiza la página.

> **Importante**
>
> Lo más importante aquí es elegir tu controlador Bluetooth

La otra opción disponible en esta página es: **Eliminar automáticamente los dispositivos excluidos**. Esta opción permite eliminar los dispositivos de Jeedom cuando se excluyen.

También puedes comprobar el estado de las dependencias y volver a ejecutarlas. Si tienes algún problema con el complemento, en caso de duda, vuelve a ejecutar siempre las dependencias, aunque estén en orden.

# El complemento

Ve al menú «Plugins» &gt; «Protocolo de domótica» para encontrar el plugin.

![Captura de pantalla de BLEA 1](../images/blea_screenshot1.jpg)

En esta página podrás ver los módulos que ya están incluidos.

En la parte superior de esta página hay varios botones.

- Botón «Inclusión»: este botón permite poner Jeedom en modo «Inclusión».
- Botón «Exclusión»: este botón permite poner Jeedom en modo «Exclusión».
- Botón «Configuración»: este botón permite abrir la ventana de configuración del complemento.
- Botón «Salud»: este botón te permite obtener una visión general del estado de todos tus módulos.

![Captura de pantalla de BLEA 2](../images/blea_screenshot2.jpg)

# Equipamiento

Al hacer clic en uno de tus módulos, accederás a su página de configuración. Al igual que en el resto de Jeedom, aquí, en la parte izquierda, puedes:

- Asigna un nombre al módulo.
- Activarla/hacerla visible o no.
- Seleccionar el objeto principal.
- Asignarle una categoría.
- Definir un intervalo de tiempo de supervisión de la comunicación para determinados módulos.
- Deja un comentario.

En la parte derecha encontrarás:

- El perfil del equipo (normalmente se detecta automáticamente si el módulo lo permite).
- Elige un modelo si hay varios disponibles para este perfil.
- Ver la imagen.

# ¿Qué módulos?

Por el momento, solo se reconocen algunos módulos específicos.

## El caso de las NIU

Los dispositivos NIU se añaden muy fácilmente: activa el modo «Inclusión» en Jeedom y pulsa el botón (así de sencillo).

Una vez creado el NIU, obtendrás lo siguiente:

![Captura de pantalla de BLEA 3](../images/blea_screenshot3.jpg)

De este modo, dispondrás de 4 controles:

![comandos BLEA niu](../images/blea_commands_niu.jpg)

- BoutonId: proporciona una representación numérica del tipo de pulsación (ideal para escenarios)
  - 01: una simple pulsación
  - 02: doble pulsación
  - 03: pulsación prolongada
  - 04: relajación
- Botones: ofrece una descripción textual del tipo de pulsación
- Rssi: indica el valor de la intensidad de la señal
- Batería: muestra el nivel de la batería

## Casos de otros módulos

Se pueden incluir otros módulos, como balizas NUT, pulseras Fitbit, etc.

Permitirán detectar la presencia con una frecuencia de detección de 1 minuto.

Por supuesto, se añadirán muchos otros módulos.

# Configuración de antenas remotas

Dado que el Bluetooth tiene un alcance relativamente limitado, es posible que alguna parte de tu vivienda quede fuera del alcance de tu antena, dependiendo de la ubicación de tu dispositivo Jeedom.
Pero hay una solución: es posible ampliar la red instalando antenas adicionales.

Lo más sencillo es utilizar una Raspberry Pi (ya existente o dedicada, dependiendo del equipo que ya tengas). Vamos a suponer aquí que la Raspberry Pi ya tiene instalado Raspbian y que tanto SSH como el Bluetooth están activados.

## Crear la antena

Debes ir a la página del complemento (Complementos > Protocolo de domótica) y hacer clic en «Antenas».

1) Haz clic en «Añadir»
2) Elige un nombre
3) Introduce la dirección IP y el puerto (22 por defecto)
4) Introduce el nombre de usuario (por defecto, «pi») y la contraseña
5) Introduce el dispositivo Bluetooth en el Pi («hci0» en una instalación predeterminada)
6) Guarda

## Instalación del demonio

Si no se ha producido ningún error y tu antena se ha creado correctamente en el complemento, ahora debes instalar las dependencias necesarias e iniciar el demonio en la antena, que se encargará de establecer la conexión entre los dispositivos Bluetooth que se encuentren dentro del alcance de la antena y el complemento (y, por lo tanto, Jeedom).

1) Haz clic en el botón «Enviar archivos»; esto puede tardar un poco, por lo que te pedimos que esperes. Aparecerá una barra verde que confirmará que el proceso se ha realizado correctamente; si ha habido algún problema, aparecerá una barra roja. En ese caso, comprueba el registro «Blea» y verifica la configuración (IP, usuario, contraseña, etc.).
2) A continuación, haz clic en el botón «Ejecutar dependencias». De nuevo, esto puede tardar un rato, así que ten paciencia. Aparecerá un banner verde si se ha realizado correctamente o rojo en caso contrario (de nuevo, comprueba el registro de Blea).
3) Opcionalmente, puedes recuperar manualmente el registro de instalación de las dependencias haciendo clic en «Registro de dependencias» y comprobarlo; habrá un archivo de registro específico disponible en la configuración del complemento.
4) Si todo ha ido bien, puedes hacer clic en «Iniciar el demonio»; al cabo de un minuto como máximo, la fecha de la última comunicación debería actualizarse, lo que significa que el demonio se comunica correctamente con el complemento BLEA.
5) Último paso opcional, pero recomendado: activa la gestión automática del demonio haciendo clic en el botón correspondiente. De este modo, el complemento intentará reiniciar automáticamente el demonio remoto en caso de pérdida de conexión (algo muy útil si tu Raspberry Pi remota se ha desconectado temporalmente de la red eléctrica o se ha reiniciado tras una actualización).


# Lista de dispositivos compatibles

Algunos dispositivos, como el lywsd03, deben añadirse a MiHome al menos una vez antes de que se activen.

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=blea) la lista de dispositivos compatibles
