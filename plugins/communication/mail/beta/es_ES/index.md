# Complemento de correo

Complemento que permite enviar y recibir correos electrónicos:

-   **Envío**: desde un escenario, una interacción o cualquier otro elemento de Jeedom, mediante SMTP, Sendmail, Qmail, la función mail() de PHP o el servicio Jeedom Cloud
-   **Recepción**: supervisión de un buzón de correo electrónico mediante IMAP; cada nuevo correo actualiza los comandos «info», que pueden activar escenarios
-   **Autenticación OAuth2** para Google (Gmail, Google Workspace) y Microsoft (Microsoft 365, Outlook.com, Hotmail), tanto para el envío como para la recepción

# Configuración del complemento

Una vez instalado el complemento, actívalo y, a continuación, inicia la instalación de las dependencias si Jeedom te lo solicita.

![correo1](../images/mail1.PNG)

Se puede acceder a la página de configuración desde **Plugins → Gestión de plugins → Correo**, o mediante el botón **Configuración** de la página del plugin. Para un simple envío mediante contraseña, no es necesario realizar ningún ajuste. Contiene:

-   **Demonio**: estado del demonio de recepción de correos electrónicos. Solo se inicia si al menos un dispositivo tiene activada la recepción; de lo contrario, aparece como «OK» con el mensaje «Ningún dispositivo en recepción».
-   **Puerto interno**: puerto local que utiliza Jeedom para comunicarse con el demonio (55072 por defecto). Solo debe modificarse en caso de conflicto con otro complemento.
-   **Aplicación OAuth2 de Google**: ID de cliente y código secreto de la aplicación de Google, necesarios únicamente para la autenticación OAuth2 de Google
-   **Aplicación OAuth2 de Microsoft**: ID de aplicación y inquilino de la aplicación de Microsoft, necesarios únicamente para la autenticación OAuth2 de Microsoft

La creación de estas aplicaciones se describe detalladamente en el capítulo «Autenticación OAuth2» que figura a continuación.

El demonio tiene su propio registro, `mail_daemon`, además del registro `mail` del complemento.

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos Mail desde el menú de complementos:

![mail2](../images/mail2.PNG)

Así es como se ve la página del complemento «Correo» (aquí ya hay un correo; puedes añadir tantos como quieras con el botón «Añadir»). El botón «Configuración» abre la página de configuración del complemento:

![mail3](../images/mail3.PNG)

Al hacer clic en cualquiera de ellos, aparecerá lo siguiente:

