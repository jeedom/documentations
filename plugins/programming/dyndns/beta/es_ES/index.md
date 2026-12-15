# Complemento DynDNS

Este complemento permite actualizar un servicio de DNS dinámico (dyndns, noip, duckdns, etc.)

# Configuración del complemento

Una vez descargado el complemento, solo tienes que activarlo; no es necesario realizar ninguna configuración.

![dyndns](../images/dyndns.PNG)

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos Dyndns desde el menú «plugin»:

![dyndns2](../images/dyndns2.PNG)

Así es como se ve la página del complemento Dyndns (aquí con un dispositivo ya añadido):

![dyndns3](../images/dyndns3.PNG)

Al hacer clic en cualquiera de ellos, aparecerá lo siguiente:

![dyndns4](../images/dyndns4.PNG)

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del dispositivo DynDNS**: nombre de tu dispositivo DynDNS,
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo,
-   **Categoría**: las categorías del equipo (puede pertenecer a varias categorías),
-   **Activar**: permite poner en marcha tu equipo,
-   **Visible**: hace que tu equipo aparezca en el panel de control,
-   **Servicio**: El nombre del servicio utilizado (dyndns.org, noip.com)
-   **Nombre de host**: nombre completo del DNS que hay que actualizar (p. ej., toto.ddns.net)
-   **Nombre de usuario**: nombre de usuario en el servicio en cuestión
-   **Contraseña**: contraseña del servicio en cuestión
-   **Token**: token utilizado para DuckDNS
-   **IPv6**: Su **servicio** es compatible con IPv6. Seleccione si desea actualizar su entrada **nombre de host** de tipo AAAA.

A continuación encontrarás la lista de comandos:

-   **Nombre**: el nombre que se muestra en el panel de control,
-   **Mostrar**: permite mostrar los datos en el panel de control,
-   **Probar**: permite probar el comando

> **Nota**
>
> Jeedom comprobará cada 15 minutos la dirección IP externa; si ha cambiado, se actualizará el DNS.

> **Importante**
>
> El complemento ofrece una opción para forzar la actualización. Ten cuidado de no abusar de ella, ya que podrías ser bloqueado temporalmente del servicio de DNS.

> **Nota**
>
> Si utilizas OVH, ten en cuenta que el nombre de usuario tiene el formato «mi-dominio.com-identificador», mientras que el dominio tiene el formato «mi-dynHost.mi-dominio.com».

> **IPv6**
>
> Debes haber configurado en tu **Servicio** una entrada DNS de tipo AAAA para tu **nombre de host**.
> No todos los **servicios** son compatibles con IPv6 ni proporcionan información al respecto.
