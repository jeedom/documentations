# Complemento Click Link

Este complemento permite gestionar enlaces y eventos directamente desde la interfaz de Jeedom. Por ejemplo, podrás crear un comando que abra una ventana modal (ventana de diálogo) con una vista que muestre tus cámaras. De este modo, cuando alguien llame al timbre, se mostrará la cámara de la entrada en tu Jeedom.

# Configuración del complemento

Una vez descargado el complemento, solo hay que activarlo; no es necesario realizar ninguna configuración.

![clink1](../images/clink1.PNG)

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos Clink desde el menú **Plugins**:

![clink2](../images/clink2.PNG)

Así es como se ve la página del complemento **Clink** (con un dispositivo ya añadido):

![clink3](../images/clink3.PNG)

Al hacer clic en cualquiera de ellos, aparecerá lo siguiente:

![clink4](../images/clink4.PNG)

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del dispositivo Clink**: nombre de tu dispositivo Clink.
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo.
-   **Activar**: permite poner en funcionamiento tu equipo.
-   **Visible**: hace que tu equipo aparezca en el panel de control.

A continuación encontrarás la lista de comandos:

-   **Nombre**: el nombre que se muestra en el panel de control,
-   **Modo**: el modo de visualización del elemento (en una ventana emergente, en una ventana nueva o en la ventana actual)

   > **NOTA**
>
   > En el móvil, «nueva ventana» y «ventana actual» hacen lo mismo: abren el enlace en la ventana actual.

-   **Tipo**: tipo de elemento que se va a abrir (vista, diseño, panel o URL).
-   **Nombre**: opción que depende del elemento que se haya elegido abrir.
-   **Filtro de usuario**: permite filtrar para que el elemento solo se abra si es ese usuario el que está conectado.

-   **Filtro de página**: permite filtrar para que el elemento solo se abra si se está en la página indicada.

    > **NOTA**
>
    > En la versión móvil, esta opción no hace nada

-   **Filtro de interfaz**: permite filtrar para abrir el elemento solo en la versión móvil o de escritorio, o en ambas.
-   **Mostrar**: permite mostrar los datos en el panel de control.
-   **Probar**: permite probar el comando.
-   **Eliminar** (signo -): permite eliminar el comando.

> **IMPORTANTE**
>
> Es muy importante no abrir la misma vista sobre sí misma, ¡y lo mismo ocurre con los diseños!

> **IMPORTANTE**
>
> En dispositivos móviles, no es posible abrir una URL en una ventana modal, como ocurre en los diseños.

> **IMPORTANTE**
>
> No todas las URL se pueden abrir en una ventana modal; depende del sitio web *(por ejemplo: google.fr no se puede abrir en una ventana modal)*. Ten en cuenta también que, si estás en HTTPS, es imprescindible que el sitio web que se vaya a abrir en la ventana modal también esté en HTTPS.