![mail4](../images/mail4.PNG)

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del equipo de correo electrónico**: nombre de tu equipo de correo electrónico
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo
-   **Activar**: permite poner en funcionamiento tu equipo
-   **Visible**: hace que tu equipo aparezca en el panel de control
-   **Nombre del remitente**: nombre del remitente del correo electrónico (p. ej.: Jeedom)
-   **Correo electrónico del remitente**: correo electrónico del remitente (p. ej.: <jeedom@moi.fr>)
-   **Autenticación**: contraseña, Google (OAuth2) o Microsoft 365 / Outlook (OAuth2). Se utiliza tanto para el envío SMTP como para la recepción IMAP; consulta el apartado «Autenticación OAuth2» más abajo.
-   **Modo de envío**: modo de envío del correo electrónico:
    -   Jeedom Cloud: no requiere configuración alguna; envío de correos electrónicos a través del servicio Jeedom Cloud, actualmente en fase beta, con un límite de 5 correos al día
    -   SMTP: el método más habitual para enviar correos electrónicos
    -   Sendmail
    -   Qmail
    -   Mail()\[Función de PHP\]: utiliza la [función de envío estándar de PHP, window="\_blank"](http://fr.php.net/manual/fr/function.mail.php), requiere configurar el sistema operativo

A excepción de la opción SMTP, el resto de opciones requieren la configuración del sistema operativo (Linux) para poder funcionar. En otras palabras, de forma predeterminada solo funciona la función SMTP; las demás están reservadas a los expertos, que, si lo desean, podrán configurar estas opciones por sí mismos.

La pestaña «Configuración SMTP» te permite introducir los datos del servidor de correo electrónico que quieras utilizar.

![captura de pantalla del correo electrónico 3](../images/mail_screenshot3.jpg)

A continuación se muestran algunos ejemplos de los principales proveedores de servicios de correo electrónico:

-   **Gmail**
    -   Servidor SMTP: smtp.gmail.com
    -   Puerto SMTP: 587
    -   Seguridad SMTP: TLS
-   **Hotmail**
    -   Servidor SMTP: smtp.live.com
    -   Puerto SMTP: 587
    -   Seguridad SMTP: TLS
-   **iCloud**
    -   Servidor SMTP: smtp.me.com
    -   Puerto SMTP: 25
-   **Yahoo.com**
    -   Servidor SMTP: smtp.mail.yahoo.com
    -   Puerto SMTP: 465
    -   Seguridad SMTP: SSL

> **Importante**
>
> Google y Microsoft restringen cada vez más el acceso mediante contraseña. Para Gmail, Google Workspace, Microsoft 365, Outlook.com y Hotmail, utiliza la autenticación OAuth2.

Los campos «Usuario SMTP» y «Contraseña SMTP» corresponden a los datos de acceso de tu cuenta de correo electrónico. Quedan ocultos en la autenticación OAuth2: en ese caso, se utiliza la identidad de la cuenta conectada.

Desde la pestaña «Comandos», puedes añadir comandos que se correspondan con las direcciones de correo electrónico a las que deseas poder enviar mensajes con Jeedom:

![captura de pantalla del correo electrónico 4](../images/mail_screenshot4.jpg)

-   **nombre**: nombre del comando
-   **correo electrónico**: la dirección de correo electrónico a la que se debe enviar el mensaje. Puedes indicar varias direcciones separándolas con comas,
-   **Configuración avanzada** (ruedecillas dentadas): permite     visualizar la configuración avanzada del control (método     de registro histórico, widget, etc.)
-   **probar**: permite probar el comando,
-   **eliminar** (signo -): permite eliminar el comando.

# Recepción de correos electrónicos

Cada dispositivo también puede supervisar un buzón de correo electrónico mediante IMAP. En cuanto llega un nuevo correo, los comandos de información del dispositivo se actualizan y pueden activar un escenario.

La configuración se realiza en la pestaña **Recepción** del equipo:

-   **Activar la recepción**: activa la supervisión del buzón de correo electrónico
-   **Servidor IMAP**, **Seguridad IMAP** y **Puerto IMAP**: parámetros de conexión al servidor (993 en SSL/TLS, 143 en STARTTLS o sin seguridad)
-   **Usuario IMAP** y **Contraseña IMAP**: datos de acceso a la cuenta (la contraseña está cifrada en la base de datos). Quedan ocultos en la autenticación OAuth2.
-   **No comprobar el certificado SSL**: solo debe utilizarse para un servidor local con un certificado autofirmado
-   **Carpeta supervisada**: carpeta IMAP que se va a supervisar, `INBOX` por defecto
-   **Marcar como leído**: marca los correos electrónicos procesados como leídos en el servidor. Sin esta opción, el buzón de correo no se modifica.
-   **Remitentes**: solo procesa los correos electrónicos cuya dirección de remitente contenga uno de los valores indicados (separados por comas), por ejemplo `alarme@exemple.com, @mondomaine.fr`
-   **El asunto contiene**: solo procesa los correos cuyo asunto contenga este texto
-   **Guardar archivos adjuntos**: guarda los archivos adjuntos en Jeedom. Se eliminan automáticamente tras el número de días indicado en **Conservación** (7 por defecto).

La recepción utiliza un demonio, visible en la página de configuración del complemento. Solo se inicia si al menos un dispositivo tiene la recepción activada. El servidor le avisa al instante (IMAP IDLE); si el servidor no lo permite, se comprueba el buzón cada minuto.

La primera vez que se inicia, solo se procesan los correos electrónicos recibidos después de la activación. Si se detiene el demonio y luego se vuelve a iniciar, los correos electrónicos recibidos mientras tanto se procesan al reiniciarse.

Una vez activada la recepción y guardado el equipo, se crean los siguientes comandos de información:

-   **Fecha de recepción**
-   **Remitente**: dirección de correo electrónico del remitente
-   **Nombre del remitente**
-   **Destinatario**
-   **HTML**: contenido HTML del correo electrónico
-   **Texto**: contenido de texto del correo electrónico (calculado a partir del código HTML si el correo electrónico no tiene versión de texto)
-   **Archivos adjuntos**: rutas de los archivos adjuntos guardados, separadas por comas. Se pueden reutilizar tal cual en la opción «archivos» de un comando de envío de correo electrónico
-   **Tema**

Los comandos se actualizan en este orden, siendo el comando **Asunto** el último. Para activar un escenario al recibir un correo electrónico, utiliza el comando **Asunto** como desencadenante: el resto de la información del correo ya está actualizada. El escenario se activa incluso si dos correos consecutivos tienen el mismo asunto.

> **Importante**
>
> Microsoft (Outlook, Hotmail, Microsoft 365) ya no permite la conexión IMAP ni SMTP mediante contraseña: utiliza la autenticación OAuth2 que se describe a continuación. Para Gmail, puedes utilizar OAuth2 o una contraseña de aplicación.

Algunos ejemplos de servidores IMAP:

-   **Gmail**: imap.gmail.com, puerto 993, SSL/TLS
-   **iCloud**: imap.mail.me.com, puerto 993, SSL/TLS
-   **Yahoo.com**: imap.mail.yahoo.com, puerto 993, SSL/TLS
-   **Orange**: imap.orange.fr, puerto 993, SSL/TLS
-   **Gratis**: imap.free.fr, puerto 993, SSL/TLS

# Autenticación OAuth2 (Google y Microsoft 365)

El campo **Autenticación** del dispositivo permite elegir entre una contraseña y una conexión OAuth2 a una cuenta de Google o Microsoft (Microsoft 365, Outlook.com, Hotmail). La autenticación elegida se utiliza tanto para el envío (SMTP) como para la recepción (IMAP). Con OAuth2, no se guarda ninguna contraseña en Jeedom.

Al elegir Google o Microsoft, los servidores y los puertos SMTP e IMAP se rellenan automáticamente si están vacíos.

## Requisitos previos: registrar una aplicación OAuth2

Google y Microsoft solo permiten el acceso al correo electrónico a través de una aplicación registrada en sus plataformas. Los datos de acceso se introducen una sola vez, en la página de configuración del complemento (botón **Configuración** de la página del complemento); se utiliza la misma aplicación para todos los dispositivos.

### Google

1.  En la [consola de Google Cloud](https://console.cloud.google.com/), crea un proyecto
2.  En **API y servicios → Pantalla de consentimiento de OAuth**, configura la pantalla de consentimiento (tipo «Externa» para una cuenta de Gmail, «Interna» para Google Workspace) y, a continuación, añade tu dirección como usuario de prueba
3.  En **API y servicios → Credenciales**, crea un **ID de cliente OAuth** del tipo **Aplicación de escritorio**
4.  Introduce el **ID de cliente** y el **código secreto del cliente** en la configuración del complemento

> **Importante**
>
> Con Google Workspace, selecciona el tipo «Interno»: no se requiere ninguna validación de Google y la sesión no caduca. Si IMAP está desactivado, el administrador debe habilitarlo en la consola de administración (**Aplicaciones → Google Workspace → Gmail → Acceso de los usuarios finales**).
>
> Mientras la aplicación se encuentre en modo «Prueba» en Google, la conexión caduca al cabo de 7 días. Si se trata de una cuenta personal de Gmail, cambia la aplicación a «Producción» en la pantalla de consentimiento (Google mostrará un aviso de «aplicación no validada» al iniciar sesión; basta con continuar). Esto no es necesario para una aplicación «interna» de Google Workspace.

### Microsoft

1.  En el [portal de Microsoft Entra](https://entra.microsoft.com/), abre **Registros de aplicaciones → Nuevo registro**
2.  Selecciona «Cuentas de un directorio de la organización y cuentas personales de Microsoft» (o solo tu organización), sin URI de redirección
3.  En **Autenticación**, activa **Permitir flujos de clientes públicos**
4.  En **Autorizaciones de la API → Añadir una autorización → API utilizadas por mi organización → Office 365 Exchange Online**, añade las autorizaciones delegadas **IMAP.AccessAsUser.All** y **SMTP.Send**
5.  Introduce el **ID de la aplicación (cliente)** en la configuración del complemento. Si la aplicación solo admite cuentas de tu organización, indica también el ID del inquilino (si no, deja `common`)

En Microsoft 365, el administrador también debe habilitar IMAP y «SMTP autenticado» para la cuenta de correo en cuestión.

## Conectar la cuenta

Guarda el equipo después de elegir Google o Microsoft y, a continuación, haz clic en **Conectar la cuenta**:

-   **Google**: se abre una ventana de Google para autorizar el acceso. A continuación, Google redirige a una página que no se muestra (dirección `http://127.0.0.1:47823/...`): es normal. Copia la dirección completa de esta página, pégala en el campo que muestra Jeedom y haz clic en **Validar**
-   **Microsoft**: Jeedom muestra un código. Introdúcelo en la página de Microsoft que se abre y, a continuación, inicia sesión; Jeedom detecta automáticamente que el proceso de autorización ha finalizado.

A continuación, la cuenta conectada aparece junto al botón. La conexión se renueva automáticamente. El botón **Desconectar** elimina los accesos registrados en Jeedom.

En caso de que surja algún problema (aplicación eliminada, acceso revocado desde la cuenta de Google o Microsoft, contraseña de la cuenta cambiada…), el error se indica en los registros. `mail` y `mail_daemon` : vuelve a hacer clic en **Conectar la cuenta**.

# Uso

Este complemento funciona como un módulo, es decir, que una vez guardado, aparece en la lista de acciones o comandos. De este modo, resulta muy sencillo utilizarlo, por ejemplo, al crear escenarios.

En un escenario, una vez seleccionado en una acción, habrá que introducir el título y el mensaje.

![mail5](../images/mail5.jpg)

> **Importante**
>
> Para la autenticación mediante contraseña con Gmail, hay que utilizar una contraseña de aplicación: Mi cuenta ⇒ Seguridad ⇒ Verificación en dos pasos ⇒ Contraseñas de aplicaciones. La autenticación OAuth2 evita este paso.

> **Consejo**
>
> El editor de guiones admite el formato HTML para el cuerpo de los mensajes.

> **Consejo**
>
> No olvides guardar todos los cambios.
